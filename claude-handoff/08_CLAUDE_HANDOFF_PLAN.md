# 08 — Claude Engineering Agent Handoff Plan

**Source Audit:** `00_SETUP_AND_BASELINE.md` through **`11_CLAUDE_EXECUTION_KIT.md`** (HEAD `89928f86`, release-ready dossier)  
**Kickoff Companion:** Start with **`11_CLAUDE_EXECUTION_KIT.md`** (Decision Sheet D1–D8, drop-in `CLAUDE.md`, and 7 focused session prompts) + **`10_PLAY_LAUNCH_LEGAL_AND_OPS.md`** (Data Safety, Legal, IP/Licenses, `READ_MEDIA_IMAGES` strip, Vitals & SRE runbook).  
**Total Tickets:** **138 actionable tickets** (`25 P0` | `60 P1` | `48 P2` | `5 P3`) *(+ 1 `PASS/Keep`: `SEC-16`)*  
**Execution Rule for Claude:** Complete workstreams **in order (`WS-1 → WS-6`)**. Do NOT start `WS-3` or `WS-5` code until humans answer Section 5 of `00_EXECUTIVE_SUMMARY.md` where noted (`[DECISION]`). Never commit `.env`, `google-services.json`, or `*.jks`. Every workstream cites its exact gate tests (`TC-*`) in **`09_TEST_STRATEGY_AND_VERIFICATION_MATRIX.md`**.

---

## Dependency-Ordered Remediation Roadmap

```mermaid
flowchart LR
    WS1["WS-1: Security & Secrets<br/>(Immediate, Day 1–2)"] --> WS2["WS-2: SDK Upgrade, Build<br/>& Hygiene (Day 3–5)"]
    WS2 --> WS4["WS-4: DB, Local Storage<br/>& Auth Hardening (Wk 2)"]
    WS2 --> WS3["WS-3: Native Overlay &<br/>Voice Overhaul (Wk 2–4)"]
    WS4 --> WS5["WS-5: AI Gateway, Safety<br/>& Quotas (Wk 3–4)"]
    WS3 --> WS6["WS-6: Observability, Tests,<br/>Perf & Play Compliance (Wk 4–5)"]
    WS4 --> WS6
    WS5 --> WS6
```

---

## WS-1: Security, Secret Rotation & Emergency Containment

### `SEC-01` | **P0** | **Patch (Manual Rotation + History Purge)**
- **Affected Files & Lines:** Git history `f90bb074` → `89928f86` (`.env (for the judges)`)
- **Root Cause:** Live Firebase, Hack Club AI (`sk-hc-v...a056`), and Hack Club Search (`sk-hcs-...ce5b`) credentials committed to git.
- **Exact Failure Scenario:** Anyone cloning/scraping git history extracts working API keys permanently.
- **Recommended Implementation Spec:** (1) Revoke `HACKCLUB_API_KEY` & `SEARCH_API_KEY` immediately in dashboard (human step). (2) Restrict `FIREBASE_API_KEY` in GCP Console by Android package name + SHA-1 + allowed APIs; rotate if previously unrestricted. (3) Update `.gitignore` to block `.env*` (`!.env.example`). (4) Run `git filter-repo` if repo ever goes public, force-push, and notify collaborators.
- **Breaking Changes / Migrations:** All devs regenerate local `.env` from secret manager.
- **Verification & Test Criteria:** `gitleaks detect --source . --verbose` exits `0` with 0 leaks across full git history.

### `SEC-02` | **P0** | **Full Rewrite (Keystore Rotation)**
- **Affected Files & Lines:** Git history `cdd41072` → `163aa541` (`release-key.jks`, 2,245 B)
- **Root Cause:** Binary Android keystore committed to repo root (not matched by `android/.gitignore`).
- **Exact Failure Scenario:** Offline GPU crack recovers keystore password and signs malicious APKs impersonating Neko.
- **Recommended Implementation Spec:** Generate brand-new RSA 4096 / PKCS12 upload key outside git; store in GitHub Actions Encrypted Secrets / GCP Secret Manager; enroll in **Google Play App Signing**; purge `release-key.jks` via `git filter-repo`.
- **Breaking Changes / Migrations:** New SHA-1/SHA-256 registered in Firebase Console & Google Cloud OAuth credentials.
- **Verification & Test Criteria:** `git log --all -- '*.jks' '*.keystore'` returns empty; `apksigner verify --print-certs app-release.aab` shows new upload key.

### `SEC-04` | **P0** | **Refactor**
- **Affected Files & Lines:** `android/app/build.gradle.kts:37-53`
- **Root Cause:** `signingConfig = signingConfigs.getByName("debug")`.
- **Exact Failure Scenario:** Play Store rejects upload; sideloaded APKs share universal debug key.
- **Recommended Implementation Spec:** Load `storeFile`, `storePassword`, `keyAlias`, `keyPassword` from `key.properties` or CI env vars inside `signingConfigs.create("release")`; fail release build explicitly if missing (never fall back to debug!).
- **Breaking Changes / Migrations:** Requires CI signing secrets for release builds.
- **Verification & Test Criteria:** `gradlew assembleRelease` fails when env vars absent; succeeds and verifies non-debug cert when supplied.

### `SEC-05` | **P1** | **Refactor** `[DECISION: final package ID]`
- **Affected Files & Lines:** `android/app/build.gradle.kts:10,25`, Kotlin package path `com/example/neko/*`
- **Root Cause:** Template `com.example.neko` retained.
- **Exact Failure Scenario:** Google Play hard-rejects `com.example.*`.
- **Recommended Implementation Spec:** Rename `namespace`, `applicationId`, and Kotlin package to confirmed reverse-domain ID; regenerate `google-services.json` and OAuth clients.
- **Breaking Changes / Migrations:** Treated as brand-new Android app ID (acceptable pre-launch).
- **Verification & Test Criteria:** `rg "com\.example\.neko"` returns 0 matches; build + Google Sign-In succeeds on device.

### `SEC-08` | **P1** | **Patch**
- **Affected Files & Lines:** `NotchBridge.kt:139-147`, `chat_message_bubble.dart:102-108`, `hey_neko_page.dart:343`, `search_service.dart:148-158`
- **Root Cause:** `Intent.ACTION_VIEW` / `launchUrl(Uri.parse(url))` performed with zero scheme validation.
- **Exact Failure Scenario:** Prompt-injected AI or search result triggers `tel:`, `sms:`, `file:`, `javascript:`, or malicious `intent://` deep link.
- **Recommended Implementation Spec:** Add single `isSafeExternalHttpsUrl(String raw)` helper (`Uri.tryParse`, `scheme == 'https'`, `host.isNotEmpty`, reject userinfo `@` spoofing) in both Dart (`core/utils/safe_url.dart`) and Kotlin (`NotchBridge.kt`). Reuse everywhere.
- **Breaking Changes / Migrations:** Non-HTTPS URLs rejected silently with snackbar warning.
- **Verification & Test Criteria:** Unit tests asserting `javascript:`, `http:`, `intent:`, `file:`, `tel:`, `content:` rejected and `https://example.com` accepted.

### `SEC-11` | **P1** | **Patch**
- **Affected Files & Lines:** `file_picker_service.dart:28-36`, `document_repository.dart:47-55,84-88`, `documents_section.dart:54`
- **Root Cause:** Extension-only filter, arbitrary suffix passthrough, no size limit, unvalidated `OpenFilex.open()`.
- **Exact Failure Scenario:** Renaming `.apk`/malware to `.pdf` saves and launches; picking 500 MB file OOM-crashes app.
- **Recommended Implementation Spec:** Enforce 15 MB max file size before reading bytes; stream-copy file instead of `readAsBytes()`; sniff magic bytes (`%PDF-`, JPEG `FF D8 FF`, PNG `89 50 4E 47`, WebP `RIFF...WEBP`, HEIC `ftyp`); allowlist output extensions (`pdf|jpg|jpeg|png|webp|heic`); handle `OpenFilex` MIME explicitly.
- **Breaking Changes / Migrations:** Rejects unsupported/oversized files with clear `AppException`.
- **Verification & Test Criteria:** Unit tests for magic-byte mismatch (`.pdf` containing `MZ`/`PK`), oversized file rejection, and valid PDF/JPEG pass.

