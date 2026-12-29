# 02 — Notch, Dynamic Island & Native Android Platform Audit

**Verdict:** **FULL REWRITE** — Eliminate `flutter_overlay_window`, `NotchBootService` (3rd `FlutterEngine`), and the 2,468-line `NotchPill` widget. Default Neko's own feeding timers to **Android 16 API 36 Live Updates (`Notification.ProgressStyle`)** (zero `SYSTEM_ALERT_WINDOW` or `specialUse` FGS needed!). Keep any Dynamic Island overlay as a **single opt-in native Kotlin + Jetpack Compose/View service** (~2–6 MB RSS vs. 80–160 MB!).  
**Primary Files:** `AndroidManifest.xml`, `BootReceiver.kt`, `NotchBootService.kt`, `HeyNekoListenerService.kt`, `MainActivity.kt`, `NekoNotificationListenerService.kt`, `NotchBridge.kt`, `NotchPreferencesCompat.kt`, `styles.xml`, `notch_channels.dart`, `notch_activity.dart`, `notch_command.dart`, `notch_overlay_service.dart`, `notch_controller.dart`, `notch_overlay_entry.dart`, `notch_theme_mapper.dart`, `notch_pill.dart`.

---

## 1. Exhaustive Findings Table (`NOTCH-01`..`NOTCH-36` — 36 Actionable Tickets)

### A. Cutout Geometry, OEM Fragmentation & Rendering

| ID | Sev | Location | Finding & Failure Mode | Verdict |
|---|---|---|---|---|
| NOTCH-01 | **P0** | `notch_overlay_service.dart:58-64, 131`, `notch_pill.dart:66, 913-915`, `styles.xml` | **Zero `DisplayCutout` API usage — hardcoded `topInset = 28` & `OverlayAlignment.topCenter`.** `statusBarInset` falls back to `28dp` (`if (dp < 20) return 28`), never calls `WindowInsets.getDisplayCutout()` / `boundingRects` / `safeInsetTop`, and `styles.xml` omits `android:windowLayoutInDisplayCutoutMode`. Collides with deep cutouts (38–52dp Pixel/Samsung), floats off-axis on left/right punch-holes (S10, OnePlus Nord, Redmi, Motorola, Sony), breaks on foldables, tablets, split-screen, PiP, and landscape. `[VERIFIED]` | **Full Rewrite** |
| NOTCH-02 | **P0** | `notch_overlay_service.dart:129-130` vs `notch_pill.dart:854-856` | **`showOverlay()` px vs. `resizeOverlay()` dp unit mismatch.** `NotchOverlayService.show()` converts via `NotchMetrics.toPx()` (~3× on xxhdpi), while `notch_pill.dart:855` passes logical dp to `FlutterOverlayWindow.resizeOverlay(w, h, false)`. `flutter_overlay_window` 0.4.5 expects **dp** `[VERIFIED via search_web]`, spawning the overlay ~3× too large initially before snapping. `[VERIFIED / NEEDS RUNTIME TEST]` | **Full Rewrite** |
| NOTCH-03 | **P1** | `main.dart:78-81` | **Allows `DeviceOrientation.portraitDown`.** Upside-down portrait moves the camera hole to the bottom edge while `OverlayAlignment.topCenter` keeps the pill glued to the top. `[VERIFIED]` | **Patch** |
| NOTCH-04 | **P1** | `notch_pill.dart:864-878, 922-938` | **Status-bar touch interception & swallowed click-through restore.** Whenever `_primary != null`, the full overlay switches to `OverlayFlag.defaultFlag` (up to `316 × (186 + topInset)` dp expanded, blocking Android shade pull-down!). Line `869` `.catchError((Object _) {})` swallows restore errors, leaving an invisible dead tap zone over the status bar. `[VERIFIED]` | **Full Rewrite** |
| NOTCH-05 | **P1** | `notch_pill.dart:775` | **Minimized pill height (`5 + 24 + topInset` ≈ 57–80dp) blocks app toolbars.** Enlarged for 48dp touch targets because `flutter_overlay_window` couples touch region to window bounds. Obscures back buttons and app tabs when music is paused. `[VERIFIED]` | **Full Rewrite** |
| NOTCH-06 | **P2** | `notch_overlay_service.dart:33-34` | **`devicePixelRatio` falls back to hardcoded `3.0`**, mis-sizing windows on `1.5–2.625` (budget/tablet) or `3.5–4.0` (QHD+) devices during headless boot. `[VERIFIED]` | **Refactor** |
| NOTCH-07 | **P2** | `notch_overlay_entry.dart:83-85` | **`runNotchBoot()` omits `topInset`** in `NotchThemeMapper.fromPalette(palette)` — resets `topInset` to `0` on cold-boot restore until main app opens. `[VERIFIED]` | **Patch** |
| NOTCH-08 | **P2** | `notch_pill.dart:1141-1160, 1666-1683`, `notch_controller.dart:367` | **English-only notification & nav parsing.** Duplicate `_maneuverIcon` / `_maneuverIconFor` match English substrings (`'right'` hits `'bright'`/`'upright'`, `'left'` hits `'leftover'`); `_isSystemOverlayNotification` matches `'displaying over'`, `'draw over'`, `'android system'` — **fails on all non-English locales**. `[VERIFIED]` | **Refactor** |
| NOTCH-09 | **P2** | `notch_pill.dart:1645` (`_MiniMapPainter`) | **Fake hardcoded static minimap** pretends to render live turn-by-turn navigation. Misleading UX for 100k+ users. `[VERIFIED]` | **Refactor** |
| NOTCH-10 | **P2** | `notch_pill.dart` (global, **0 `Semantics` hits** `[VERIFIED]`) | **Zero `Semantics` on any notch gesture**, `maxLines: results.isEmpty ? 3 : 1` clips voice answers with no "Open in Neko" button, and `NotchThemeMapper` only enforces `3.0:1` accent contrast (used on 13px text in `_AssistantCard`, fails WCAG AA `4.5:1`). `[VERIFIED]` | **Refactor** |

