# 06 — Flutter App Quality, Performance, Accessibility, CI/CD & Observability

**Verdict:** **REFACTOR & ADD PRODUCTION INFRASTRUCTURE** — Fix all dispose/lifecycle/context bugs, remove per-frame blurs and the 4.36 MB startup MP3, upgrade to Flutter 3.50+ / Riverpod 3 / API 36, enforce WCAG 2.2 AA + `l10n`, and stand up Crashlytics/Sentry, Remote Config kill-switches, GitHub Actions CI/CD, and ≥70% core automated tests.  
**Primary Files:** `main.dart`, `neko_app.dart`, `router.dart`, `routes.dart`, `splash_gate_provider.dart`, `audio_service.dart`, `logger.dart`, `keyboard_cat.dart`, `paw_background.dart`, `page_transitions.dart`, `home_screen.dart`, `profile_detail_screen.dart`, `edit_cat_screen.dart`, `chat_screen.dart`, `safety_scan_sheet.dart`, `hey_neko_page.dart`, `home_tour.dart`, `settings_screen.dart`, `neko_palette.dart`, `pubspec.yaml`, `test/*`.

---

## 1. Complete Findings Table (`FLUT-01`..`FLUT-16`, `PERF-01`..`PERF-08`, `OBS-01`..`OBS-08`)

### A. Lifecycle, Leaks, Async-Context & UX Bugs

| ID | Sev | Location | Finding & Failure Mode | Verdict |
|---|---|---|---|---|
| FLUT-01 | **P1** | `safety_scan_sheet.dart:37`, `hey_neko_page.dart:77` | **Riverpod provider mutation inside `dispose()`.** Calls `_controller.reset()` / `_voice.cancel(); _wake.resume();` synchronously during widget unmount — throws `"Tried to modify a provider while the widget tree was building/unmounting"`. Defer via route pop / provider lifecycle (`ref.onDispose`) or `Future.microtask`. `[VERIFIED]` | **Patch** |
| FLUT-02 | **P1** | `wake_word_controller.dart:301, 309, 418` | **Uncancelable `Future<void>.delayed` timers + watchdog generation bug.** Fires post-dispose; stale 10s watchdog #1 can steal mic from session #2! Track cancelable `Timer`s + monotonic epoch int. `[VERIFIED]` | **Patch** |
| FLUT-03 | **P1** | `profile_edit_controller.dart:18-35`, `onboarding_provider.dart:191` | **Missing disposal guards on `AutoDisposeAsyncNotifier`.** Navigating away mid-save/delete mutates disposed notifier state (fix via Riverpod 3 `ref.mounted`!). `[VERIFIED]` | **Patch** |
| FLUT-04 | **P1** | `home_tour.dart:58-248, 348, 365, 388, 405` | **Stale `BuildContext`/`WidgetRef` across multi-screen async tour + 8 polling loops.** Uncancelable `TutorialCoachMark` stays stuck over `/welcome` on logout/back! `[VERIFIED]` | **Refactor** |
| FLUT-05 | **P1** | `edit_cat_screen.dart:154`, `photo_step.dart:26` | **Unchecked `ref.read` after `await` in UI widgets.** Guard with `if (!mounted) return;`. `[VERIFIED]` | **Patch** |
| FLUT-06 | **P1** | `neko_app.dart:33, 40` | **IPC `syncTheme()` inside `build()` + unguarded wake-word route push.** Move `syncTheme()` to `ref.listen`; dedup `Routes.heyNeko` push & gate on signed-in state. `[VERIFIED]` | **Patch** |
| FLUT-07 | **P2** | `paw_background.dart:57-64` | **`ui.Codec` not disposed & `frame.image` leaked if `!mounted`.** `[VERIFIED]` | **Patch** |
| FLUT-08 | **P2** | `page_transitions.dart:738-785` | **`playPawCurtain` `OverlayEntry` leak + wasted 560ms `_close.forward()` on `instantCover: true`.** `[VERIFIED]` | **Patch** |
| FLUT-09 | **P2** | `chat_provider.dart:299`, `chat_screen.dart:495-503`, `chat_input.dart` | **Discards `upsert()` `Future<bool>`, single-tap irreversible chat delete, no `maxLength` on composer** (allows 100k+ char paste!). `[VERIFIED]` | **Patch** |
| FLUT-10 | **P2** | `profile_detail_screen.dart:335-380`, `home_screen.dart:72-78`, `edit_cat_screen.dart:113, 187, 290` | **UI state bugs:** global `activeTimer` renders on *every* cat's page; `HomeScreen` omits `hasCats` when animations enabled; `EditCatScreen` calls `_initFrom` inside `build()`, doesn't clamp `months` `0..11`, allows weight `4..5.6`, can't edit photo/avatar/birthday. `[VERIFIED]` | **Patch** |
| FLUT-11 | **P2** | `settings_screen.dart:38, 78, 82, 695-702` | **Dead SFX slider (26/27 clips deleted), busy-wait `16ms`/`90ms` polling loop on sign-out, misleading `"Sign out?"` copy** (hides chat wipe!). `[VERIFIED]` | **Patch** |
| FLUT-12 | **P2** | `routes.dart:21, 24, 27`, `router.dart:33` | **Missing `Uri.encodeComponent(catId)`, overly broad `startsWith('/auth')`, missing `GoRouter.errorBuilder`.** `[VERIFIED]` | **Patch** |
| FLUT-13 | **P2** | `age_step.dart:51-62, 205`, `breed_step.dart:184`, `neko_nav_pill.dart:39` | **Birthday doesn't sync `years`/`months`; 18–20px clear icons (`<48dp` target, missing `Semantics`); `NekoNavPill` overflows `<200dp` split-screen.** `[VERIFIED]` | **Patch** |
| FLUT-14 | **P3** | `app_info.dart:8` | **Hardcoded `'1.0.0'`** instead of `package_info_plus`. `[VERIFIED]` | **Patch** |
| FLUT-15 | **P3** | `onboarding_screen.dart:25`, `choice_card.dart`, `neko_mascot.dart`, `onboarding_options.dart:10-25` | **Dead code & mutable `AppColors` workaround.** Delete `choice_card.dart`, `neko_mascot.dart`, `OnboardingOptions.breeds`. `[VERIFIED]` | **Patch** |
| **FLUT-16** | **P2** | `onboarding_provider.dart:45`, `onboarding_flow_view.dart:107`, `coat_color_step.dart`, `upload_document_sheet.dart` | **NEW: Sync `File.existsSync()` inside provider `build()` + form polish gaps.** `onboarding_flow_view.dart:107` claims progress is discarded (false — draft persists!); `coat_color_step` mutates global theme when canceling 2nd cat; `upload_document_sheet` lacks `maxLength` (hits ext4 255B limit). `[VERIFIED]` | **Patch** |