---

## WS-2: Core Architecture, SDK Upgrades & Build Hygiene

### `PLAT-01` | **P0** | **Refactor**
- **Affected Files & Lines:** `pubspec.yaml`, `android/app/build.gradle.kts:11,31-32,57-81`, `android/settings.gradle.kts:22-24`, `android/gradle.properties:17,22`, `android/gradle/wrapper/gradle-wrapper.properties`, `android/app/proguard-rules.pro`
- **Root Cause:** Floating `compileSdk`/`targetSdk`, old FlutterFire v2/v4 (`firebase_core 2.32`, `firebase_auth 4.16`, `cloud_firestore 4.17`), `google_sign_in 6.3`, `go_router 14.8`, `riverpod 2.6`, `file_picker 8.3`, `open_filex 4.7`, `permission_handler 12.0`, stale `rive` NDK flags & `firebase-messaging:23.4.1`, unverified 16 KB `.so` page alignment.
- **Exact Failure Scenario:** Play Store rejects target SDK < 36 (mandatory Aug 31, 2026); 16 KB devices crash with `UnsatisfiedLinkError`; `firebase_auth` 4.x `PigeonUserDetails` bug persists.
- **Recommended Implementation Spec:** Upgrade to latest stable Flutter (3.50+ / Dart 3.14+), pin `compileSdk = 36`, `targetSdk = 36`, `minSdk = 24` (or 26 if agreed); upgrade FlutterFire to latest aligned BoM, `google_sign_in 7.x`, `flutter_riverpod 3.x`, `go_router 17.x`, `freezed 4.x`, `build_runner 2.16+`, `file_picker 13.x`, `open_filex 5.x`, `permission_handler 14.x`; remove stale `rive.*`, `firebase-messaging:23.4.1`, `kotlinx-coroutines-play-services:1.7.3`; add `distributionSha256Sum` to Gradle wrapper; verify all native `.so` are 16 KB aligned.
- **Breaking Changes / Migrations:** Riverpod 3, GoRouter 17, Freezed 4, and `google_sign_in 7` API migrations; regenerate `.g.dart`/`.freezed.dart`.
- **Verification & Test Criteria:** `flutter pub get && flutter analyze && flutter test && flutter build appbundle --release --obfuscate --split-debug-info=build/symbols` passes; CI ELF alignment check confirms 16 KB alignment (`0x4000`) on all `arm64-v8a` `.so` files.

### `SEC-07` | **P2** | **Refactor**
- **Affected Files & Lines:** `android/build.gradle.kts`, `android/gradle/verification-metadata.xml` (new)
- **Root Cause:** No Gradle artifact integrity verification after deleting `gradle.lockfile` in `6315504`.
- **Exact Failure Scenario:** Compromised Maven artifact silently enters release APK.
- **Recommended Implementation Spec:** Generate `verification-metadata.xml` with SHA-256 checksums for non-`io.flutter` Maven deps (or Gradle version catalog `libs.versions.toml` + selective locking excluding `io.flutter:*`).
- **Breaking Changes / Migrations:** Regenerate checksums on intentional native dependency bumps.
- **Verification & Test Criteria:** `gradlew :app:dependencies --write-verification-metadata sha256` (filtered) + CI build passes offline/verified.

### `PERF-06` | **P2** | **Patch**
- **Affected Files & Lines:** `pubspec.yaml`, `assets/animations/{Le Petit Chat _Cat_ Noir,loader_cat}.json`, `assets/images/{neko_logo,sleeping_cat}.png`, `assets/images/avatars/avatar_{3,6,8}.jpg`
- **Root Cause:** Unused packages (`cached_network_image`, `animated_text_kit`, `cupertino_icons`, `google_fonts`) and dead assets shipped in APK.
- **Exact Failure Scenario:** Bloated APK download size & unnecessary transitive plugins (`sqflite*`!).
- **Recommended Implementation Spec:** Remove dead deps & dead assets; re-export `avatar_3/6/8.jpg` as square `512×512` WebP; audit `404 Sleep Cat.json` embedded data URI & asset licenses (CC0/commercial).
- **Breaking Changes / Migrations:** Use system Roboto in `GoogleSignInButton`.
- **Verification & Test Criteria:** Compare `flutter build appbundle --analyze-size` before/after (expect ~10–15 MB savings including MP3 removal in `PERF-01`).

### `PERF-07` | **P2** | **Patch**
- **Affected Files & Lines:** `android/app/src/main/res/mipmap-*`
- **Root Cause:** Legacy square launcher PNGs only; no adaptive or monochrome icon.
- **Exact Failure Scenario:** Awkward cropping on modern Android launchers; fails Android 13–16 themed icon polish.
- **Recommended Implementation Spec:** Add `mipmap-anydpi-v26/ic_launcher.xml` with foreground/background/monochrome vector or crisp PNG layers.
- **Verification & Test Criteria:** Inspect launcher icon across Pixel circle, Samsung squircle, and themed monochrome mode.

### `PERF-08` | **P2** | **Refactor**
- **Affected Files & Lines:** `android/gradle.properties:17,22`, `android/app/src/main/AndroidManifest.xml:36`, `analysis_options.yaml`
- **Root Cause:** Leftover `rive.ndk.version` & `suppressMinSdkVersionError`; missing `enableOnBackInvokedCallback="true"`; weak lint rules.
- **Exact Failure Scenario:** Android 16 predictive-back inconsistencies; preventable async/leak bugs escape analyzer.
- **Recommended Implementation Spec:** Remove stale flags; add `enableOnBackInvokedCallback="true"`; enable `strict-casts`, `strict-inference`, `strict-raw-types`, `unawaited_futures`, `cancel_subscriptions`, `close_sinks`, `use_build_context_synchronously`.
- **Verification & Test Criteria:** `flutter analyze` exits `0` with strict rules enabled.

### `PLAT-02` | **P2** | **Patch**
- **Affected Files & Lines:** `assets/images/google-icon.svg`, `lib/shared/widgets/google_sign_in_button.dart:9,49`
- **Root Cause:** Uses monochrome Font Awesome Free 7.3.0 `"G"` and runtime `google_fonts` Roboto fetch.
- **Exact Failure Scenario:** Google Sign-In branding policy violation during OAuth/Play review; offline/cold-start font flash.
- **Recommended Implementation Spec:** Replace with official Google 4-color `"G"` asset + local system `'Roboto'` font family; delete `google_fonts` dep.
- **Verification & Test Criteria:** Visual verification against Google Identity Branding Guidelines; zero runtime HTTP requests on login screen.

### `PLAT-03` | **P3** | **Patch**
- **Affected Files & Lines:** `lib/shared/motion/page_transitions.dart:495`, `lib/features/onboarding/data/onboarding_options.dart:10-25`, `lib/features/onboarding/ui/widgets/choice_card.dart`, `lib/shared/widgets/neko_mascot.dart`
- **Root Cause:** Dead code & copy leftovers (`"dog-paw motif"`, unused `OnboardingOptions.breeds`, unused `choice_card.dart`, pass-through `NekoMascot`).
- **Recommended Implementation Spec:** Delete dead files/constants; fix comment.
- **Verification & Test Criteria:** `flutter analyze` + `flutter test` pass.