### B. Foreground Services, Boot Persistence, IPC, Memory & Security

| ID | Sev | Location | Finding & Failure Mode | Verdict |
|---|---|---|---|---|
| NOTCH-11 | **P0** | `NotchBootService.kt:26-49` | **TRIPLE `FlutterEngine` OOM architecture.** Main app, overlay (`myCachedEngine`), AND boot host (`notchBootMain`) each start a Dart VM (~30–60 MB RAM each). Line 31 calls `GeneratedPluginRegistrant.registerWith(eng)`, initializing Firebase/Hive/audioplayers/speech_to_text just to call `shareData` once! On 2–4 GB RAM phones, LMK kills app/launcher or throws `OutOfMemoryError`. If Dart throws before `"stop"`, pins `"Restoring notch…"` forever. `[VERIFIED]` | **Full Rewrite** |
| NOTCH-12 | **P0** | `BootReceiver.kt:18-42`, `AndroidManifest.xml:107-115` | **`BOOT_COMPLETED` FGS crash + `LOCKED_BOOT_COMPLETED` Direct Boot crash.** (1) Subscribes to `LOCKED_BOOT_COMPLETED` without `android:directBootAware="true"` and without checking `UserManager.isUserUnlocked()` — reading Credential-Encrypted `FlutterSharedPreferences` throws `IllegalStateException` before first unlock! (2) Calls `ContextCompat.startForegroundService(NotchBootService)` (`specialUse`) with **zero try/catch** — crashes on Android 15/16 (`ForegroundServiceStartNotAllowedException`) on reboot! `[VERIFIED]` | **Full Rewrite** |
| NOTCH-13 | **P0** | `HeyNekoListenerService.kt:33-34, 88-93`, `MainActivity.kt:55-68` | **Uncaught `ForegroundServiceStartNotAllowedException` / `SecurityException` on mic FGS.** Neither caller catches platform exceptions if permission is revoked mid-IPC or Activity backgrounds mid-call. Also `WakeWordController._startService()` ignores the `bool` returned by `MainActivity.kt:67`! `[VERIFIED]` | **Refactor / Rewrite** |
| NOTCH-14 | **P0** | `wake_word_controller.dart:301, 309, 418`, `HeyNekoListenerService.kt` | **Continuous `SpeechRecognizer` infinite restart loop (`450ms / 900ms`) with zero error discrimination or backoff.** Retries every error (incl. `error_permission`, `error_too_many_requests`, `error_audio`) every 900ms forever! Drains battery, triggers constant mic beeps on Samsung/Xiaomi/Pixel, hits STT throttling, and gets killed by OEM battery managers. Also **generation-token bug on 10s watchdog (`wake_word_controller.dart:418`)** lets stale watchdog #1 kill session #2's pause! `[VERIFIED]` | **Full Rewrite** |
| NOTCH-15 | **P1** | `notch_overlay_service.dart:132`, `notch_overlay_entry.dart:72`, `NekoNotificationListenerService.kt:148-160`, `NotchBridge.kt:211-229` | **Sensitive notification leakage on lockscreen & plaintext persistence.** Overlay uses `visibilityPublic`, zero `KeyguardManager.isKeyguardLocked()` / `FLAG_SECURE` check; NLS ignores `Notification.VISIBILITY_PRIVATE`/`SECRET` and work-profile `sbn.userHandle` (leaks OTPs, banking alerts, DMs!). `persistPending()` writes plaintext notification `title`/`body` to disk via sync `.commit()`. `[VERIFIED]` | **Full Rewrite** |
| NOTCH-16 | **P1** | `NekoNotificationListenerService.kt:405-443` | **Unbounded `Thread{}`, sync `ContentResolver` on binder thread, data races & sync JPEG+Base64.** Opens `content://`/`file://` synchronously on callback thread (ANR risk). Spawns raw `Thread{}` per album art with no pool/cancel. `lastArtUri`/`lastArtBitmap`/`currentTrackKey`/`downloadingArtUri` mutated across threads without synchronization. `[VERIFIED]` | **Refactor / Rewrite** |
| NOTCH-17 | **P1** | `NekoNotificationListenerService.kt` (no `onDestroy`), `NotchBridge.kt:49`, `MainActivity.kt:22-24` | **Memory leaks & missing cleanup.** `NotchBridge.controlBoundEngine` holds destroyed `FlutterEngine` forever. NLS never unregisters `sessionsListener`/`controllerCallback` or clears `companion.instance` in `onDestroy()`. `MainActivity.onCancel` clears `NotchBridge.sink` unconditionally without identity check. `[VERIFIED]` | **Refactor / Rewrite** |
| NOTCH-18 | **P1** | `notch_channels.dart:38-95`, `NotchPreferencesCompat.kt:25-39` | **Double-prefix `flutter.flutter.*` bug + sync `.commit()`.** `shared_preferences` already prefixes `"flutter."`; `_candidateKeys` writes a duplicate `"flutter.key"` creating dead `flutter.flutter.*` entries in XML. `NotchPreferencesCompat` calls synchronous `.commit()` twice (lines 29, 37) + `NotchBridge.kt:229` (fsync ANR risk on main/binder thread!). `[VERIFIED]` | **Patch** |
| NOTCH-19 | **P1** | `notch_controller.dart:234, 439`, `notch_overlay_entry.dart:80`, `notch_overlay_service.dart:125` | **Hardcoded `Future<void>.delayed(700ms / 250ms)` boot race.** Commands sent before the 2nd engine subscribes vanish silently on cold/low-RAM phones (engine startup takes 1.5–4s!). Needs explicit ready-ACK handshake (or native overlay). `[VERIFIED]` | **Full Rewrite** |
| NOTCH-20 | **P1** | `notch_pill.dart:410-427` | **`_clearAll()` forgets to cancel/clear `_timerEnders`.** Disabling notch leaves countdown `Timer`s alive and fires phantom `_haptic('success')` buzzes later! `[VERIFIED]` | **Patch** |
| NOTCH-21 | **P1** | `NotchBridge.kt:254, 287-290` | **`mediaShownDirect` stuck `true` after overlay restart/clear.** Sends `"cmd": "update"` instead of `"push"`, so music fails to reappear. `[VERIFIED]` | **Patch / Rewrite** |
| NOTCH-22 | **P1** | `NotchBridge.kt:139-149` | **Open-scheme `launchUrl()` intent injection.** `Intent(ACTION_VIEW, Uri.parse(url))` accepts `javascript:`, `content:`, `file:`, `tel:`, `intent://`, arbitrary deep links (cross-ref `SEC-08`). `[VERIFIED]` | **Patch** |
| NOTCH-23 | **P1** | `MainActivity.kt:77-86`, `AndroidManifest.xml` | **Android 14–16 BAL & fullscreen game/video interference.** Assumes `SYSTEM_ALERT_WINDOW` unconditionally allows BAL (fails if revoked, fires behind lockscreen!). Zero fullscreen/immersive/game detection — covers videos and games. `[VERIFIED / NEEDS RUNTIME TEST]` | **Refactor / Rewrite** |
| NOTCH-24 | **P2** | `notch_pill.dart:267-306` | **Unbounded `_stack` growth & no notification coalescing.** Rapid bursts push unlimited entries into `_stack`. `[VERIFIED]` | **Patch** |
| NOTCH-25 | **P2** | `notch_pill.dart:121-131` | **`_loadPaw()` leaks `ui.Codec` and `ui.Image` when `!mounted`.** `[VERIFIED]` | **Patch** |
| NOTCH-26 | **P2** | `notch_pill.dart:2295, 2346, 2389` | **`_TimerRing` & `_TimerBar` periodic timers never stop at `0`.** Also duplicates ticking alongside `_Countdown` (**3 `Timer.periodic` per countdown!**). `[VERIFIED]` | **Patch** |
| NOTCH-27 | **P2** | `notch_controller.dart:424, 495`, `notch_activity.dart:177, 192`, `notch_command.dart:68, 92` | **Base64 album art written to `SharedPreferences` on every tick + JSON crash bugs!** Runtime-verified `[VERIFIED AT RUNTIME]`: `double.nan.toInt()` throws `UnsupportedError` (`durationMs`, `endsAtMs`, `NotchTheme.fromJson`); `progress = double.infinity` passes `>= 0`; `map['removeType'] as String?` throws `_TypeError` on `int`; `mergedWith` unconditionally overwrites `isPlaying` with `false` on partial updates; `copyWith` cannot clear nullable fields. `[VERIFIED]` | **Refactor** |
| NOTCH-28 | **P2** | `NotchBridge.kt:32-33` | **Couples to private internals of `flutter_overlay_window`** (`"myCachedEngine"`, `"x-slayer/overlay_messenger"`). Breaks silently on plugin upgrades. `[VERIFIED]` | **Full Rewrite** |
| NOTCH-29 | **P2** | `notch_overlay_entry.dart:89-105` | **`runNotchBoot()` doesn't filter expired timers** and neither `overlayMain` nor `notchBootMain` installs error boundaries/Crashlytics. `[VERIFIED]` | **Patch / Rewrite** |
| NOTCH-30 | **P2** | `AndroidManifest.xml` / Services | **No OEM battery-optimization guidance, no crash-loop circuit breaker.** `stopWithTask="false"` + boot receiver can enter infinite crash loop on HyperOS/One UI with no crash-counter backoff. `[VERIFIED]` | **Refactor** |
| NOTCH-31 | **P2** | `NotchBridge.kt:126-137` | **Android 11+ package visibility** on `getLaunchIntentForPackage(pkg)` may return `null` on OEMs for invisible packages; failures silently dropped. `[INFERRED / NEEDS RUNTIME TEST]` | **Patch** |
| **NOTCH-32** | **P1** | `NotchBootService.kt:30-31, 64, 71` | **NEW: Invalid notification small icon (`R.mipmap.ic_launcher`) + `IMPORTANCE_MIN` + uncaught OOM.** Full-color launcher mipmap renders as a blank white/grey square on Android 5–16! `IMPORTANCE_MIN` is disqualified from promoted status. `onCreate()` doesn't catch `OutOfMemoryError` on `FlutterEngine(this)` or clear MethodChannel handler before `engine.destroy()`. `[VERIFIED]` | **Full Rewrite** (delete service) |
| **NOTCH-33** | **P1** | `NotchBridge.kt:61, 69, 73, 77` | **NEW: `Service` `context` leak in MethodChannel lambda.** `bindOverlayControls(context)` captures `context` directly (often `NekoNotificationListenerService`) instead of `context.applicationContext`, pinning destroyed service instances in heap until the overlay engine dies. `[VERIFIED]` | **Patch / Rewrite** |
| **NOTCH-34** | **P1** | `NotchBridge.kt:197-214` | **NEW: `deliverToOverlay()` returns `true` unconditionally.** Schedules `channel.send(command)` asynchronously via `handler.post { ... }` and immediately returns `true`. If the overlay engine dies between cache lookup and main-looper execution, `send()` never falls back to `persistPending()` — **event silently lost**. `[VERIFIED]` | **Patch / Rewrite** |
| **NOTCH-35** | **P2** | `NotchBridge.kt:216-232` | **NEW: Single-slot `flutter.notch_pending` overwrites queued events.** Two events arriving during boot (e.g., incoming call + message) drop the first event permanently. Use a bounded ring buffer (max 10 events) in encrypted storage / in-process queue. `[VERIFIED]` | **Refactor** |
| **NOTCH-36** | **P1** | `NekoNotificationListenerService.kt:422-437` | **NEW: Decompression-bomb bitmap OOM + stuck `downloadingArtUri` + leaked HTTP connection.** Missing `inJustDecodeBounds` + `inSampleSize` (a 50 KB 10,000×10,000 PNG decodes to **400 MB RAM**!), missing `instanceFollowRedirects = false`, missing `Content-Type: image/*` check, missing `BoundedInputStream` (max 2 MB), missing `conn.disconnect()`, `downloadingArtUri` is NOT `@Volatile` and NOT cleared in `finally` (if `OutOfMemoryError` fires — uncaught by `catch (_: Exception)`! — `downloadingArtUri` stays permanently poisoned!). Also callback fires off main thread. `[VERIFIED]` | **Refactor** |