### B. Performance, APK Size & Jank

| ID | Sev | Location | Finding & Impact | Verdict |
|---|---|---|---|---|
| PERF-01 | **P1** | `assets/sounds/freesound_community-cottagecore-17463.mp3` (4.36 MB), `audio_service.dart:114-125, 224-256`, `main.dart:96, 112` | **4.36 MB MP3 decoded before `runApp()`, steals `AUDIOFOCUS_GAIN` killing user's Spotify/podcast, keeps decoding while muted!** Remove or make opt-in stream w/ `AndroidAudioFocus.none` & verify Freesound CC0/CC-BY license. `[VERIFIED]` | **Refactor / Remove** |
| PERF-02 | **P1** | `page_transitions.dart:194-195, 333-334` | **Full-screen `ImageFiltered(ImageFilter.blur)` every frame** → GPU jank on Snapdragon 4/6 & MediaTek chips. Replace w/ fade + subtle scale. `[VERIFIED]` | **Refactor** |
| PERF-03 | **P1** | `paw_background.dart`, `keyboard_cat.dart:52`, `splash_gate_provider.dart:10` | **Infinite 40s root `PawBackground` redrawing 30–60 500×500 bitmaps behind opaque screens + always-mounted `KeyboardCat` Lottie at `opacity: 0` + artificial 800ms cold-start delay.** `[VERIFIED]` | **Refactor** |
| PERF-04 | **P2** | `chat_screen.dart:58-67` | **`_scrollToBottom()` animates on every streamed token (20–50×/s)** and fights users scrolling up! Throttle to frame + check `extentAfter < 80`. `[VERIFIED]` | **Patch** |
| PERF-05 | **P2** | `safety_scan_sheet.dart:129`, `paw_background.dart:57`, `notch_pill.dart:121` | **Full-res bitmap decode.** `SafetyScanSheet` lacks `cacheWidth` on 4K camera photos; `paw.png` (500×500, 122 KB) decoded full-res twice despite painting at 22–46dp (`cacheWidth: 138`). `[VERIFIED]` | **Patch** |
| PERF-06 | **P2** | `pubspec.yaml`, `assets/`, `Documentation/readmeAssets/` | **Bloat:** unused deps (`cached_network_image`, `animated_text_kit`, `cupertino_icons`, `google_fonts`), unused assets (`Le Petit Chat _Cat_ Noir.json`, `loader_cat.json`, 1×1 `neko_logo.png` & `sleeping_cat.png`), 78.82 MiB README GIFs in git, non-square low-res `avatar_3/6/8.jpg`. `[VERIFIED]` | **Patch** |
| PERF-07 | **P2** | `android/app/src/main/res/mipmap-*` | **No adaptive icon (`mipmap-anydpi-v26/ic_launcher.xml` + Android 13–16 monochrome themed layer).** `[VERIFIED]` | **Patch** |
| PERF-08 | **P2** | `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties` | **Floating SDKs + dead `rive.ndk.version` / `suppressMinSdkVersionError` + stale `firebase-messaging:23.4.1` & `kotlinx-coroutines-play-services:1.7.3` + missing `enableOnBackInvokedCallback="true"`.** `[VERIFIED]` | **Refactor** |