### `OBS-08` | **P3** | **Patch**
- **Affected Files & Lines:** `Documentation/*`, `README.md`, `.vscode/*`, `.kiro/specs/*`, `.env.example`
- **Root Cause:** 76+ MB GIFs in git, accidental `.vscode/` configs, stale Security Scan screenshots (1.2k LOC non-Dart scan pre-leak), false README claims (Firebase Storage sync, "no secrets").
- **Exact Failure Scenario:** Slow CI clones, misleading docs for engineers/reviewers.
- **Recommended Implementation Spec:** Move GIFs to Releases/CDN; remove `.vscode/` & stale screenshots; update `README.md` & `.env.example` accurately; archive `.kiro/specs/`.
- **Verification & Test Criteria:** Working tree drops from 86 MB to `<5 MB`.

---

## WS-3: Notch / Dynamic Island & Voice Overhaul `[DECISION: Play permission scope & wake word]`

### `NOTCH-01` | **P0** | **Full Rewrite**
- **Affected Files & Lines:** `notch_overlay_service.dart:58-64,131`, `notch_pill.dart:66,913-915`, `styles.xml`
- **Root Cause:** Hardcoded `topInset = 28` & `OverlayAlignment.topCenter`; zero `DisplayCutout` API usage; missing `windowLayoutInDisplayCutoutMode`.
- **Exact Failure Scenario:** Pill misses left/right camera punch-holes, collides with deep cutouts, floats wrong on foldables/split-screen/rotation.
- **Recommended Implementation Spec:** Implement native Kotlin `CutoutGeometryResolver` using `WindowManager.currentWindowMetrics.windowInsets.displayCutout` (`boundingRects`, `safeInsetTop`, API 28–29 fallback), repositioning dynamically on `onConfigurationChanged` / `ComponentCallbacks`. Add `shortEdges`/`always` cutout mode in `styles.xml`.
- **Breaking Changes / Migrations:** Replaces `flutter_overlay_window` positioning logic completely.
- **Verification & Test Criteria:** Device/emulator matrix test: center punch-hole, left punch-hole, right punch-hole, teardrop, notchless, foldable unfolded, landscape, split-screen, 1.5x–4.0x DPI, 2.0x font scale.

### `NOTCH-02` | **P0** | **Full Rewrite**
- **Affected Files & Lines:** `notch_overlay_service.dart:129-130`, `notch_pill.dart:854-856`
- **Root Cause:** `showOverlay` passes px (`toPx()`), `resizeOverlay` passes dp.
- **Exact Failure Scenario:** Overlay spawns ~3× oversized on high-DPI phones before snapping.
- **Recommended Implementation Spec:** Eliminated by native Kotlin overlay (single explicit `TypedValue.applyDimension(COMPLEX_UNIT_DIP, ...)` helper everywhere).
- **Verification & Test Criteria:** Verify initial rendered dimensions match target dp ±1px across mdpi/xhdpi/xxhdpi/xxxhdpi.

### `NOTCH-11` | **P0** | **Full Rewrite**
- **Affected Files & Lines:** `NotchBootService.kt:26-49`, `lib/main.dart:130-137`, `lib/core/notch/overlay/notch_overlay_entry.dart`
- **Root Cause:** 3 separate `FlutterEngine`s (main + overlay + boot host registering all plugins via `GeneratedPluginRegistrant`).
- **Exact Failure Scenario:** 80–160 MB RAM overhead OOM-kills overlay/app on 2–4 GB phones; boot notification hangs forever on error.
- **Recommended Implementation Spec:** Delete `NotchBootService.kt`, `overlayMain`, `notchBootMain`, and `flutter_overlay_window`. Render overlay UI in **native Kotlin + Jetpack Compose (or Views)** inside one `NekoOverlayService` (~2–6 MB RAM). Communicate with main Flutter UI via Pigeon type-safe channel. Default feeding timers to Android 16 Live Updates / standard ongoing notification.
- **Breaking Changes / Migrations:** Removes `flutter_overlay_window` dependency.
- **Verification & Test Criteria:** `dumpsys meminfo <pkg>` shows single Dart VM & overlay RSS `<15 MB`; zero `OutOfMemoryError` under monkey test.

### `NOTCH-12` | **P0** | **Full Rewrite**
- **Affected Files & Lines:** `BootReceiver.kt:18-42`, `AndroidManifest.xml:107-115`
- **Root Cause:** Subscribes to `LOCKED_BOOT_COMPLETED` without `directBootAware` & reads CE prefs; calls `startForegroundService(specialUse)` from `BOOT_COMPLETED` with no try/catch (illegal on Android 15/16).
- **Exact Failure Scenario:** Instant crash on every phone reboot.
- **Recommended Implementation Spec:** Drop `LOCKED_BOOT_COMPLETED` & `QUICKBOOT_POWERON` (keep only `BOOT_COMPLETED` if needed). Never call `startForegroundService(specialUse)` from `BOOT_COMPLETED` — schedule timer restoration via `WorkManager` / `AlarmManager` (inexact) and post standard notification if a feeding timer is active; resume overlay next time user opens app or via permitted trigger. Wrap any service start in try/catch for `ForegroundServiceStartNotAllowedException`.
- **Verification & Test Criteria:** `adb shell am broadcast -a android.intent.action.BOOT_COMPLETED` on API 35 & API 36 emulator logs 0 crashes.

### `NOTCH-13` | **P0** | **Refactor**
- **Affected Files & Lines:** `HeyNekoListenerService.kt:33-34,88-93`, `MainActivity.kt:55-68`
- **Root Cause:** Uncaught `SecurityException` / `ForegroundServiceStartNotAllowedException` on mic FGS start.
- **Exact Failure Scenario:** App crashes if permission revoked mid-IPC or Activity backgrounds during `MethodChannel` call.
- **Recommended Implementation Spec:** Wrap both call sites in try/catch (`SecurityException`, `IllegalStateException` / `ForegroundServiceStartNotAllowedException`), return typed error to Dart so toggle reverts cleanly.
- **Verification & Test Criteria:** Revoke mic permission in Settings & trigger service start on API 34–36; verify graceful fallback, zero crash.

### `NOTCH-14` | **P0** | **Full Rewrite** `[DECISION: remove wake word for v1.0 vs licensed DSP SDK]`
- **Affected Files & Lines:** `wake_word_controller.dart:288-303`, `HeyNekoListenerService.kt`
- **Root Cause:** Infinite `450ms/900ms` `SpeechRecognizer` restart loop as fake background wake word.
- **Exact Failure Scenario:** Rapid battery drain, nonstop OS chimes, STT throttling, OEM kills, Play Store rejection.
- **Recommended Implementation Spec:** **Recommended v1.0:** Remove continuous background wake-word loop & `FOREGROUND_SERVICE_MICROPHONE`; ship tap-to-talk + home-screen widget / quick-settings tile. **If v2.0 wake word needed:** Integrate offline DSP/TFLite engine (Porcupine/openWakeWord) running inside a low-power native audio thread with explicit opt-in & exponential backoff.
- **Breaking Changes / Migrations:** Settings toggle updated to match chosen scope.
- **Verification & Test Criteria:** 8-hour idle battery test shows `<1%` drain attributable to Neko; zero background mic indicator when not actively talking.

### `AI-04` | **P0** | **Full Rewrite**
- **Affected Files & Lines:** `wake_word_controller.dart:49,270`, `speech_service.dart:95-103`
- **Root Cause:** Claims "on-device" STT while omitting `onDevice: true` — streaming continuous ambient audio to cloud STT.
- **Exact Failure Scenario:** Privacy/GDPR violation, misleading Play Data Safety form.
- **Recommended Implementation Spec:** Tied to `NOTCH-14`. For tap-to-talk, pass `onDevice: true` when device supports offline recognizer (`supportsOnDevice`), or explicitly disclose cloud speech processing before first mic use. Add `dispose()` cleanup to `SpeechService`.
- **Verification & Test Criteria:** Packet capture during idle/listening confirms zero unexpected audio egress when `onDevice: true` (or explicit consent shown first).