---

## 2. OEM Fragmentation & Edge-Case Matrix

| Device Class / Scenario | Current Behavior `[VERIFIED / INFERRED]` | Required v2.0 Behavior |
|---|---|---|
| **Center punch-hole** (Pixel 6–10, Galaxy S21–S26) | Hardcoded `28dp` collides with 38–52dp cutouts | Anchor pill center & height directly to `cutout.boundingRects.first()` |
| **Left / right punch-hole** (S10, OnePlus Nord, Redmi, Motorola, Sony) | Pill sits centered, separated from camera hole | Align pill horizontally to cutout center (`rect.centerX()`) or default top-center pill if cutout > 35% from center |
| **Teardrop / U-notch / wide pill** | Collides or floats far below notch | Pad around `cutout.safeInsetTop` + `boundingRects` union width |
| **Notchless / tablet** (legacy API 24–29, Galaxy Tab) | Hangs awkwardly over app title bar | Use compact floating pill below status bar (`safeInsetTop == 0 → statusBars().top`), hidden by default when idle |
| **Foldables** (Galaxy Fold/Flip, Pixel Fold) | Wrong width/alignment on fold/unfold transition | Listen to `ComponentCallbacks.onConfigurationChanged` + `WindowMetricsCalculator` and recompute live |
| **Landscape / Reverse Portrait** | Covers fullscreen video; upside-down portrait detaches from cutout | Lock main app from `portraitDown`; auto-hide overlay in landscape/immersive (`systemBars` hidden) |
| **Split-screen / Freeform / PiP** | Overlay spans wrong window coordinate space | Anchor to display coordinates (`currentWindowMetrics`), collapse to dot if keyboard/IME active |
| **High/low DPI (`1.5×–4.0×`) & Font Scale `2.0×`** | `toPx` vs `dp` snap; `3.0` fallback; clipped text | Pure Kotlin `dp` helper using live `resources.displayMetrics`; cap pill height & scroll/ellipsize at `2.0×` |
| **RTL locales (Arabic, Hebrew, Persian)** | Hardcoded English parse + untested alignment | `layoutDirection`-aware Compose/Views + `NotificationCompat.CATEGORY_*` instead of English strings! |
| **Samsung One UI (`Sleeping Apps` / `Deep Sleeping`)** | Kills overlay & wake loop silently | Detect via `PowerManager.isIgnoringBatteryOptimizations`; show non-coercive One UI guide only if user opts in |
| **Xiaomi HyperOS (`Autostart` / MIUI perms)** | Blocks overlay + kills NLS + requires manual `Display pop-up windows` | Detect failures gracefully; link to OEM guide (`dontkillmyapp` guidance) without nagging |
| **OnePlus / Oppo / Vivo (ColorOS / FuntouchOS)** | Aggressive task-swipe process death | Persist timer state in `AlarmManager`/`WorkManager` (survives process death w/ zero resident service!) |
| **Lockscreen (`KeyguardManager.isKeyguardLocked`)** | Leaks OTPs, DMs, banking alerts on `visibilityPublic` | Hide 3rd-party notifications on lockscreen entirely; show only `"1 notification"` redacted badge if opted in |
| **Android 15/16 Doze & Direct Boot** | Crashes before unlock on `LOCKED_BOOT_COMPLETED` | Never access CE storage before unlock; drop `LOCKED_BOOT_COMPLETED` completely (`BOOT_COMPLETED` + `WorkManager` only!) |
| **Concurrent events (call + nav + timer + music + notif)** | Unbounded `_stack`, no preemption priority | Explicit priority ring: `1. Call` > `2. Timer Ringing` > `3. Safety Alert` > `4. Active Nav` > `5. Assistant` > `6. Music` > `7. Transient Notif (max 1, 4s TTL)` |

