# 01 — Architecture, Dataflow, Coupling & Dependency Audit

**Repository:** `https://github.com/dhruvin-sarkar/Neko` (HEAD `89928f86`, 2026-07-27)  
**Scope:** End-to-end system architecture (Current vs. Target v2.0), complete dependency & migration audit, full **68-import coupling matrix**, resource-lifecycle table, global state inventory, and dead-code map.

---

## 1. Current Architecture Diagram (v1.0 Hackathon — Triple-Engine, Zero Backend)

```mermaid
flowchart TB
    subgraph Device["Android Device (com.example.neko — debug-signed Release!)"]
        subgraph Engine1["Flutter Engine #1 — Main App (MainActivity, ~60-90 MB RSS)"]
            UI["Screens: Splash/Welcome/Auth<br/>Onboarding, Home, Profile, Edit,<br/>Chat, SafetyScan, Settings, HeyNeko"]
            Riverpod["Riverpod 2.6 Providers<br/>(68 cross-layer/feature imports!)"]
            LocalMedia["LocalStorageService<br/>(Abandoned Hive 2.2.3 + unencrypted /appDocs/neko)"]
            Prefs["SharedPreferences XML<br/>(ALL chat JSON, onboarding, tour,<br/>notch_enabled/restore/pending, base64 art, flutter.flutter.*)"]
            Audio["AudioService<br/>(4.36 MB MP3 loop auto-play, steals audio focus)"]
            STT["SpeechService<br/>(speech_to_text 7.4.0 — streams to cloud STT!)"]
        end

        subgraph Native["Native Android Layer (Kotlin — 1,232 LOC, 0% tests)"]
            MainAct["MainActivity<br/>MethodChannel: neko/notch<br/>EventChannel: neko/notch_events"]
            NLS["NekoNotificationListenerService (511L)<br/>(No onDestroy, raw Thread{}, SSRF/OOM bitmap decode,<br/>ignores VISIBILITY_PRIVATE/SECRET & work profile)"]
            Bridge["NotchBridge (singleton, 315L)<br/>Static EventSink, leaks Service ctx & FlutterEngine,<br/>open-scheme launchUrl, single-slot notch_pending"]
            HeyFGS["HeyNekoListenerService (104L)<br/>(FGS: microphone, uncaught API 34+ crashes)"]
            BootRx["BootReceiver (46L, non-exported)<br/>LOCKED_BOOT_COMPLETED w/o directBootAware!<br/>Uncaught API 35/36 FGS crash!"]
            BootSvc["NotchBootService (102L)<br/>(FGS: specialUse, IMPORTANCE_MIN, mipmap icon)"]
            PrefsCompat["NotchPreferencesCompat (48L)<br/>(sync .commit() ANR, double flutter. prefix)"]
        end

        subgraph Engine2["Flutter Engine #2 — Overlay (myCachedEngine, ~40-70 MB RSS)"]
            OverlaySvc["flutter_overlay_window OverlayService<br/>(FGS: specialUse, stopWithTask=false)"]
            NotchPill["NotchPill (2,468 LOC god widget!)<br/>Hardcoded topInset=28, dp/px mismatch,<br/>13 timers/anim ctls, 0 Semantics, fake minimap"]
        end

        subgraph Engine3["Flutter Engine #3 — Boot Host (ephemeral, ~40-70 MB RSS)"]
            BootMain["notchBootMain()<br/>GeneratedPluginRegistrant registers ALL plugins!"]
        end
    end

    subgraph External["External Services (NO Custom Backend!)"]
        FBAuth["Firebase Auth (4.16.0)<br/>Email/Password + Google Sign-In 6.3.0"]
        Firestore["Cloud Firestore (4.17.5)<br/>(users/{uid} + cats/{catId}; NO schema rules!)"]
        HackAI["Hack Club AI Proxy<br/>$3/day cap, teen-only ToS, preview model"]
        HackSearch["Hack Club Search Proxy<br/>Returns 422 SUBSCRIPTION_TOKEN_INVALID"]
    end

    UI --> Riverpod
    Riverpod --> LocalMedia
    Riverpod --> Prefs
    Riverpod --> Audio
    Riverpod --> STT
    Riverpod <-->|"neko/notch, neko/notch_events"| MainAct
    MainAct --> Bridge
    MainAct --> HeyFGS
    NLS --> Bridge
    Bridge -->|"BasicMessageChannel JSON (private plugin tags)"| NotchPill
    NotchPill -->|"neko/notch_media (control/haptic/launchApp/launchUrl)"| Bridge
    Bridge -.->|"if overlay down: overwrite notch_pending + startFGS"| BootSvc
    BootRx -->|"unconditional startFGS on boot"| BootSvc
    BootSvc --> BootMain
    BootMain -->|"showOverlay(px!) + 700ms sleep + shareData"| OverlaySvc
    BootSvc --> PrefsCompat
    Riverpod -->|"Direct SDK, no App Check"| FBAuth
    Riverpod -->|"Direct SDK, no schema/quota rules"| Firestore
    Riverpod -->|"Bearer key compiled in APK!"| HackAI
    Riverpod -->|"Bearer key compiled in APK!"| HackSearch
```