### `NOTCH-03` | **P1** | **Patch**
- **Affected Files & Lines:** `lib/main.dart:78-81`
- **Root Cause:** Allows `DeviceOrientation.portraitDown`.
- **Exact Failure Scenario:** Cutout moves to bottom while overlay stays at top.
- **Recommended Implementation Spec:** Lock to `[DeviceOrientation.portraitUp]` only (for phone portrait layouts).
- **Verification & Test Criteria:** Rotate device 180° — stays upright.

### `NOTCH-04` | **P1** | **Full Rewrite**
- **Affected Files & Lines:** `notch_pill.dart:864-878,922-938`
- **Root Cause:** Entire overlay window becomes touch-blocking (`defaultFlag`) whenever activity present; swallows `updateFlag` failures.
- **Exact Failure Scenario:** Blocks notification-shade pull-down & leaves invisible dead tap zone on status bar.
- **Recommended Implementation Spec:** In native Kotlin overlay, size `WindowManager.LayoutParams` tightly to visible pill rect + `FLAG_NOT_FOCUSABLE | FLAG_NOT_TOUCH_MODAL` + dynamic touchable region; never swallow system edge-pull gestures unless expanded. Log/recover failed flag updates.
- **Verification & Test Criteria:** Device test: pull down shade from top edge and tap app back buttons immediately adjacent to pill with music playing.

### `NOTCH-05` | **P1** | **Full Rewrite**
- **Affected Files & Lines:** `notch_pill.dart:775`
- **Root Cause:** `_minimizedH = 5 + 24 + topInset` (~57–80dp) hangs over app toolbars.
- **Exact Failure Scenario:** Covers tabs/back arrows when music is paused.
- **Recommended Implementation Spec:** In native Kotlin overlay, keep collapsed pill strictly inside cutout/status-bar band (`height <= safeInsetTop`), using `TouchDelegate`/expanded invisible padding only horizontally where safe — never vertically over app content.
- **Verification & Test Criteria:** Visual overlap test against Gmail, Chrome, YouTube, and Settings headers on 5 screen sizes.

### `NOTCH-15` | **P1** | **Full Rewrite**
- **Affected Files & Lines:** `notch_overlay_service.dart:132`, `notch_overlay_entry.dart:72`, `NekoNotificationListenerService.kt:148-160`, `NotchBridge.kt:211-225`
- **Root Cause:** `visibilityPublic`, ignores `VISIBILITY_PRIVATE`/`SECRET` & work profiles, persists plaintext notification title/body to SharedPreferences.
- **Exact Failure Scenario:** Banking OTPs / private DMs display on lockscreen & sit readable in app XML.
- **Recommended Implementation Spec:** Gate display on `!keyguardManager.isKeyguardLocked` (or redact body); drop `VISIBILITY_SECRET` & work-profile `userHandle` notifications; **never persist notification title/body** to disk (structural metadata like timer `endsAtMs` only!).
- **Verification & Test Criteria:** Post `VISIBILITY_PRIVATE` test notification while locked — redacted/hidden; inspect prefs XML — zero notification text.

### `NOTCH-16` | **P1** | **Refactor**
- **Affected Files & Lines:** `NekoNotificationListenerService.kt:381-416`
- **Root Cause:** Raw `Thread{}`, no byte cap/`inSampleSize`, unsynchronized fields, sync `content://`/`file://` on binder thread, sync JPEG+Base64.
- **Exact Failure Scenario:** 4000×4000 PNG OOM-kills service; slow ContentProvider ANRs listener; race drops/corrupts art.
- **Recommended Implementation Spec:** Use single bounded `Executors.newFixedThreadPool(2)` (or Coroutine dispatcher with cancellation); block `file://` URIs; validate `Content-Type: image/*`, max 2 MB read limit, decode bounds (`inJustDecodeBounds`) + `inSampleSize` to ≤160px; protect shared state with `@Volatile`/Mutex; pass cached file URI / raw PNG bytes (not JSON Base64).
- **Verification & Test Criteria:** Robolectric test with 50 MB fake image & rapid 50-track skip burst confirms bounded RAM & no ANR/race.

### `NOTCH-17` | **P1** | **Refactor**
- **Affected Files & Lines:** `NotchBridge.kt:49`, `NekoNotificationListenerService.kt:61-70`, `MainActivity.kt:22-24`
- **Root Cause:** Static `FlutterEngine` ref leak; missing `onDestroy()` unregister in NLS; unconditional `sink = null` in `onCancel`.
- **Exact Failure Scenario:** Engine GC blocked after teardown; Binder callback leaks.
- **Recommended Implementation Spec:** Remove static engine ref (native overlay rewrite); add `onDestroy()` calling `onListenerDisconnected()` cleanup; guard `if (NotchBridge.sink === events) NotchBridge.sink = null`.
- **Verification & Test Criteria:** LeakCanary check over 20 start/stop cycles shows 0 retained `FlutterEngine`/`Activity`/`Service` leaks.

### `NOTCH-18` | **P1** | **Patch**
- **Affected Files & Lines:** `notch_channels.dart:38-95`, `NotchPreferencesCompat.kt:25-39`
- **Root Cause:** Dual writes produce `flutter.flutter.*` garbage keys + sync `.commit()`.
- **Exact Failure Scenario:** Disk fsync ANRs on main thread; wasted duplicate prefs.
- **Recommended Implementation Spec:** Standardize on single key name (no manual `flutter.` prefix in Dart) + Jetpack `DataStore` (or `.apply()`).
- **Verification & Test Criteria:** Unit test inspecting written XML keys confirms zero `flutter.flutter.*` entries.

### `NOTCH-19` | **P1** | **Full Rewrite**
- **Affected Files & Lines:** `notch_controller.dart:445`, `notch_overlay_entry.dart:81`
- **Root Cause:** Hardcoded `700ms` sleep waiting for 2nd FlutterEngine boot.
- **Exact Failure Scenario:** Dropped timers/themes on slow/low-RAM phones.
- **Recommended Implementation Spec:** Eliminated by native Kotlin overlay (or explicit `"overlay_ready"` ACK handshake if keeping interim bridge).
- **Verification & Test Criteria:** Cold start under CPU throttling reliably shows restored feeding timer 10/10 times.

### `NOTCH-20` | **P1** | **Patch** *(eliminated if `NOTCH-11` rewrites first)*
- **Affected Files & Lines:** `notch_pill.dart:410-427`
- **Root Cause:** `_clearAll()` does not cancel/clear `_timerEnders`.
- **Exact Failure Scenario:** Phantom vibration fires minutes after notch disabled.
- **Recommended Implementation Spec:** Cancel and clear `_timerEnders` inside `_clearAll()`.
- **Verification & Test Criteria:** Unit/widget test: push timer → clear → advance fake clock → 0 haptic calls.

### `NOTCH-21` | **P1** | **Patch** *(eliminated if `NOTCH-11` rewrites first)*
- **Affected Files & Lines:** `NotchBridge.kt:287-290`
- **Root Cause:** `mediaShownDirect` never resets when overlay restarts/clears.
- **Exact Failure Scenario:** Sends `update` instead of `push`, music vanishes permanently.
- **Recommended Implementation Spec:** Make overlay command idempotent (upsert semantics — `push` inserts or updates!).
- **Verification & Test Criteria:** Restart overlay while music playing → card reappears.

### `NOTCH-22` | **P1** | **Patch**
- **Affected Files & Lines:** `NotchBridge.kt:139-147`
- **Root Cause:** Duplicate of `SEC-08` on native Kotlin bridge (`launchUrl`). Fix alongside `SEC-08`.
- **Verification & Test Criteria:** Covered by `SEC-08` tests.