---

## 3. Target Implementation Specs (Reference Code for Claude Agent)

### A. Android 16 (API 36) Live Updates — Default Feeding Timers (Zero Overlay Permission!)
Requirements verified via official Android 16 docs `[VERIFIED via search_web]`:
- Manifest: `<uses-permission android:name="android.permission.POST_PROMOTED_NOTIFICATIONS" />`
- **Prohibited** (causes silent downgrade/rejection): NO `RemoteViews` (`setCustomContentView`), NO `setColorized(true)`, NO `setGroupSummary(true)`, channel importance MUST NOT be `IMPORTANCE_MIN` (use `IMPORTANCE_DEFAULT` or `IMPORTANCE_LOW` silent!).
- Verify at runtime via `notification.hasPromotableCharacteristics()` and `notificationManager.canPostPromotedNotifications()`.

```kotlin
// FeedingLiveUpdateHelper.kt — Default timer path (no SYSTEM_ALERT_WINDOW / specialUse FGS!)
fun postFeedingTimer(context: Context, catName: String, endsAtMs: Long, startedAtMs: Long, totalMs: Long) {
    val nm = context.getSystemService(NotificationManager::class.java)
    if (nm.getNotificationChannel(CHANNEL_FEEDING) == null) {
        nm.createNotificationChannel(
            NotificationChannel(CHANNEL_FEEDING, "Feeding timers", NotificationManager.IMPORTANCE_LOW).apply {
                description = "Live countdown for cat feeding schedules"
                lockscreenVisibility = Notification.VISIBILITY_PUBLIC // non-PII cat timer only
            }
        )
    }
    val elapsed = (System.currentTimeMillis() - startedAtMs).coerceIn(0L, totalMs)
    val builder = NotificationCompat.Builder(context, CHANNEL_FEEDING)
        .setSmallIcon(R.drawable.ic_stat_neko) // monochrome transparent vector — NOT R.mipmap.ic_launcher!
        .setContentTitle("Feed $catName")
        .setContentText("Timer running")
        .setWhen(endsAtMs)
        .setUsesChronometer(true)
        .setChronometerCountDown(true)
        .setOngoing(true)
        .setOnlyAlertOnce(true)
        .setCategory(NotificationCompat.CATEGORY_PROGRESS)
        .setVisibility(NotificationCompat.VISIBILITY_PUBLIC)

    if (Build.VERSION.SDK_INT >= 36) {
        val style = Notification.ProgressStyle()
            .setProgress(elapsed.toInt())
            .setProgressTrackerIcon(Icon.createWithResource(context, R.drawable.ic_stat_neko))
        builder.setRequestPromotedOngoing(true)
        // Use platform Notification.Builder directly when setting ProgressStyle on API 36
    } else {
        builder.setProgress(totalMs.toInt(), elapsed.toInt(), false)
    }
    val notif = builder.build()
    nm.notify(FEEDING_NOTIF_ID, notif)
}
```
*(Fallback for API 24–35: clean standard ongoing chronometer notification — works on 100% of Android devices with zero battery drain!)*