---

## 2. Target Production Architecture (v2.0 — 100k+ MAU Ready)

```mermaid
flowchart TB
    subgraph Client["Android App (app.neko.companion — API 36, 16 KB aligned, Play App Signing)"]
        subgraph FlutterUI["Single Flutter Engine (Flutter 3.50+ / Riverpod 3 / GoRouter 17)"]
            Screens["Presentation Layer (ThemeExtension + l10n ARB + TalkBack)"]
            Domain["Domain Layer (Pure Dart models, safety toxin DB, calorie math)"]
            Repos["Data Layer (Repositories + Pigeon IPC + Remote Config)"]
            DriftDB["Drift SQLite + sqlite3mc (per-UID encrypted DB)<br/>cats, documents, conversations, messages, FTS5"]
            DataStore["Tiny prefs only (<1 KB flags)"]
            Teardown["SessionTeardownService (atomic logout/delete wipe)"]
            Obs["Crashlytics + Analytics (PII-scrubbed) + Perf"]
        end

        subgraph NativeV2["Lightweight Native Kotlin Layer (~2-6 MB RSS, NO extra FlutterEngine!)"]
            LiveNotif["Android 16 ProgressStyle Live Updates<br/>(Default feeding timers — zero overlay perm!)"]
            NativeOverlay["Opt-in NekoOverlayService (Kotlin + Compose/Views)<br/>DisplayCutout + dynamic touchable Insets"]
            WorkMgr["WorkManager / AlarmManager (replaces BootReceiver FGS!)"]
            NLSv2["Hardened NotificationListener (opt-in)<br/>Coroutine pool, privacy filter, inSampleSize, SSRF guard"]
            TapSTT["On-Demand Tap-to-Talk (speech_to_text, onDevice preferred)"]
        end
    end

    subgraph Backend["Authenticated Serverless Backend (Cloud Functions Gen 2 / Cloud Run — Node 22 TS)"]
        AuthMW["Verify Firebase ID Token + App Check (Play Integrity)"]
        Quota["Atomic Rate-Limit & Daily Quota (Firestore/Redis)<br/>+ Global Daily Spend Kill-Switch"]
        AIGW["AI Gateway (Zod validation, compaction, max_tokens,<br/>drop historical images, prompt-injection framing)"]
        SafetyEngine["Structured Safety JSON + Confidence Gate<br/>+ Offline/Server Toxin Override DB"]
        AcctDel["Account Deletion Function (recursiveDelete + Auth + Storage)"]
        SearchProxy["Optional Server Search Proxy (or browser fallback)"]
    end

    subgraph Cloud["Managed Google Cloud / Firebase"]
        FBAuth2["Firebase Auth + Credential Manager + Email Enumeration Off"]
        FS2["Cloud Firestore (Strict schema rules + App Check + PITR)"]
        GCS["Optional Encrypted Cloud Storage / R2 (10 MB cap, MIME check)"]
        Gemini["Vertex AI / Gemini API Paid Tier (server-pinned model IDs)"]
        RC["Firebase Remote Config (kill switches, force update, model ID)"]
        Alert["Cloud Monitoring + Billing Budget Pub/Sub Kill-Switch"]
    end

    Screens --> Domain --> Repos
    Repos --> DriftDB
    Repos --> DataStore
    Repos --> Teardown
    Repos --> Obs
    Repos <-->|"Pigeon type-safe IPC"| LiveNotif
    Repos <-->|"Pigeon type-safe IPC"| NativeOverlay
    Repos --> TapSTT
    NLSv2 --> NativeOverlay
    WorkMgr --> LiveNotif
    Repos -->|"Direct SDK + App Check"| FBAuth2
    Repos -->|"Direct SDK + Strict Rules"| FS2
    Repos -.->|"Optional opt-in media"| GCS
    Repos -->|"HTTPS + ID Token + App Check"| AuthMW
    AuthMW --> Quota --> AIGW --> Gemini
    AIGW --> SafetyEngine
    AIGW --> SearchProxy
    Teardown --> AcctDel
    RC --> Repos
    Alert --> Quota
```