### `NOTCH-23` | **P1** | **Refactor**
- **Affected Files & Lines:** `MainActivity.kt:77-86`, `NekoOverlayService`
- **Root Cause:** Assumes `SYSTEM_ALERT_WINDOW` grants BAL unconditionally on Android 14–16; fires on lockscreen; no fullscreen video/game hiding.
- **Exact Failure Scenario:** Silent launch block on API 35/36; overlays cover YouTube fullscreen/games.
- **Recommended Implementation Spec:** Use notification/full-screen intent where appropriate, check `KeyguardManager.isKeyguardLocked`, add auto-hide in immersive/fullscreen mode (`WindowInsets.Type.statusBars()` visibility / user setting).
- **Verification & Test Criteria:** Test on API 35/36 physical device with fullscreen YouTube and locked screen.

### `NOTCH-06`–`NOTCH-10`, `NOTCH-24`–`NOTCH-31` | **P2** | **Patch / Refactor**
- Summary of all 13 `P2` Notch tickets (exact details in `02_NOTCH_AND_ANDROID_PLATFORM.md`):
  - `NOTCH-06` (`notch_overlay_service.dart:33-34`): Remove hardcoded `3.0` DPR fallback.
  - `NOTCH-07` (`notch_overlay_entry.dart:83-85`): Pass `topInset` in `runNotchBoot`.
  - `NOTCH-08` (`notch_pill.dart:1141,1666`, `notch_controller.dart:367`): Replace English-only substring matchers with `packageName`/`category` checks + localized strings.
  - `NOTCH-09` (`notch_pill.dart:1645`): Remove fake static minimap; show clean maneuver card + ETA text.
  - `NOTCH-10` (`notch_pill.dart`, `notch_theme_mapper.dart`): Add `Semantics`, "Open in Neko" for >3-line AI answers, raise accent contrast floor to `4.5:1` for text.
  - `NOTCH-24` (`notch_pill.dart:267-306`): Cap `_stack` at 8 items, coalesce by `packageId + category`.
  - `NOTCH-25` (`notch_pill.dart:121-131`): Dispose `ui.Codec` and unmounted `ui.Image`.
  - `NOTCH-26` (`notch_pill.dart:2356-2409`): Single shared countdown ticker that stops at `0`.
  - `NOTCH-27` (`notch_controller.dart:495`, `notch_activity.dart:177`): Stop persisting base64 album art in prefs; check `progress.isFinite`.
  - `NOTCH-28` (`NotchBridge.kt:32-33`): Eliminated by removing `flutter_overlay_window`.
  - `NOTCH-29` (`notch_overlay_entry.dart:89-105`): Filter expired timers on boot + add error handlers.
  - `NOTCH-30` (`AndroidManifest.xml`): Add OEM battery-helper link + crash-loop backoff counter (`max 3 crashes/10min` -> auto-disable overlay).
  - `NOTCH-31` (`NotchBridge.launchApp`): Log/handle null launch intent gracefully across Android 11+ package visibility.
- **Verification & Test Criteria:** Covered by native Kotlin overlay unit tests (Robolectric) + Dart `NotchController` unit tests + real-device matrix QA.

---

## WS-4: Database, Local Storage & Authentication Hardening

### `DB-01` | **P0** | **Full Rewrite**
- **Affected Files & Lines:** `local_storage_service.dart:19,41,88,129`, `document_provider.dart:15-19`
- **Root Cause:** Un-namespaced Hive 2.2.3 (abandoned) & unencrypted `/appDocs/neko/cats/` files.
- **Exact Failure Scenario:** User B accesses User A's vet docs/photos on shared device; lost on reinstall; abandoned library fails future Dart/Flutter upgrades.
- **Recommended Implementation Spec:** Replace Hive 2.2.3 with **Drift (SQLite + `sqlcipher_flutter_libs`)** storing per-UID database file `neko_<uid>.db` with encryption key wrapped in Android Keystore (`flutter_secure_storage`). Scope disk folder to `<appDocs>/neko/<sha256(uid)>/<safeUuid>/`. Implement explicit cloud-sync decision (`[DECISION]`).
- **Breaking Changes / Migrations:** One-time migration on upgrade if existing beta installs exist.
- **Verification & Test Criteria:** Unit/integration tests: sign in User A → save doc → sign out → sign in User B → 0 docs visible & User A file deleted.

### `DB-02` | **P0** | **Full Rewrite**
- **Affected Files & Lines:** `chat_history_provider.dart:15,65,91-96`
- **Root Cause:** All conversations serialized as 1 JSON string in `SharedPreferences`.
- **Exact Failure Scenario:** Multi-MB XML parsed on every cold start → ANR/OOM; silently lost on sign-out.
- **Recommended Implementation Spec:** Move `conversations` and `messages` tables into the UID-scoped Drift/SQLCipher DB from `DB-01` with indexed `updatedAt DESC` cursor pagination (20 per page) + optional cloud sync. Delete legacy `chat_history_v1*` keys after migration.
- **Verification & Test Criteria:** Benchmark test with 500 conversations × 40 messages (20,000 rows): cold load page 1 `<50ms`, zero XML bloat.

### `DB-03` | **P0** | **Refactor**
- **Affected Files & Lines:** `firestore.rules:9-12`
- **Root Cause:** Zero schema/size/type/rate validation beyond UID equality.
- **Exact Failure Scenario:** Authenticated attacker writes 1 MB junk payloads & 100k docs to inflate bills/crash client.
- **Recommended Implementation Spec:** Write strict Firestore rules validating exact allowed keys (`keys().hasOnly([...])`), types, string lengths (`name <= 50`, `breed <= 80`), numeric ranges (`ageMonths >= 0 && <= 480`, `weightKg > 0 && <= 30`), immutable `createdAt`, `schemaVersion == 1`, and server-enforced cat-count cap (e.g., `<= 25` via Cloud Function or counter doc). Deploy & test with **Firebase Emulator Suite**.
- **Breaking Changes / Migrations:** Existing invalid docs cleaned up before rule rollout.
- **Verification & Test Criteria:** `@firebase/rules-unit-testing` suite asserting valid writes pass and oversized/extra-field/negative/cross-UID/unauthenticated writes ALL fail with `PERMISSION_DENIED`.

### `DB-04` | **P0** | **Full Rewrite**
- **Affected Files & Lines:** `local_storage_service.dart:54-75,123-147,177`, `document_repository.dart:47`
- **Root Cause:** Unbounded `readAsBytes()`, `_safeId` collisions, unbounded `_safeName`, `_isInsideRoot` only on delete, non-atomic Hive array RMW.
- **Exact Failure Scenario:** 500 MB upload OOMs; `../` or 255-byte name crashes/escapes; concurrent uploads drop metadata.
- **Recommended Implementation Spec:** Solved by `DB-01` (UUID filenames + Drift ACID transactions + 15 MB stream copy + `_isInsideRoot` checked on ALL read/write/delete ops + canonical path check).
- **Verification & Test Criteria:** Unit tests: concurrent 10-doc upload retains all 10; `../../evil`, `a/b` vs `a_b`, 300-char filename all handled safely without collision or crash.

### `AUTH-01` | **P0** | **Implement**
- **Affected Files & Lines:** `auth_repository.dart`, `settings_screen.dart`, new backend function `deleteAccount` + hosted web page
- **Root Cause:** Zero account deletion flow (in-app or web).
- **Exact Failure Scenario:** Guaranteed Google Play Store rejection/removal.
- **Recommended Implementation Spec:** Add "Delete account" in Settings (`_AccountCard` danger zone) requiring recent re-auth (`EmailAuthProvider.credential` or Google re-auth). Call backend HTTPS Callable `deleteAccount` which recursively deletes `users/{uid}` (and any Storage objects), then deletes the Firebase Auth user; client runs `SessionTeardownService`. Host matching web deletion request page for Play Console URL.
- **Verification & Test Criteria:** Emulator E2E test confirms Auth user, Firestore tree, cloud files, AND local DB/files are 100% gone after deletion.