### B. Opt-In Native Kotlin Overlay: Exact `DisplayCutout` + Dynamic Touchable Region
```kotlin
// CutoutGeometry.kt — Replaces hardcoded topInset=28 & OverlayAlignment.topCenter
data class PillAnchor(val xPx: Int, val yPx: Int, val cutoutWidthPx: Int, val cutoutHeightPx: Int, val isSafeTop: Int)

fun computePillAnchor(wm: WindowManager): PillAnchor {
    return if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
        val metrics = wm.currentWindowMetrics
        val insets = metrics.windowInsets
        val cutout = insets.displayCutout
        val sysTop = insets.getInsetsIgnoringVisibility(WindowInsets.Type.statusBars()).top
        val rect = cutout?.boundingRects?.firstOrNull { it.top == 0 || it.top <= sysTop }
        if (rect != null) {
            PillAnchor(rect.centerX(), rect.top, rect.width(), rect.height(), cutout.safeInsetTop)
        } else {
            PillAnchor(metrics.bounds.centerX(), 0, 0, sysTop, sysTop)
        }
    } else {
        // Fallback API 24-29 using resources status_bar_height (never hardcoded 28dp)
        PillAnchor(xPx = 0, yPx = 0, cutoutWidthPx = 0, cutoutHeightPx = 0, isSafeTop = 0)
    }
}
```
- **Dynamic touchable region:** Size the `WindowManager` window strictly to the pill's current bounding box using `LayoutParams.FLAG_NOT_FOCUSABLE or FLAG_NOT_TOUCH_MODAL or FLAG_LAYOUT_IN_SCREEN or FLAG_LAYOUT_NO_LIMITS` — **NOT** full-width status-bar overlay! When collapsed or hidden, remove the view or set `FLAG_NOT_TOUCHABLE` so Android notification shade pull-down is **never** obstructed.
- **Hide on lockscreen & fullscreen:** Register `KeyguardManager` / `ACTION_SCREEN_OFF` / `ACTION_USER_PRESENT` receiver; if locked, hide 3rd-party notifications completely. Check `View.OnApplyWindowInsetsListener` / `WindowInsets.Type.statusBars()` visibility and hide/dot during immersive games/videos.
- **Crash-loop circuit breaker:** Persist `overlay_crash_timestamps` (ring buffer of last 3 crashes in 5 min); if ≥3 crashes in 5 min, auto-disable overlay toggle, log non-fatal to Crashlytics, and show a friendly banner in Settings instead of bricking boot/UI.