**Memory & Reliability Delta (v1.0 → v2.0):**
- Flutter Engines per device: **3 → 1** (saves **~80–160 MB RAM** on 2–4 GB phones!) `[INFERRED]`
- Boot-time FGS crashes on Android 15/16: **Guaranteed crash → Eliminated** (`WorkManager` + `ProgressStyle`)
- Client-extractable AI/Search keys: **2 live bearer tokens → 0**
- Local data encryption & UID isolation: **None (shared Hive + XML) → Per-UID `sqlite3mc` encrypted Drift DB**
- AI cost at 100k MAU: **Unbounded / \$2.3k–\$15k+/mo → ~\$300–\$500/mo** (hard-capped by quotas & kill switch)

---

## 3. Actual vs. Documented Feature Architecture

| Feature | Documented Claim | Actual Code Reality `[VERIFIED]` |
|---|---|---|
| Cloud media/photo sync | Firebase Storage syncs photos & vet records (`README.md:114`, `ProjectReport.md:31,61`) | **On-device only** (`LocalStorageService` unencrypted Hive + `/appDocs/neko/`). `storage.rules` deleted in `163aa541`. |
| Feeding schedules & mood logs | Stored in Firestore (`ProjectReport.md:31,61`) | **Do not exist.** Only ephemeral in-memory/SharedPrefs countdown (`NotchController.startTimer`). |
| Voice assistant TTS | Spoken reply via TTS (`hey_neko_controller.dart:100-101`, `chat_service.dart:128`) | **Removed** (`flutter_tts` dropped). UI sits silently in `HeyNekoPhase.speaking`; prompt still wastes instructions requesting "spoken sentences"! |
| Wake-word detection | "On-device `speech_to_text` loop" (`wake_word_controller.dart:49`) | `onDevice: true` is **NOT passed** (`speech_service.dart:95-103`) — continuously streams home audio to OS default cloud STT! |
| Web search | Live search via `search.hackclub.com` | **Broken upstream** (`422 SUBSCRIPTION_TOKEN_INVALID`); degrades to Google browser link. Comment at `search_service.dart:61-65` even contradicts `_searchCues:41` (`'find'`). |
| Secrets safety | "No secrets in the repo or the APK" (`README.md:237`) | **False.** `.env (for the judges)` + `release-key.jks` in git history; AI & Search bearer keys compiled into APK. |
| Security scan screenshots | SonarQube & Aikido "clean" (`Documentation/Security Scan/*.png`) | SonarQube scanned only **1.2k non-Dart LOC** at `2f77d9e8`; Aikido screenshot predates `f90bb074` secret leak. |

---

## 4. Complete Dependency Audit & Late-2026 Migration Playbook

### Direct Dependencies (`pubspec.yaml` + `pubspec.lock`)