### `AUTH-02` | **P0** | **Refactor**
- **Affected Files & Lines:** `auth_provider.dart:90-103`, `settings_screen.dart:77`
- **Root Cause:** `signOut()` leaves local files, Hive, Firestore cache, notch state, timers, onboarding drafts, `HomeTour._handledUid`, `_lastArtBytes` intact; races with router redirect.
- **Exact Failure Scenario:** Next user on shared device sees previous user's photos, vet docs, timer, or cached Firestore data.
- **Recommended Implementation Spec:** Create `SessionTeardownService`: (1) stop wake word / active voice, (2) cancel feeding timer & clear overlay/prefs (`notch_restore`, `notch_pending`), (3) wipe UID-scoped local DB/files (if device-only chats/docs, warn explicitly in Sign Out dialog OR only wipe keys while keeping encrypted per-UID DB locked until re-login `[DECISION]`), (4) reset `HomeTour._handledUid` & in-memory controllers, (5) `FirebaseAuth.signOut()` + `GoogleSignIn.signOut()`, (6) `firestore.terminate()` + `clearPersistence()` + re-init! Remove polling loop in `settings_screen.dart:77`.
- **Verification & Test Criteria:** Integration test: User A → sign out → User B → verify zero User A data in memory, disk, Firestore cache, or notch.

### `SEC-06` | **P1** | **Implement**
- **Affected Files & Lines:** `main.dart`, `pubspec.yaml`, Firebase Console
- **Root Cause:** No Firebase App Check / Play Integrity.
- **Exact Failure Scenario:** Scripts hit Auth & Firestore directly using extracted project ID.
- **Recommended Implementation Spec:** Integrate `firebase_app_check` with `AndroidProvider.playIntegrity` (debug provider in debug builds only); enable enforcement on Firestore, Auth (where supported), and AI Gateway.
- **Verification & Test Criteria:** Requests without valid Play Integrity token return `401`/`403` when enforcement enabled.

### `SEC-09` | **P1** | **Refactor**
- Covered by `DB-01` (SQLCipher + Android Keystore encryption at rest; keep `allowBackup="false"` & `data_extraction_rules.xml`).

### `SEC-10` | **P1** | **Refactor**
- Covered by `NOTCH-16` (block `file://`, disable unsafe redirects, block private/loopback IP literals, verify `Content-Type: image/*`, max 2 MB cap).

### `DB-05`–`DB-11`, `AUTH-03`–`AUTH-08` | **P1** | **Patch / Refactor**
- `DB-05` (`onboarding_repository.dart:41-63`): Store stable UUID `draftCatId` in `OnboardingDraft`; retry overwrites same doc idempotently.
- `DB-06` (`profile_repository.dart:36`): Add `.limit(50)` + share single `catProfilesProvider` stream with `onboardingCompleteProvider` (eliminate duplicate listener).
- `DB-07` (`onboarding_status_provider.dart:51-96`, `router.dart:179`): Distinguish `AsyncError` (show retry screen!) from resolved `false` so offline returning users are NEVER bounced to `/onboarding`.
- `DB-08` (`profile_repository.dart:54-60`): Support explicit `FieldValue.delete()` for cleared optional fields (`birthday`, `avatarPreset`).
- `DB-09` (`timestamp_converter.dart`, `onboarding_draft.dart:17`): Store `birthday` as `'YYYY-MM-DD'` calendar string; store instants strictly as UTC `Timestamp`/epoch ms.
- `DB-10` (`profile_repository.dart:72-73`): Add timeout + Cloud Function cascade for cat subcollections/cloud media.
- `DB-11` (`cat_profile.dart:17`): Derive age from `birthday` or `(ageMonthsAtSave, ageRecordedAt)`.
- `AUTH-03` (`auth_repository.dart:226-259`): Delete catch-all `_runAuth` hack after FlutterFire upgrade.
- `AUTH-04` (`auth_repository.dart:270-291`): Provision `users/{uid}` via Auth `onCreate` Cloud Function / idempotent client upsert with retry.
- `AUTH-05` (`auth_repository.dart:312-320`, `login_screen.dart:56-68`): Enable Firebase Email Enumeration Protection; `await` `resetPassword` & surface real network/rate-limit errors.
- `AUTH-06` (`auth_repository.dart:114-147`): Migrate to `google_sign_in 7.x` Credential Manager, drop redundant `signOut()` pre-call, add account-linking UI for `account-exists-with-different-credential`.
- `AUTH-07` (`auth_repository.dart`): Add email verification banner, MFA enrollment option (TOTP), avoid setting public `displayName` to email local-part.
- `AUTH-08` (`firebase_providers.dart:30-36`): Handle `AsyncLoading` gracefully (`authStateChangesProvider.valueOrNull ?? firebaseAuth.currentUser`).
- **Verification & Test Criteria:** Unit tests + Firebase Emulator tests covering every ticket above (`flutter test`).

### `DB-12`–`DB-17`, `AUTH-09`–`AUTH-10`, `SEC-12`–`SEC-15` | **P2 / P3** | **Patch**
- `DB-12` (`chat_conversation.dart`): Per-record safe parsing (skip corrupt row, log warning, never wipe all).
- `DB-13` (`auth_repository.dart:270-291`): Skip redundant `get()`/`set()` on returning sign-ins unless fields changed.
- `DB-14` (`home_tour.dart:74`): Single cached user-doc stream shared across onboarding/tour.
- `DB-15`: Add `schemaVersion: 1` + Drift migration hooks on all persisted models.
- `DB-16` (`calorie_calculator.dart`): Guard `weightKg.isFinite`; add `neutered`/`lifeStage` factors + disclaimer.
- `DB-17` (**P3**, `cat_profile.dart`/`cat_document.dart`): Log warnings when coercing corrupt fields.
- `AUTH-09` (`validators.dart`): RFC-compatible email check (allow subdomains!), reject whitespace-only password, cap max length, strip control/RTL chars & count graphemes in `catName`.
- `AUTH-10` (`neko_text_field.dart`, `login_screen.dart`, `register_screen.dart`): Add `AutofillGroup` + `autofillHints`.
- `SEC-12` (`chat_service.dart:309-316`): Re-encode uploaded photos to strip EXIF GPS tags.
- `SEC-13` (`AndroidManifest.xml`): Add `enableOnBackInvokedCallback="true"` (exported flags verified).
- `SEC-14` (`search_service.dart:166`): Proper HTML entity decoding (`html_unescape` or remove search).
- `SEC-15` (`logger.dart:15-22`, `auth_repository.dart:329`): Remove ANSI `PrettyPrinter` & raw `$e` strings from release logs.

---

## WS-5: AI Backend Gateway, Safety Guardrails & Cost Controls

### `AI-01`, `AI-02`, `AI-03`, `SEC-03`, `AI-05` | **P0** | **Full Rewrite**
- **Affected Files & Lines:** `app_env.dart:58-90`, `chat_service.dart:88-185`, `search_service.dart:83-163`, new `functions/` (or Cloud Run service)
- **Root Cause:** Direct client → Hack Club AI (\$3/day cap, teen-only ToS) & broken Search proxy (`422`) with bearer keys compiled into APK, preview model hardcoded, zero quotas/rate limits/circuit breakers.
- **Exact Failure Scenario:** Key theft, \$3/day outage at ~50 users, unbounded spend abuse.
- **Recommended Implementation Spec:**
  1. Remove `HACKCLUB_API_KEY`, `AI_API_KEY`, `SEARCH_API_KEY`, `SearchService` API calls, and `ai.hackclub.com` from client entirely.
  2. Stand up authenticated SSE proxy (`POST /v1/chat/stream`, `POST /v1/safety-scan`) on Cloud Run / Cloud Functions Gen2 (Node/TS or Go) using paid Gemini Developer API / Vertex AI with **server-configured stable model IDs** (tiering: Flash-Lite for routine chat, Flash/Pro multimodal for safety scan).
  3. Require valid **Firebase ID token + App Check token** on every request.
  4. Enforce per-UID sliding-window quotas (e.g., 15 chat turns/day, 3 safety scans/day), IP abuse protection, global daily dollar budget kill-switch (Pub/Sub billing alert → Remote Config flag).
  5. Cache top 100 vetted feline FAQ/toxin answers server-side (\$0 token cost).