### C. Observability, Kill Switches, CI/CD, Testing & Legal

| ID | Sev | Area | Gap & 100k MAU Impact `[VERIFIED]` | Verdict |
|---|---|---|---|---|
| OBS-01 | **P0** | Crash Reporting | **ZERO Crashlytics/Sentry.** `FlutterError.onError`, `PlatformDispatcher.onError`, `runZonedGuarded`, Kotlin crashes only hit local `logcat`. Flying blind at 100k MAU! | **Implement** |
| OBS-02 | **P1** | Remote Config / Kill Switch / Force Update | **ZERO feature flags, kill switches, or minimum-version check.** Cannot disable broken AI/overlay or force critical security upgrade remotely! | **Implement** |
| OBS-03 | **P1** | Structured Logging & Analytics | **No analytics/perf/funnels; `PrettyPrinter` ANSI logs in release.** | **Implement** |
| OBS-04 | **P1** | CI/CD | **ZERO `.github/workflows/`, Fastlane, or Codemagic.** | **Implement** |
| OBS-05 | **P1** | Testing | **4 test files / 309 LOC (1.4% ratio); 0% Kotlin/Rules/Auth/DB/AI tests.** | **Implement** |
| OBS-06 | **P2** | Accessibility & i18n | **100% hardcoded English (no ARB/`l10n`), 0 `autofillHints`, 3 `textScaler` refs, WCAG AA failures (`gingerTabby` `3.48:1`!).** | **Refactor** |
| OBS-07 | **P2** | Legal & Trust | **Missing Privacy Policy, Terms of Service, AI Veterinary Disclaimer, and OSS License screen (`showLicensePage`).** | **Implement** |
| OBS-08 | **P3** | Repo Hygiene | **78.82 MiB GIFs, `.vscode/*`, stale `.kiro/specs/`, stale pre-leak `Security Scan/*.png`, false README/ProjectReport claims.** | **Patch** |

---

## 2. Complete Resource Allocation vs. Disposal Audit (`deep_scan.py` `[VERIFIED]`)