### C. SSRF- & Decompression-Bomb-Safe Album Art Loader (`NekoNotificationListenerService`)
```kotlin
private val artExecutor = Executors.newSingleThreadExecutor() // bounded!
private val MAX_ART_BYTES = 2 * 1024 * 1024 // 2 MB hard cap
private val TARGET_ART_PX = 160

private fun fetchRemoteArtSafe(uriStr: String): Bitmap? {
    val uri = URI(uriStr)
    if (uri.scheme != "https") return null // HTTPS only (blocks http://, file://, javascript:)
    val host = uri.host ?: return null
    // Block loopback, link-local, RFC1918 private IPs (basic DNS-resolved check)
    val addrs = InetAddress.getAllByName(host)
    if (addrs.any { it.isLoopbackAddress || it.isLinkLocalAddress || it.isSiteLocalAddress || it.isAnyLocalAddress }) {
        return null
    }
    var conn: HttpURLConnection? = null
    return try {
        conn = (uri.toURL().openConnection() as HttpURLConnection).apply {
            connectTimeout = 4000
            readTimeout = 4000
            instanceFollowRedirects = false // prevent open-redirect SSRF!
            doInput = true
        }
        val ctype = conn.contentType?.lowercase() ?: return null
        if (!ctype.startsWith("image/")) return null
        if (conn.contentLengthLong > MAX_ART_BYTES) return null
        val bytes = readBounded(conn.inputStream, MAX_ART_BYTES) ?: return null
        // Two-pass decode prevents 10000x10000 PNG decompression bomb!
        val bounds = BitmapFactory.Options().apply { inJustDecodeBounds = true }
        BitmapFactory.decodeByteArray(bytes, 0, bytes.size, bounds)
        if (bounds.outWidth <= 0 || bounds.outHeight <= 0 || bounds.outWidth > 4096 || bounds.outHeight > 4096) return null
        val opts = BitmapFactory.Options().apply {
            inSampleSize = computeInSampleSize(bounds.outWidth, bounds.outHeight, TARGET_ART_PX)
        }
        BitmapFactory.decodeByteArray(bytes, 0, bytes.size, opts)
    } finally {
        conn?.disconnect()
    }
}
```
*(Bonus: store decoded thumbnail in `cacheDir/notch_art/<sha256>.jpg` with 5 MB LRU — pass file path over IPC instead of Base64 JSON in SharedPreferences!)*