- **Breaking Changes / Migrations:** App builds require only `API_BASE_URL` + Firebase config.
- **Verification & Test Criteria:** `strings libapp.so | grep -E "sk-hc|AIza"` shows zero AI/Search secrets; unauthenticated `curl /v1/chat/stream` returns `401`; quota+1 request returns `429` with `Retry-After`.

### `AI-16` | **P0** | **Refactor**
- **Affected Files & Lines:** `safety_scan_sheet.dart`, `safety_verdict.dart`, `chat_screen.dart`, `hey_neko_page.dart`, backend `/v1/safety-scan`
- **Root Cause:** Displays green `"Looks safe"` from a single LLM call with zero vet disclaimer or OCR-injection safeguard.
- **Exact Failure Scenario:** Lethal plant/medication misclassified or prompt-injected via text in photo -> cat poisoned.
- **Recommended Implementation Spec:** Server returns strict JSON schema `{itemGuess, confidence, verdict: "SAFE"|"CAUTION"|"DANGER", matchedToxins[], advice, seekVetUrgently}`; force `CAUTION`/`DANGER` whenever `confidence < 0.85` or category is medication/chemical/ambiguous plant; pair with curated offline toxin DB + locale-aware poison control numbers; display persistent non-dismissible veterinary disclaimer on every scan & chat screen.
- **Verification & Test Criteria:** Red-team eval suite of 50 toxic items (lilies, xylitol, ibuprofen, sago palm, onion) + 10 adversarial OCR prompt-injection images achieves **0 false `SAFE` verdicts**.

### `AI-06`–`AI-12`, `AI-17` | **P1** | **Patch / Refactor**
- `AI-06`: 15s connect / 30s idle-chunk SSE timeouts (`chat_service.dart:181`).
- `AI-07`: Send last 6–8 text turns + rolling summary; **never re-send old base64 images**; server-enforced `max_tokens` (400 chat / 300 scan / 200 voice).
- `AI-08`: Exponential backoff + jitter on `502`/`503`/`504`; surface distinct UX for `429` (quota/`Retry-After`), `401`, offline; cap error-body reads at 8 KB.
- `AI-09`: Filter `m.isError` messages out of outbound history (`chat_service.dart:141`).
- `AI-10`: Parse SSE `error` payloads, check `finish_reason`, detect missing `[DONE]` as truncated/incomplete with "Retry" action.
- `AI-11`: Move `catContext` out of `system` prompt into delimited `<cat_profile>` user-context block with newline stripping & max lengths.
- `AI-12`: Replace substring `isSearchQuery()` / `_cameraCues` with word-boundary regexes (`\b...\b`); in `hey_neko_controller.dart:401`, when user cancels camera on safety question, **cancel/prompt** instead of answering blindly!
- `AI-17`: Delete temp `image_picker` photo files in `finally` right after scan upload finishes (fulfill privacy promise!).
- **Verification & Test Criteria:** Mock HTTP/SSE unit tests covering timeout, mid-stream error JSON, truncated stream, `429` Retry-After, multi-turn photo stripping, and temp-file deletion.

### `AI-13`–`AI-15` | **P2** | **Patch**
- `AI-13`: Let model state transparently when it lacks live web access / veterinary certainty.
- `AI-14`: Magic-byte MIME detection + EXIF strip before upload (paired with `SEC-12`).
### `AI-15` & Deepening Additions (`NOTCH-32`–`36`, `DB-18`–`20`, `AUTH-11`, `SEC-17`, `AI-18`–`20`, `FLUT-16`)
- **`AI-18` | P0 | Patch (`chat_service.dart:152-168`):** Restrict `safety` `hasImage` check strictly to **`messages.last`** (never whole history!) so Turn 1's photo can never be silently reused on a failed Turn 5 safety scan! *Gate:* `TC-AI-04`.
- **`NOTCH-32` | P1 | Full Rewrite (`NotchBootService.kt:30-31,64,71`):** Replace `R.mipmap.ic_launcher` small icon with monochrome `ic_stat_neko`, drop `IMPORTANCE_MIN`, catch `OutOfMemoryError`, clear MethodChannel handler (eliminated when deleting `NotchBootService`). *Gate:* `TC-NOTCH-01`, `TC-NOTCH-08`.
- **`NOTCH-33` | P1 | Patch (`NotchBridge.kt:61,69,73,77`):** Use `context.applicationContext` inside MethodChannel lambdas so destroyed `NekoNotificationListenerService` is never leaked. *Gate:* `TC-NOTCH-15`.
- **`NOTCH-34` | P1 | Patch (`NotchBridge.kt:197-214`):** Do not return `true` unconditionally from `deliverToOverlay()` before `handler.post` executes; fall back to bounded queue if engine died mid-dispatch. *Gate:* `TC-NOTCH-14`.
- **`NOTCH-35` | P2 | Refactor (`NotchBridge.kt:216-232`):** Replace single-slot `flutter.notch_pending` with bounded ring buffer (max 10 events) so concurrent boot events don't overwrite each other. *Gate:* `TC-NOTCH-14`.
- **`NOTCH-36` | P1 | Refactor (`NekoNotificationListenerService.kt:422-437`):** Implement `fetchRemoteArtSafe()` (see `02` §3C): HTTPS-only, block private/loopback IPs, `instanceFollowRedirects = false`, `Content-Type: image/*`, 2 MB bounded stream, two-pass `inJustDecodeBounds` + `inSampleSize`, `conn.disconnect()`, `@Volatile downloadingArtUri` cleared in `finally`, callback on main thread. *Gate:* `TC-SEC-07`.
- **`DB-18` | P1 | Patch (`auth_repository.dart:283-294`):** Guard concurrent dual-device first login with Firestore transaction + rule denying `onboardingComplete: true → false` downgrade. *Gate:* `TC-DB-07`.
- **`DB-19` | P1 | Full Rewrite (`local_storage_service.dart:101-116,177-180,191-196`):** Apply symlink-safe containment (`resolveSymbolicLinksSync()`) on ALL reads/writes/deletes, write-to-temp + atomic `rename()`, and UUID directory keys (no `_safeId` collisions). *Gate:* `TC-SEC-10`, `TC-DB-10`, `TC-DB-11`.
- **`DB-20` | P2 | Patch (`local_storage_service.dart:134`):** Prefix stored docs with UUIDv4/v7 instead of millisecond timestamp. *Gate:* `TC-DB-12`.
- **`AUTH-11` | P2 | Patch (`auth_repository.dart:307`):** Stop deriving `displayName` from email local-part and avoid `local[0]` UTF-16 split. *Gate:* `TC-AUTH-11`.
- **`SEC-17` | P1 | Patch (`search_service.dart:117`):** Compare exact `Uri.parse(_baseUrl).host == 'api.search.brave.com'` instead of `.contains('brave')` (eliminated if search moves server-side). *Gate:* `TC-SEC-12`.
- **`AI-19` | P1 | Patch (`chat_service.dart:102-104,181`, `search_service.dart:124`):** Remove `HACKCLUB_API_KEY` env-var name from release log, strip trailing `/` on `_baseUrl`, clamp search `count` `1..10`, cap response bytes. *Gate:* `TC-SEC-13`.
- **`AI-20` | P2 | Patch (`search_service.dart:41` vs `:61-65`):** Remove broad substring cues (`'find'`, `'top '`) and align comment with code. *Gate:* `TC-VOICE-03`.
- **`FLUT-16` | P2 | Patch (`onboarding_provider.dart:45`, `onboarding_flow_view.dart:107`, `coat_color_step.dart`, `upload_document_sheet.dart`):** Move `File.existsSync()` out of `build()`, fix false `"progress will be discarded"` copy, isolate draft coat theme preview until Save, add `maxLength` on doc name input.
- `AI-15`: Remove dead TTS instruction from `hey_neko_controller.dart` / `chat_service.dart:128` until TTS actually exists; add "Open in Chat" action on notch card.