| File | Anim | Text | Scroll | Focus | Timer | `dispose`/`cancel` | Verified Status |
|---|---:|---:|---:|---:|---:|---:|---|
| `lib/app/splash_gate_provider.dart` | 0 | 0 | 0 | 0 | 1 | `onDispose(timer.cancel)` | **Clean** |
| `lib/core/notch/controller/notch_controller.dart` | 0 | 0 | 0 | 0 | 3 | 5 | Check teardown on sign-out |
| `lib/core/notch/overlay/widgets/notch_pill.dart` | **7** | 0 | 0 | 0 | **10** | 42 | **Leaks `_timerEnders`, `Codec`/`Image`, 2 timers run past 0!** |
| `lib/core/services/audio_service.dart` | 0 | 0 | 0 | 0 | 2 | 9 (`hasDispose=False`) | **Static singleton — never disposed** |
| `lib/core/widgets/keyboard_cat.dart` | 1 | 0 | 0 | 0 | 0 | 2 | Always mounted behind screens |
| `lib/features/auth/ui/login_screen.dart` | 0 | 2 | 0 | 0 | 0 | 3 | Clean |
| `lib/features/auth/ui/register_screen.dart` | 0 | 3 | 0 | 0 | 0 | 4 | Clean |
| `lib/features/chat/ui/chat_screen.dart` | 0 | 1 | 1 | 1 | 0 | 4 | Clean |
| `lib/features/chat/ui/widgets/chat_message_bubble.dart` | 1 | 0 | 0 | 0 | 0 | 2 | Clean |
| `lib/features/documents/ui/widgets/upload_document_sheet.dart` | 0 | 1 | 0 | 0 | 0 | 3 | Clean |
| `lib/features/onboarding/ui/steps/age_step.dart` | 0 | 2 | 0 | 0 | 0 | 3 | Clean |
| `lib/features/onboarding/ui/steps/breed_step.dart` | 0 | 1 | 0 | 1 | 1 | 5 | Clean |
| `lib/features/onboarding/ui/steps/name_step.dart` | 0 | 1 | 0 | 0 | 0 | 2 | Clean |
| `lib/features/onboarding/ui/steps/weight_step.dart` | 0 | 1 | 0 | 0 | 0 | 2 | Clean |
| `lib/features/profiles/ui/edit_cat_screen.dart` | 0 | 4 | 0 | 0 | 0 | 5 | `_initFrom` inside `build()` (`FLUT-10`) |
| `lib/features/profiles/ui/profile_detail_screen.dart` | 0 | 0 | 0 | 0 | 3 | 3 | `addPostFrameCallback` on every 1s tick |
| `lib/features/tour/providers/tour_keys.dart` | 0 | 0 | 2 | 0 | 0 | `onDispose(dispose)` | **Clean** |
| `lib/shared/motion/page_transitions.dart` | 3 | 0 | 0 | 0 | 0 | 7 | `playPawCurtain` leaks `OverlayEntry` (`FLUT-08`) |
| `lib/shared/widgets/neko_text_field.dart` | 0 | 0 | 0 | 1 | 0 | 3 | Clean |
| `lib/shared/widgets/paw_background.dart` | 1 | 0 | 0 | 0 | 0 | 3 | Leaks `ui.Codec` & `ui.Image` (`FLUT-07`) |

*(Also check: `speech_service.dart` has no `dispose()`; `wake_word_controller.dart` uses uncancelable `Future<void>.delayed` instead of `Timer`; `safety_scan_sheet.dart` & `hey_neko_page.dart` mutate providers in `dispose()`!)*

---

## 3. Target Remote Config Kill-Switch & Force-Update Schema (`OBS-02`)

```json
{
  "min_supported_build": 100,
  "recommended_build": 105,
  "force_update_url": "https://play.google.com/store/apps/details?id=app.neko.companion",
  "ai_enabled": true,
  "ai_safety_scan_enabled": true,
  "ai_model_chat": "gemini-flash-lite-latest-stable",
  "ai_model_safety": "gemini-flash-latest-stable",
  "ai_daily_quota_free_chat": 15,
  "ai_daily_quota_free_scans": 3,
  "overlay_enabled_global": true,
  "overlay_disabled_oem_list": [],
  "voice_tap_to_talk_enabled": true,
  "maintenance_banner_text": ""
}
```
- **Force-update check** runs non-blocking on cold start (`PackageInfo.fromPlatform().buildNumber < min_supported_build` → non-dismissible Update screen; `< recommended_build` → dismissible snackbar/banner).