| Package | Locked | Late-2026 Target `[VERIFIED]` | Action & Key Breaking-Change Gotcha |
|---|---|---|---|
| `firebase_core` | `2.32.0` | `4.x` (latest FlutterFire BoM) | **Upgrade (P0 w/ API 36).** Must align with `firebase_auth`, `cloud_firestore`, `firebase_app_check`, `firebase_crashlytics`. |
| `firebase_auth` | `4.16.0` | `7.x` | **Upgrade (P0).** Eliminates `PigeonUserDetails` cast bug — **delete `_runAuth()` catch-all hack** (`auth_repository.dart:226`). |
| `cloud_firestore` | `4.17.5` | `7.x` | **Upgrade (P0).** Replaces legacy Android BoM `32.8.0` / Firestore `24.11.0`; enables 16 KB alignment & App Check enforcement. |
| `google_sign_in` | `6.3.0` | `7.2.x` | **Upgrade (P1).** Breaking API: singleton `GoogleSignIn.instance.initialize()` at startup, `.authenticate()` replaces `.signIn()`, decoupled `authorizationClient` `[VERIFIED via search_web]`. |
| `hive` | `2.2.3` | **Abandoned** (0 direct imports!) | **Remove (P0).** Transitive via `hive_flutter`. |
| `hive_flutter` | `1.1.0` | **Abandoned** | **Replace w/ Drift + `sqlite3mc` (P0).** Note: 2026 Drift encryption uses `sqlite3` Dart build hooks (`source: sqlite3mc`), **NOT** deprecated `sqlcipher_flutter_libs`! `[VERIFIED via search_web]` *(If keeping lightweight KV, `hive_ce` is the maintained fork, but relational chats/docs belong in Drift SQLite.)* |
| `flutter_overlay_window` | `0.4.5` | Community-patched; dp/unit & API 36 issues | **Remove (P0).** Replace w/ native Kotlin overlay service + Android 16 `ProgressStyle` Live Updates. |
| `flutter_riverpod` | `2.6.1` | `3.4.x` | **Upgrade (P2).** Breaking gotcha: **Riverpod 3 auto-retries failing providers up to 10× with exponential backoff by default!** Configure `ProviderScope(retry: ...)` explicitly so DB/auth errors don't hammer Firebase! Adds `ref.mounted` (replaces manual `_disposed` flags) `[VERIFIED via search_web]`. |
| `riverpod_annotation` | `2.6.1` | `4.0.x` | **Upgrade w/ Riverpod 3.** |
| `go_router` | `14.8.1` | `17.5.x` | **Upgrade (P2).** Verify Android 16 predictive-back + deep-link `errorBuilder`. |
| `freezed_annotation` | `2.4.4` | `freezed 4.x` | **Upgrade (P2).** Re-run `build_runner`. |
| `json_annotation` | `4.9.0` | Latest | **Upgrade w/ `json_serializable`.** |
| `permission_handler` | `12.0.3` | `14.x` | **Upgrade (P2).** Android 15/16 permission flow fixes. |
| `file_picker` | `8.3.7` | `13.6.x` | **Upgrade (P2).** 5 majors behind! Android 15/16 SAF URI handling & streaming API (`withReadStream: true` avoids `readAsBytes()` OOM!). |
| `open_filex` | `4.7.0` | `5.x` | **Upgrade (P2).** Verify `FileProvider` grants on API 36. |
| `speech_to_text` | `7.4.0` | Current (`7.3+`) | **Keep for tap-to-talk ONLY (P0 for wake word).** Pass `onDevice: true` when available + disclose fallback clearly. |
| `audioplayers` | `6.7.1` | Current | **Review/Remove (P1).** Only plays 1 looping 4.36 MB MP3; configure `AudioContext(android: AndroidAudioContext(audioFocus: AndroidAudioFocus.none))` or drop MP3. |
| `google_fonts` | `6.3.3` | Active | **Remove (P2).** Only 1 call site (`google_sign_in_button.dart:49`) fetching Roboto from CDN! Use system/bundled font. |
| `cached_network_image` | `3.4.1` | Active | **Remove (P2).** 0 imports; pulls `sqflite*`, `flutter_cache_manager`, `octo_image` bloat! |
| `animated_text_kit` | `4.3.0` | Active | **Remove (P3).** 0 imports. |
| `cupertino_icons` | `1.0.9` | Active | **Remove (P3).** 0 imports (Android-only). |
| `flutter_staggered_animations` | `1.1.1` | Stale (~2022) | **Replace w/ `flutter_animate` (P3).** Redundant. |
| `http` | `1.6.0` | Active | **Keep** — wrap in client with timeouts, byte-cap reader, retry w/ jitter, and `Retry-After`. |
| `image_picker` | `1.2.2` | Active | **Keep** — re-encode via `flutter_image_compress` (strips EXIF GPS + caps dimensions) and delete temp files in `finally`! |
| `shared_preferences` | `2.5.5` | Active | **Keep for <1 KB flags only.** Remove chats, drafts with sensitive data, and album art. |
| `shimmer` | `3.0.0` | Active | **Keep.** |
| `lottie` | `3.3.3` | Active | **Keep (main app only; remove from overlay).** Inspect `404 Sleep Cat.json` embedded data URI. |
| `flutter_svg` | `2.3.0` | Active | **Keep or replace** `google-icon.svg` with official Google 4-color mark. |
| `confetti` | `0.8.0` | Active | **Keep.** |
| `flutter_animate` | `4.5.2` | Active | **Keep.** |
| `url_launcher` | `6.3.2` | Active | **Keep** — wrap behind `SafeUrlLauncher` (`https://` + non-empty host only). |
| `chiclet` | `1.2.1` | Niche | **Keep or replace** w/ 30-line local widget (removes supply-chain dep). |
| `path_provider` | `2.1.6` | Active | **Keep.** |
| `tutorial_coach_mark` | `1.3.3` | Active | **Refactor wrapper** (cancel cleanly on logout/back/dispose). |
| `logger` | `2.7.0` | Active | **Wrap/Replace** (disable `PrettyPrinter` in release; forward errors/breadcrumbs to Crashlytics/Sentry with PII scrubbing). |