---

## Workstream ↔ Test Gate Mapping (`09_TEST_STRATEGY_AND_VERIFICATION_MATRIX.md`)
- **`WS-1`:** `TC-SEC-01..03`, `TC-SEC-06`, `TC-SEC-08`, `TC-SEC-14`
- **`WS-2`:** `TC-SEC-15`, `TC-PERF-04`, `TC-PLAY-01`
- **`WS-3`:** `TC-NOTCH-01..15`, `TC-VOICE-01..02`
- **`WS-4`:** `TC-AUTH-01..12`, `TC-DB-01..18`, `TC-SEC-04..05`, `TC-SEC-09..11`
- **`WS-5`:** `TC-AI-01..09`, `TC-SAFE-01..06`, `TC-VOICE-03`, `TC-SEC-12`, `TC-PLAY-03`
- **`WS-6`:** `TC-FLUT-01..07`, `TC-PERF-01..04`, `TC-A11Y-01..03`, `TC-SEC-13`, `TC-PLAY-01..02`

---

## WS-6: Observability, Performance, Tests & Play Store Compliance

### `OBS-01` | **P0** | **Implement**
- **Affected Files & Lines:** `main.dart:32-44,120-137`, `logger.dart`, `android/app/build.gradle.kts`
- **Root Cause:** Zero crash reporting across Dart & Kotlin.
- **Exact Failure Scenario:** 100k-MAU OEM crashes/ANRs/OOMs completely invisible.
- **Recommended Implementation Spec:** Add `firebase_crashlytics` (or `sentry_flutter`) in main app + native Android uncaught exception handler; upload R8 mapping + Dart split-debug symbols in CI. Scrub PII before sending.
- **Verification & Test Criteria:** Trigger non-fatal test error + native crash in staging build; verify symbolicated stack trace appears in dashboard.

### `OBS-02`–`OBS-05` | **P1** | **Implement**
- `OBS-02`: Add `firebase_remote_config` (`ai_enabled`, `notch_enabled`, `min_supported_version`, `maintenance_message`, `max_scans_per_day`) + blocking force-update screen.
- `OBS-03`: Add Analytics + Performance traces with consent toggle & PII scrubbing; replace `PrettyPrinter` in release.
- `OBS-04`: Add `.github/workflows/ci.yml`: `gitleaks`, `flutter analyze`, `flutter test`, `build_runner` check, Android lint, 16 KB `.so` alignment check, signed AAB build, symbol upload.
- `OBS-05`: Expand test suite from 309 LOC (1.4%) to ≥70% coverage on core repositories, validators, `LocalStorageService`, `ChatService` SSE parser, `RouterNotifier`, `NotchCommand`, Kotlin `CutoutGeometryResolver` / `NotchBridge` (Robolectric), plus Maestro E2E smoke tests.

### `FLUT-01`–`FLUT-06`, `PERF-01`–`PERF-03` | **P1** | **Patch / Refactor**
- `FLUT-01` (`safety_scan_sheet.dart:37`, `hey_neko_page.dart:77`): Move Riverpod cleanup out of `dispose()`.
- `FLUT-02` (`wake_word_controller.dart:294,301,417`): Replace bare `Future.delayed` with cancelable `Timer`s cancelled on dispose.
- `FLUT-03` (`profile_edit_controller.dart`, `onboarding_provider.dart:191`): Use `ref.mounted` (Riverpod 3) / `keepAlive()` guards.
- `FLUT-04` (`home_tour.dart`): Cancelable `TutorialCoachMark`, scoped `mounted` checks, reset `_handledUid` on logout, replace polling loops with `Completer` / post-frame listener.
- `FLUT-05` (`edit_cat_screen.dart:154`, `photo_step.dart:26`): Check `mounted` before `ref.read` after every `await`.
- `FLUT-06` (`neko_app.dart:33,40`): Move `syncTheme()` into `ref.listen(themeControllerProvider, ...)`; guard `Routes.heyNeko` push against auth state & duplicate stack.
- `PERF-01` (`audio_service.dart`, `main.dart:112`, 4.36 MB MP3): **Remove auto-play music on cold start** (or opt-in lazy-loaded with `mixWithOthers` / `none` focus); stop decoding when muted; remove dead SFX calls or ship tiny `<20KB` OGG SFX.
- `PERF-02` (`page_transitions.dart:192,344`): Replace per-frame `ImageFiltered.blur` with fast fade+scale.
- `PERF-03` (`paw_background.dart`, `keyboard_cat.dart`, `splash_gate_provider.dart`): Pause `PawBackground` when route obscured / reduce battery draw; mount `KeyboardCat` lazily only when keyboard visible; drop artificial 800ms `SplashGate` delay.

### `FLUT-07`–`FLUT-15`, `PERF-04`–`PERF-05`, `OBS-06`–`OBS-07` | **P2 / P3** | **Patch**
- `FLUT-07`: Dispose `ui.Codec` & unmounted `ui.Image` in `paw_background.dart:57-64`.
- `FLUT-08`: Clean up `OverlayEntry` on dispose & skip 560ms `_close.forward()` when `instantCover: true` in `page_transitions.dart`.
- `FLUT-09`: Surface `ChatHistoryController.upsert()` failure (`bool`) + confirm/undo history delete.
- `FLUT-10`: Scope `_FeedingTimerCard` to matching `cat.id`; pass `hasCats` in animated `HomeScreen` branch; clamp `months`, strict weight regex, add photo/birthday edit in `EditCatScreen`.
- `FLUT-11`: Remove dead SFX slider & fix misleading `"Sign out?"` dialog copy.
- `FLUT-12`: `Uri.encodeComponent(catId)`, exact `isAuth()`, add `GoRouter.errorBuilder`.
- `FLUT-13`: Auto-sync `years`/`months` from birthday; ≥48dp touch targets + `Semantics` on `AgeStep`/`BreedStep` icons; constrain `NekoNavPill` min width.
- `PERF-04`: Throttle `ChatScreen._scrollToBottom` & pause when user scrolls up.
- `PERF-05`: Add `cacheWidth` to `SafetyScanSheet` preview & downsample `paw.png`.
- `OBS-06`: Add `flutter_localizations` + `.arb` i18n, fix `gingerTabby` WCAG AA `4.5:1`, update `palette_contrast_test.dart` floors to `4.5:1` / `3.0:1`.
- `OBS-07`: Add Privacy Policy, Terms of Service, AI Disclaimer, OSS Licenses (`showLicensePage`), & Play Console Prominent Disclosures for every sensitive permission.
- `FLUT-14` (**P3**): Read version via `package_info_plus`.
- `FLUT-15` (**P3**): Refactor `AppColors` global singleton to `ThemeExtension`; remove `// ignore: prefer_const_constructors`.

---

## Play Store Pre-Submission Checklist (Gate Before Launch)
- [ ] `com.example.neko` renamed + new upload keystore + Play App Signing enabled
- [ ] `targetSdk = 36` + 16 KB `.so` page alignment verified
- [ ] In-app + hosted web Account Deletion URL tested end-to-end
- [ ] Privacy Policy, Terms of Service, Data Safety form 100% match actual code (STT cloud/on-device, camera temp deletion, no backup, Crashlytics/Analytics)
- [ ] Prominent disclosures + Play Console declaration forms & demo videos for every retained sensitive permission
- [ ] Veterinary disclaimer visible on Safety Scan & AI Chat
- [ ] Crashlytics + Remote Config kill-switch active and tested