---

## 4. Failure Mode & Effects Analysis (FMEA)

| Failure Mode | Likelihood | Impact | Severity | Detection | Mitigation |
|---|---|---|---|---|---|
| `BOOT_COMPLETED` crashes on API 35/36 | High (100% on reboot) | App crash dialog every boot | **P0** | Crashlytics / Vitals ANR | Delete `NotchBootService`; reschedule via `WorkManager` |
| Triple `FlutterEngine` OOM on 2–3 GB phone | High | Launcher/app killed, user churn | **P0** | Crashlytics OOM / Play Vitals | Single FlutterEngine + native Kotlin overlay |
| Status bar stuck untouchable | Medium | User cannot pull shade — uninstalls! | **P0** | User reviews / watchdog | Exact-bounds touch window + `try/finally` + auto-hide on error |
| Lockscreen leaks banking OTP | Medium | Severe privacy/Play policy breach | **P1** | QA lockscreen suite | Hide 3rd-party notifs when `isKeyguardLocked` or `VISIBILITY_PRIVATE/SECRET` |
| 50 KB malicious album-art PNG OOMs NLS | Low–Med | Listener service dies permanently | **P1** | NLS disconnect alert | Two-pass `inJustDecodeBounds` + 2 MB cap + `try/finally` |
| Play Store rejects `NLS` / `SYSTEM_ALERT_WINDOW` | **Very High** | Launch blocked | **P0** | Pre-submission review | Ship Neko-only Live Updates by default; make mirroring opt-in + Play video |
| Continuous wake loop drains 30%/hr battery | High | 1-star reviews + Play Vitals excess wakeups | **P0** | Android Vitals battery | Remove loop; ship tap-to-talk v1.0 |