### Missing Production Dependencies to Add
`firebase_app_check`, `firebase_crashlytics` (or `sentry_flutter`), `firebase_analytics`, `firebase_performance`, `firebase_remote_config`, `package_info_plus`, `drift`, `drift_dev`, `sqlite3` (with `sqlite3mc` build hook), `flutter_secure_storage` (**note:** `EncryptedSharedPreferences` is **deprecated** as of `security-crypto 1.1.0-alpha07`; verify `flutter_secure_storage` 10+ uses native Keystore/Tink without legacy `encryptedSharedPreferences: true` flag `[VERIFIED via search_web]`), `flutter_image_compress`, `mime` (magic-byte check), `characters` (grapheme length), `pigeon` (type-safe Dart↔Kotlin IPC), `mocktail`, `flutter_localizations` + `intl`.

### Native Gradle Cleanup (`android/app/build.gradle.kts`)
- Delete `firebase-messaging:23.4.1` force pin (line 57, 65 — dead `live_activities` relic).
- Delete `play-services-auth:21.0.0` (line 78 — superseded by Credential Manager via `google_sign_in 7`).
- Delete `kotlinx-coroutines-play-services:1.7.3` (line 81 — 0 references in Kotlin).
- Delete `rive.ndk.version` and `android.ndk.suppressMinSdkVersionError` (`android/gradle.properties:17,22`).

---

## 5. Full Cross-Layer & Cross-Feature Coupling Matrix (68 Verified Violations)

Earlier naive package-import checks missed **relative parent imports** (`../`). Scanning all **458** relative parent imports in `lib/` revealed **68 cross-layer / cross-feature imports** `[VERIFIED via rel_imports.py]`:

| Dependency Direction | Count | Concrete Violations (Representative & Root Causes) | Target Fix |
|---|---:|---|---|
| **`core/` → `app/` or `features/`** | **7** | `notch_controller.dart:12-13` → `app_colors.dart`, `onboarding_persistence.dart`; `notch_overlay_entry.dart:9` & `notch_theme_mapper.dart:3` → `neko_palette.dart`; `neko_button.dart:4-6` → `app_colors/spacing/text_styles` | Move `sharedPreferencesProvider` → `core/providers/`; move design tokens → `core/theme/` (`ThemeExtension`); remove `notch_controller → onboarding`! |
| **`shared/` → `app/`** | **11** | `page_transitions.dart:8`, `auth_divider.dart:3-4`, `google_sign_in_button.dart:5`, `neko_snackbar.dart:3-4`, `neko_text_button.dart:3-4`, `neko_text_field.dart:4-5`, `paw_background.dart:6` | Move theme/tokens below `shared/` (into `core/design/`) or read `Theme.of(context)` exclusively! |
| **`profiles/` → `onboarding/`** | **12** | `profile_repository.dart:9`, `profile_edit_controller.dart:5`, `profile_provider.dart:5`, `edit_cat_screen.dart:18-21`, `home_screen.dart:15-16`, `profile_detail_screen.dart:20`, `cat_avatar.dart:7`, `cat_profile_banner.dart:6` | **Inverted domain ownership!** `CatProfile`, `BreedCatalog`, `CalorieCalculator`, `AvatarPresets`, and `OnboardingOptions` belong in `features/cats/domain/` (or `domain/models/`), NOT inside `features/onboarding/`! |
| **`voice/` → `chat/` + `onboarding/` + `profiles/` + `settings/`** | **8** | `hey_neko_controller.dart:11-16`, `wake_word_controller.dart:15`, `hey_neko_page.dart:15` | Extract shared `AiGatewayClient` + `CatContextBuilder` into `core/ai/` and `domain/`; remove `settings/` import via `Theme.of(context)`. |
| **`safety/` → `chat/` + `onboarding/` + `profiles/`** | **6** | `safety_scan_controller.dart:9-13`, `safety_scan_sheet.dart:10` | Move AI transport out of `features/chat/data/chat_service.dart` into `core/ai/`; decouple `SafetyScanSheet` from `chat_provider.dart`. |
| **`chat/` → `onboarding/` + `profiles/` + `safety/` + `settings/`** | **5** | `chat_history_provider.dart:9`, `chat_provider.dart:8-9`, `chat_screen.dart:19,23` | Use `core/providers/shared_preferences_provider.dart`, `domain/cat_profile.dart`, and route callbacks instead of direct UI imports. |
| **`onboarding/` → `auth/` + `profiles/` + `settings/`** | **5** | `onboarding_flow_view.dart:16-17`, `onboarding_status_provider.dart:8`, `onboarding_screen.dart:5`, `coat_color_step.dart:11` | **Cycle: `onboarding` ↔ `profiles`!** Also `coat_color_step` mutates global theme during draft preview! |
| **`settings/` → `auth/` + `onboarding/` + `tour/` + `voice/`** | **5** | `settings_screen.dart:24-26`, `sound_settings_controller.dart:5`, `theme_controller.dart:6` | Move `sharedPreferencesProvider` out of `onboarding/`; inject actions cleanly. |
| **`profiles/` → `documents/` + `settings/` + `tour/`** | **5** | `profile_detail_screen.dart:14,18`, `home_screen.dart:17-19` | Compose feature widgets in `app/` router or feature slots. |
| **`auth/` → `chat/` + `onboarding/`** | **2** | `auth_provider.dart:9-10` | **Cycle: `auth` ↔ `onboarding`!** Replace direct imports with `SessionTeardownService` listener registry (`List<Future<void> Function(String uid)>`). |
| **`tour/` → `onboarding/` + `profiles/`** | **2** | `tour_persistence.dart:4`, `home_tour.dart:12` | Use `core/` prefs & read cat state via interface. |

**Architectural Invariant to Enforce in CI (`import_lint` / `custom_lint`):**
- `core/` → **no** imports from `app/` or `features/`.
- `shared/` → may import `core/` only (**no** `app/` or `features/`).
- `domain/` (`CatProfile`, `BreedCatalog`, `CalorieCalculator`, `SafetyVerdict`) → **pure Dart only** (no Flutter, no Firebase, no Riverpod).
- `features/<A>/` → may NOT import `features/<B>/` internal `data/`/`providers/`/`ui/`; cross-feature orchestration happens strictly in `app/` or via `core/` interfaces/events.

---

## 6. God Classes, Mutable Global State & Side Effects in `build()`