---

## 4. Target GitHub Actions CI/CD Workflow (`.github/workflows/ci.yml` — `OBS-04`)

```yaml
name: Neko CI
on:
  pull_request:
  push:
    branches: [main]

jobs:
  secret-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: gitleaks/gitleaks-action@v2

  flutter-checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with: { flutter-version: '3.50.x', channel: 'stable', cache: true }
      - run: flutter pub get --enforce-lockfile
      - run: dart format --output=none --set-exit-if-changed lib test
      - run: flutter analyze --fatal-infos
      - run: flutter test --coverage
      - name: Check build_runner drift
        run: dart run build_runner build --delete-conflicting-outputs && git diff --exit-code

  android-build-and-16kb-check:
    runs-on: ubuntu-latest
    needs: [secret-scan, flutter-checks]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: 'temurin', java-version: '17' }
      - uses: subosito/flutter-action@v2
        with: { flutter-version: '3.50.x', channel: 'stable', cache: true }
      - name: Android unit tests & lint
        working-directory: android
        run: ./gradlew testDebugUnitTest lintRelease
      - name: Build obfuscated AAB
        run: |
          flutter build appbundle --release \
            --obfuscate --split-debug-info=build/symbols \
            --dart-define=API_BASE_URL=${{ vars.PROD_API_URL }}
      - name: Verify 16 KB ELF alignment on all .so files
        run: bash tool/check_16kb_alignment.sh build/app/outputs/bundle/release/app-release.aab
      - name: Verify zero leaked bearer keys inside APK/AAB
        run: |
          unzip -p build/app/outputs/bundle/release/app-release.aab "base/lib/*/libapp.so" \
            | strings | grep -E "sk-hc-|sk-hcs-" && exit 1 || echo "OK: no bearer keys found"
```
*(Plus tag-triggered `release.yml` uploading `build/symbols` to Crashlytics/Sentry and publishing to Play **Internal Testing** via Fastlane Supply!)*

---

## 5. Accessibility (WCAG 2.2 AA), l10n & Target APK Size Budget

- **Color Contrast Fix:** `neko_palette.dart` `gingerTabby` white-on-primary (`3.48:1`) fails WCAG AA `4.5:1` for normal text (darken `primary` or switch `textOnPrimary` to dark `#2A1205`). Raise `test/palette_contrast_test.dart` floors from `3.0:1` → **`4.5:1`** (normal text) and **`3.0:1`** (large text/icons/UI borders only).
- **Dynamic Font Scaling:** Test every screen at `1.0×`, `1.3×`, `1.5×`, and `2.0×` system font scale — zero `RenderFlex overflowed` yellow/black stripes!
- **Touch Targets:** Fix `AgeStep._BirthdayChip` (18px), `BreedStep._SearchBar` (20px), and `TourCard._BackButton` (44dp) → minimum **48×48dp** (`SizedBox(width: 48, height: 48)` or `IconButton`).
- **i18n / RTL:** Extract all English literals into `lib/l10n/app_en.arb`; configure `Directionality`-safe `EdgeInsetsDirectional` & `AlignmentDirectional`; verify Arabic/Hebrew (`ar`, `he`) mirroring.
- **APK/AAB Target Size Budget (arm64-v8a split):**

| Component | Current Est. | Target v2.0 | Savings |
|---|---:|---:|---|
| 4.36 MB MP3 | 4.16 MiB | **0 MiB** (removed/streamed) | **-4.16 MiB** |
| Dead Lottie + 1×1 PNGs + unused deps | ~1–2 MiB | **0 MiB** | **-1–2 MiB** |
| `google_fonts` runtime | 0 (runtime fetch!) | **0** (removed) | Removes CDN stall |
| Total arm64 release APK (target) | ~24–28 MiB | **≤ 18–20 MiB** | **~25–30% smaller** |
| Cold start time (TTID, mid-range) | ~2.5–3.5s (800ms stall + MP3 + Hive) | **< 1.2s** | **> 2× faster** |