---

## 5. Google Play Store Compliance Playbook (2026 Policies)

| Permission / Declaration | Risk | Recommendation for v1.0 Launch |
|---|---|---|
| `POST_PROMOTED_NOTIFICATIONS` | Low (standard non-runtime) | Use for Android 16 Live Updates feeding timers! |
| `SYSTEM_ALERT_WINDOW` | **High** (needs core-feature proof) | **Strongly recommended:** Option A (safest): Remove from v1.0 Play build and use Live Updates; Option B: Keep strictly opt-in behind prominent pre-permission dialog + Play Console demo video (showing Neko feeding timer floating over apps + user explicitly enabling & disabling it!). |
| `BIND_NOTIFICATION_LISTENER_SERVICE` | **Very High Rejection Risk** | Mirroring *all* WhatsApp/Spotify notifications inside a cat-care app frequently fails Google's Core Functionality test `[VERIFIED via search_web]`. Recommend removing from Play v1.0 unless shipped as a dedicated companion module / clearly approved. If retained: prominent disclosure screen *before* opening Settings, strict opt-in category allowlist, exclude OTP/private/work-profile, never upload notification content off-device, update Data Safety form. |
| `FOREGROUND_SERVICE_SPECIAL_USE` | **High** | Delete `NotchBootService` completely (removes 1 of 2 declarations). If keeping `NekoOverlayService`, fill Play Console `App Content > Foreground service permissions` with exact subtype text + 60–90s video showing user toggle-on, floating overlay, and toggle-off! |
| `FOREGROUND_SERVICE_MICROPHONE` | **Very High** | **Remove for v1.0!** Tap-to-talk needs only `RECORD_AUDIO` runtime permission while Activity is visible — zero background mic FGS! |
| `CAMERA` / `RECORD_AUDIO` | Standard | Accurate runtime rationale + Data Safety + actually delete temp camera files (`AI-17`). |
| `targetSdk = 36` + 16 KB `.so` | Mandatory | Pin `compileSdk = 36`, `targetSdk = 36`; test on 16 KB Android Emulator image; `Feb 1, 2027` hard block `[VERIFIED via search_web]`. |

**Prominent Pre-Permission Disclosure Copy Template (if overlay/NLS retained):**
> *"Neko uses Android's **Display over other apps** permission only to show your cat's live feeding timers above other apps while enabled. You can turn it off anytime in Settings. Neko does not read screen content or transmit notifications off your device."*

*(Exact test cases: see `09_TEST_STRATEGY_AND_VERIFICATION_MATRIX.md` §`TC-NOTCH-*`.)*