### Top 5 Monolith Files (`deep_scan.py` `[VERIFIED]`)
1. `lib/core/notch/overlay/widgets/notch_pill.dart` — **2,468 LOC** (26 classes, **14 `!`**, 7 `AnimationController`s, 10 `Timer`s, 0 `Semantics`).
2. `lib/shared/motion/page_transitions.dart` — **900 LOC** (9 classes, 3 `AnimationController`s, 4 `ImageFiltered.blur` calls).
3. `lib/features/settings/ui/settings_screen.dart` — **769 LOC** (11 classes, 3 `!`, handles 6 cards + sign-out curtain + perms).
4. `lib/features/chat/ui/chat_screen.dart` — **631 LOC** (7 classes).
5. `lib/features/voice/providers/hey_neko_controller.dart` — **568 LOC** (2 classes).

### Mutable Hidden Global State Inventory
| Global | File & Line | Leak / Bug Impact |
|---|---|---|
| `AppColors.palette` | `lib/app/theme/app_colors.dart:16` | Forces `ref.watch(themeControllerProvider)` hacks in unrelated leaf widgets & breaks `const`. |
| `NotchBridge` (`object`) | `NotchBridge.kt:29-51` | Holds mutable `sink`, `listenerConnected`, `mediaShownDirect`, static `controlBoundEngine`, and **leaked `Service` `context`** captured in MethodChannel lambda! |
| `_lastArtKey` / `_lastArtBytes` | `notch_pill.dart:1172-1173` | Never cleared on sign-out or `_clearAll()`; leaks previous user's media art! |
| `HomeTour._handledUid` | `home_tour.dart:54` | Static mutable UID never cleared on sign-out; switching A → B → A skips tour unpredictably. |
| `AudioService` (14 static fields) | `audio_service.dart:61-82` | Mutable static `AudioPlayer`s + `Timer.periodic` fade handles with no `dispose()`. |
| `LocalStorageService` static `_box` / `_root` | `local_storage_service.dart:19-20` | Single global un-namespaced Hive box across all accounts! |
| `NekoNotificationListenerService.instance` | `NekoNotificationListenerService.kt:490` | Never cleared in `onDestroy()` (service has no `onDestroy()`!). |

### Side Effects Executed Inside `build()`
- `neko_app.dart:33` — calls `syncTheme()` (MethodChannel IPC!) on every rebuild.
- `keyboard_cat.dart:52` — schedules `addPostFrameCallback` on every build.
- `home_screen.dart:45` — schedules `addPostFrameCallback` on every build.
- `profile_detail_screen.dart:378` — schedules `addPostFrameCallback` on every 1-second timer tick build!
- `edit_cat_screen.dart:187` — calls `_initFrom(cat)` mutating controllers/state fields during `build()`.
- `onboarding_provider.dart:45` — synchronous `File.existsSync()` disk I/O inside provider `build()`.

---

## 7. Complete Dead Code & Dead Assets Summary
- **Dart files:** `lib/features/onboarding/ui/widgets/choice_card.dart` (111L, 0 refs), `lib/shared/widgets/neko_mascot.dart` (15L, returns `fallback`).
- **Symbols:** `OnboardingOptions.breeds` (`onboarding_options.dart:10-25`, 0 refs), `AuthRepository.completeGoogleSignIn` & `googleAccountChangesProvider` (web-only dead code), 26 of 27 `SoundId` enum values (no audio files exist!).
- **Assets:** `assets/animations/Le Petit Chat _Cat_ Noir.json` (8.5 KB), `assets/animations/loader_cat.json` (27.9 KB), `assets/images/neko_logo.png` (70B 1×1), `assets/images/sleeping_cat.png` (70B 1×1).
- **Gradle / Props:** `firebase-messaging:23.4.1`, `kotlinx-coroutines-play-services:1.7.3`, `rive.ndk.version=28.2.13676358`, `android.ndk.suppressMinSdkVersionError=21`.
- **Pub deps:** `cached_network_image`, `animated_text_kit`, `cupertino_icons`, `hive` (transitive), `google_fonts` (1 call site).
