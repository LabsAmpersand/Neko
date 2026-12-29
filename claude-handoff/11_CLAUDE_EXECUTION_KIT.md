# 11 — Claude Engineering Agent Execution Kit (Drop-In Ready)

**Purpose:** Makes it effortless and zero-ambiguity for a main **Claude engineering agent** to execute ALL **138 remediation tickets** cleanly across manageable sessions — with zero context blowup, zero guessing, zero regressions, and strict verification gates between every workstream.

---

## 1. Pre-Flight Human Decision Sheet (Fill Out FIRST Before Session 1!)

Copy/confirm these 8 answers with the human owner and pass them to Claude at Session 0:

| # | Decision | Recommended Safe Default (Fastest Play Approval) | Your Final Choice |
|---|---|---|---|
| **D1** | Notch / Notification Mirroring (`WS-3`) | **Option A:** Ship v1.0 with Neko-only **Android 16 `ProgressStyle` Live Updates** (drop `SYSTEM_ALERT_WINDOW` & `BIND_NOTIFICATION_LISTENER_SERVICE` from Play build!) | `[ ] A (Live Updates)  [ ] B (Opt-in Native Kotlin Island + NLS)` |
| **D2** | "Hey Neko" Wake Word (`WS-3`) | **Tap-to-talk ONLY** for v1.0 (zero background mic FGS; defer Porcupine ~\$6k/yr / custom openWakeWord to v2.0) | `[ ] Tap-to-talk v1.0  [ ] Licensed Porcupine` |
| **D3** | Vet Docs / Chats Cloud Sync (`WS-4`) | **Encrypted device-only** (Drift + `sqlite3mc`) for v1.0; remove false sync claims from docs/UI (add R2/Firebase Storage opt-in sync in v1.1) | `[ ] Device-only v1.0  [ ] Add Firebase Storage / R2 now` |
| **D4** | Final Package ID, Env & URLs (`WS-1/2`) | `app.neko.companion` + `neko-dev` / `neko-staging` / `neko-prod` + `https://neko.app/{privacy,terms,delete-account}` + `support@neko.app` | `_________________________` |
| **D5** | AI Provider, Quotas & Pricing (`WS-5`) | Vertex AI / Gemini API paid tier behind Cloud Functions Gen 2 (`15 chat + 3 scans/day` free; `Neko Pro $3.99–$4.99/mo`) | `_________________________` |
| **D6** | Cottagecore MP3 & IP Assets (`WS-2/6`) | **Delete** 4.16 MiB MP3, **`rainbow_cat.json` ("nyan cat")**, dead assets, and replace `avatar_1..9.jpg` w/ original licensed 512×512 WebP | `[ ] Delete/Replace all  [ ] Keep verified CC0 only` |
| **D7** | Git History Purge (`WS-1`) | Run `git filter-repo` to remove `.env (for the judges)`, `release-key.jks`, and 78.82 MiB GIFs **after** rotating keys/keystore | `[ ] Purge (public repo)  [ ] Keep private + rotate only` |
| **D8** | Platform Scope (`WS-2`) | **Android-only** v1.0 (iOS/ActivityKit planned separately post-launch) | `[ ] Android-only  [ ] Restore iOS` |

---

## 2. Drop-In `CLAUDE.md` Template (Place at Repo Root During Remediation!)

```markdown
# Neko Engineering Guardrails (Production 100k+ MAU Hardening)

## Source of Truth
All audit findings, specs, schemas, and test gates live in `../neko-audit-reports/`:
- Architecture & 68-import rules: `01_ARCHITECTURE_AND_DATAFLOW.md`
- Tickets & Workstreams: `08_CLAUDE_HANDOFF_PLAN.md`
- Test cases & scripts: `09_TEST_STRATEGY_AND_VERIFICATION_MATRIX.md`
- Play Store, Legal, IP & SRE: `10_PLAY_LAUNCH_LEGAL_AND_OPS.md`

## Hard Security & Build Rules (NEVER VIOLATE)
1. Never commit `.env*` (except `.env.example`), `*.jks`, `*.keystore`, `*.p12`, `key.properties`, or `google-services.json`.
2. Never embed AI/Search/server API keys in Dart, Kotlin, XML, or `--dart-define`.
3. Never fall back to `signingConfigs.getByName("debug")` in `release`.
4. Never request `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, or `READ_EXTERNAL_STORAGE` (keep `tools:node="remove"` in Manifest).
5. Always validate external URLs via `SafeUrlLauncher` (`https://` + non-empty host + empty `userInfo`).
6. Always verify uploaded/picked files by magic bytes + 10 MB streaming cap (never unbounded `readAsBytes()`).
7. Never catch `Object`/`Exception` silently — log via structured PII-scrubbed logger or rethrow.
8. Never ship unverified asset/meme characters (`rainbow_cat.json` "nyan cat", unattributed `avatar_*.jpg`).

## Architecture Layer Rules
- `lib/core/` MUST NOT import `lib/app/` or `lib/features/`.
- `lib/shared/` MUST NOT import `lib/app/` or `lib/features/`.
- `lib/domain/` is pure Dart only (no Flutter, Firebase, or Riverpod).
- Features MUST NOT import another feature's internal `data/`, `providers/`, or `ui/`.
- Use `ThemeExtension<NekoPalette>` — NEVER mutate global `AppColors.palette`.

## 2026 SDK Gotchas
- **Flutter / Android:** Pin `compileSdk = 36`, `targetSdk = 36`, JDK 17, NDK r28+, verify 16 KB `.so` alignment.
- **Riverpod 3:** Auto-retries failing providers up to 10× by default — configure `ProviderScope(retry: ...)` explicitly! Use `ref.mounted` after `await`.
- **Drift Encryption:** Use `sqlite3` Dart build hooks (`source: sqlite3mc`), NOT deprecated `sqlcipher_flutter_libs`.
- **Secure Storage:** Do NOT pass deprecated `encryptedSharedPreferences: true` (`androidx.security:security-crypto` is deprecated!).
- **Google Sign-In 7:** Singleton `GoogleSignIn.instance.initialize()` + `.authenticate()` + decoupled `authorizationClient`.
- **Android 16 Live Updates:** No `RemoteViews`, no `setColorized(true)`, no `setGroupSummary(true)`, no `IMPORTANCE_MIN`, monochrome vector small icon (NEVER `R.mipmap.ic_launcher`).

## Required Checks Before Every Commit / PR
- `dart format --output=none --set-exit-if-changed lib test`
- `flutter analyze --fatal-infos`
- `flutter test`
- For Android changes: `cd android && ./gradlew testDebugUnitTest lintRelease`
- For Rules changes: `cd functions && npm test` (Firestore emulator)
- Commit atomically with plain single-line imperative messages; never add AI co-author trailers.
```

---

## 3. Ready-to-Paste Session Kickoff Prompts (7 Focused Sessions)

> Run **one session per workstream** so Claude keeps razor-sharp context, runs real tests after every unit of work, and pauses cleanly if a human secret/console step is required.

### Session 0 — Environment Bootstrap & Baseline Reproduction
```text
You are executing Session 0 of the Neko production remediation plan.
Read FIRST: ../neko-audit-reports/00_SETUP_AND_BASELINE.md, 00_EXECUTIVE_SUMMARY.md, and 11_CLAUDE_EXECUTION_KIT.md.
Decisions confirmed: [PASTE D1–D8].

Tasks:
1. Verify local toolchain versions (flutter, dart, java 17, Android SDK API 36, NDK r28+, node 22, firebase-tools, gitleaks). Report any blocker immediately without hacking around it.
2. Add the CLAUDE.md template from 11_CLAUDE_EXECUTION_KIT.md to repo root.
3. Run baseline `flutter pub get`, `flutter analyze`, and `flutter test` on the current branch and record exact starting errors/warnings in a new branch `fix/ws0-baseline`.
4. Do NOT edit app logic yet. Stop and report exact baseline status + any missing dev configs (`google-services.json` for `neko-dev`, local flavor setup).
```

### Session 1 — `WS-1`: Security, Secrets, Manifest & Signing Containment
```text
Execute WS-1 from ../neko-audit-reports/08_CLAUDE_HANDOFF_PLAN.md (tickets: SEC-01, SEC-02, SEC-04, SEC-05, SEC-08, SEC-11, SEC-13, SEC-17).
Read FIRST: 04_AUTH_AND_SECURITY.md and 10_PLAY_LAUNCH_LEGAL_AND_OPS.md §2B.
Confirmed decisions: D4=[packageId], D7=[purge?].

Note: Human must revoke HACKCLUB_API_KEY/SEARCH_API_KEY, create new upload PKCS12 keystore, and register Firebase dev/staging/prod SHA-1s — pause and list exact manual console steps for anything you cannot do locally.
Implement:
1. Harden `.gitignore` (`.env*`, `!.env.example`, `*.jks`, `*.keystore`, `*.p12`, `key.properties`, `google-services.json`, `.vscode/`).
2. Remove debug fallback in `android/app/build.gradle.kts` release signingConfig (fail loudly if signing env vars missing).
3. Configure flavors (`dev`, `staging`, `prod`), rename `com.example.neko` → [D4 packageId], add `tools:node="remove"` for `READ_MEDIA_IMAGES`/`READ_MEDIA_VIDEO`/`READ_EXTERNAL_STORAGE`, add `android:enableOnBackInvokedCallback="true"`.
4. Implement shared `SafeUrlLauncher` (Dart + Kotlin) across all 4 URL call sites (`SEC-08`) + exact host check (`SEC-17`).
5. Add magic-byte MIME validation + 10 MB streaming cap on file picking (`SEC-11`).
Verify: TC-SEC-01 (instructions if history purge deferred), TC-SEC-02, TC-SEC-03, TC-SEC-06, TC-SEC-08, TC-SEC-12, TC-SEC-14.
Stop after green build + unit tests + clean git status with atomic commits.
```

### Session 2 — `WS-2`: SDK Upgrade, Architecture Decoupling & Hygiene
```text
Execute WS-2 from ../neko-audit-reports/08_CLAUDE_HANDOFF_PLAN.md (tickets: PLAT-01, PLAT-02, PLAT-03, SEC-07, PERF-06, PERF-07, PERF-08, OBS-08).
Read FIRST: 01_ARCHITECTURE_AND_DATAFLOW.md (§4, §5, §7), 06_FLUTTER_QUALITY_AND_SCALE.md (§4), and 10_PLAY_LAUNCH_LEGAL_AND_OPS.md §1.

Implement:
1. Upgrade Flutter/Dart/AGP/Gradle/Kotlin; pin `compileSdk = 36`, `targetSdk = 36`, `distributionSha256Sum`, Gradle dependency verification (excluding `io.flutter:*`). Remove dead native deps (`firebase-messaging:23.4.1`, `play-services-auth:21.0.0`, `kotlinx-coroutines-play-services:1.7.3`) and stale `rive.ndk.version`.
2. Upgrade core packages (FlutterFire latest, Riverpod 3 w/ explicit `ProviderScope(retry: ...)`, GoRouter 17, Freezed 4, `file_picker` 13+, `open_filex` 5+, `permission_handler` 14+); remove dead deps (`cached_network_image`, `animated_text_kit`, `cupertino_icons`, `google_fonts`, `flutter_staggered_animations`).
3. Fix IP/bloat assets: remove 4.16 MiB MP3, `rainbow_cat.json` ("nyan cat"!), dead Lottie/1x1 PNGs, `.vscode/*`, `choice_card.dart`, `neko_mascot.dart`, `OnboardingOptions.breeds`. Flag `avatar_1..9.jpg` replacement placeholder if final licensed art not yet supplied.
4. Add Android adaptive + monochrome launcher icon (`mipmap-anydpi-v26/ic_launcher.xml`) and official Google 4-color `"G"` asset (`PLAT-02`).
5. Break the 68 cross-layer/feature imports: move `sharedPreferencesProvider` to `core/providers/`, move `CatProfile`/`BreedCatalog`/`CalorieCalculator`/`AvatarPresets` to `domain/`, convert `AppColors.palette` to `ThemeExtension<NekoPalette>`.
6. Harden `analysis_options.yaml` (`strict-casts`, `strict-inference`, `strict-raw-types`, `unawaited_futures`, `cancel_subscriptions`, `close_sinks`, `use_build_context_synchronously`).
Verify: `flutter analyze --fatal-infos`, `flutter test`, `tool/check_16kb_alignment.sh`, merged manifest clean.
```

### Session 3 — `WS-3`: Live Updates / Native Overlay & Voice Overhaul
```text
Execute WS-3 from ../neko-audit-reports/08_CLAUDE_HANDOFF_PLAN.md (all NOTCH-01..36 + AI-04).
Read FIRST: 02_NOTCH_AND_ANDROID_PLATFORM.md in full and 05_AI_PIPELINE_AND_ECONOMICS.md §4.
Confirmed decisions: D1=[A or B], D2=[Tap-to-talk or Porcupine].

Implement:
1. Delete `NotchBootService.kt`, `notchBootMain`, `flutter_overlay_window`, and the 2,468-line `notch_pill.dart` monolith.
2. Delete continuous `SpeechRecognizer` wake loop + `HeyNekoListenerService` mic FGS (if D2 = Tap-to-talk v1.0). Keep on-demand tap-to-talk preferring `onDevice: true` with honest UI disclosure if cloud fallback is used.
3. Lock out `DeviceOrientation.portraitDown` (`main.dart`).
4. Implement Android 16 `Notification.ProgressStyle` Live Updates (`FeedingLiveUpdateHelper.kt` with monochrome `ic_stat_neko`, `POST_PROMOTED_NOTIFICATIONS`, API 24–35 chronometer fallback) + `WorkManager` reboot reschedule (zero `LOCKED_BOOT_COMPLETED` / Direct Boot crash!).
5. ONLY IF D1 = Option B: build single opt-in native Kotlin `NekoOverlayService` (real `DisplayCutout.boundingRects`, exact-bounds touch region, lockscreen/fullscreen hiding, crash-loop circuit breaker, `CATEGORY_*` locale-free parsing, SSRF/OOM-safe `fetchRemoteArtSafe`, bounded event queue, `applicationContext` only, `onDestroy` cleanup, prominent pre-permission disclosure).
6. Fix `NotchCommand`/`NotchActivity` JSON safety (`NaN`/`Infinity`, safe casts, partial `mergedWith`) if retained for IPC or replace with Pigeon!
Verify: TC-NOTCH-01..15 (exact subset matching D1/D2), TC-VOICE-01..02, Kotlin Robolectric tests green.
```

### Session 4 — `WS-4`: Encrypted Local DB (Drift + `sqlite3mc`), Firestore & Auth
```text
Execute WS-4 from ../neko-audit-reports/08_CLAUDE_HANDOFF_PLAN.md (tickets: DB-01..20, AUTH-01..11, SEC-06, SEC-09, SEC-10, SEC-12, SEC-14, SEC-15).
Read FIRST: 03_DATABASE_AND_DATA_ARCHITECTURE.md and 04_AUTH_AND_SECURITY.md in full.
Confirmed decisions: D3=[Device-only or Cloud sync].

Implement:
1. Replace abandoned Hive 2.2.3 and `SharedPreferences` chat JSON blob with per-UID encrypted Drift SQLite using `sqlite3` `source: sqlite3mc` build hooks (key in `flutter_secure_storage` 10+ — NO `encryptedSharedPreferences: true`!). Include `cats`, `documents`, `conversations`, `messages`, `messages_fts`, `pending_mutations`, atomic temp-write + `rename()`, UUID filenames, symlink-safe `resolveSymbolicLinksSync()`, and zero-data-loss migration from legacy Hive/prefs (per-record try/catch).
2. Deploy hardened `firestore.rules` (from `03` §3) + `firestore.indexes.json` + App Check (Play Integrity) enforcement.
3. Fix onboarding idempotency (`draftCatId`), tri-state offline error handling (`DB-07`), `FieldValue.delete()` (`DB-08`), `'YYYY-MM-DD'` birthday (`DB-09`), dynamic computed age (`DB-11`), `CalorieCalculator` NaN/Infinity guard (`DB-16`), and dual-device `onboardingComplete` race (`DB-18`).
4. Upgrade `google_sign_in 7.x` (Credential Manager), delete `_runAuth()` hack (`AUTH-03`), fix `resetPassword` await (`AUTH-05`), `currentUserProvider` (`AUTH-08`), `Validators` (`AUTH-09`), `AutofillGroup`/`autofillHints` (`AUTH-10`), `_displayNameFromEmail` (`AUTH-11`).
5. Implement `SessionTeardownService` wiping ALL 8 surfaces (`AUTH-02`) + mandatory **in-app Account Deletion** + `functions/src/account/deleteAccount.ts` (`AUTH-01`).
6. Strip EXIF GPS from picked images (`SEC-12`) & scrub PII from release logger (`SEC-15`).
Verify: Firestore rules emulator tests (TC-DB-01..07), Dart unit/migration tests (TC-DB-08..18, TC-AUTH-01..12, TC-SEC-09..11).
```

### Session 5 — `WS-5`: AI Backend Gateway, Safety Guardrails & Quotas
```text
Execute WS-5 from ../neko-audit-reports/08_CLAUDE_HANDOFF_PLAN.md (tickets: AI-01..20, SEC-03).
Read FIRST: 05_AI_PIPELINE_AND_ECONOMICS.md in full.
Confirmed decisions: D5=[provider/quotas/pricing].

Implement:
1. Build Node 22 TS + Zod gateway (`functions/` or Cloud Run): Firebase ID token + App Check verification, atomic per-UID daily quotas, global daily billing kill-switch, Remote Config model routing (`thinkingBudget: 0` for chat/JSON), sliding-window 8-turn compaction + drop historical images, `maxOutputTokens`, `AbortController` timeouts (15s/20s), retry w/ jitter + `Retry-After`, explicit SSE error events + `finishReason` check, zero prompt PII logging.
2. Build structured safety-scan endpoint (`responseJsonSchema`) + deterministic server-side Toxin Override DB + confidence `<0.85` → `CAUTION` floor + regional emergency poison-control directory + persistent vet disclaimer UI + in-app `"Report issue"` (`ai_reports`) button (`10` §2D!).
3. Remove ALL client Hack Club AI/Search keys, `search.hackclub.com` (keep Google browser fallback), dead TTS prompt lines; fix **`AI-18`** (check ONLY `messages.last`), `AI-09` (exclude `isError`), `AI-11` (cat profile in user JSON block), `AI-12` (refuse blind answer on camera cancel), `AI-17` (delete temp camera files in `finally`), `AI-19`, `AI-20`.
4. Add 100-item static FAQ/toxin cache for \$0 answers on top lethal hazards.
Verify: Vitest suite (TC-AI-01..09, TC-SAFE-01..06, TC-VOICE-03), 50-item safety red-team golden set (0% false `SAFE`!), `strings libapp.so` check.
```

### Session 6 — `WS-6`: Observability, Performance, Accessibility, CI/CD & Play Launch
```text
Execute WS-6 from ../neko-audit-reports/08_CLAUDE_HANDOFF_PLAN.md (tickets: OBS-01..07, FLUT-01..16, PERF-01..05).
Read FIRST: 06_FLUTTER_QUALITY_AND_SCALE.md, 09_TEST_STRATEGY_AND_VERIFICATION_MATRIX.md, and 10_PLAY_LAUNCH_LEGAL_AND_OPS.md.

Implement:
1. Integrate Crashlytics (Dart + native Kotlin, symbol upload) + Firebase Remote Config kill-switches & force-update screen + PII-scrubbed Analytics/Perf (`OBS-01..03`).
2. Add `.github/workflows/ci.yml` + `release.yml` + `tool/check_16kb_alignment.sh` (`OBS-04`).
3. Fix all Flutter lifecycle/perf/UX bugs (`FLUT-01..16`, `PERF-01..05`): remove `dispose()` mutations, cancelable timers + watchdog epoch, `ref.mounted` guards, cancelable `HomeTour`, `syncTheme()` listener, `Codec`/`Image`/`OverlayEntry` disposal, drop `ImageFiltered.blur`, pause `PawBackground`, remove 800ms `SplashGate`, throttle chat auto-scroll, add `cacheWidth`, fix `EditCatScreen`/`HomeScreen`/`ProfileDetailScreen`/`Routes`/`SettingsScreen`.
4. Raise `palette_contrast_test.dart` to WCAG AA `4.5:1` / `3.0:1`, fix `gingerTabby`, 48dp tap targets, add `flutter_localizations` + `app_en.arb`, register OFL 1.1 fonts in `LicenseRegistry`, add Privacy/Terms/Disclaimer/OSS links + `THIRD_PARTY_NOTICES.md`.
5. Reach ≥75% core test coverage + Maestro E2E smoke suite + prepare `delete-account` web page.
Verify: ALL 95 test cases in `09_TEST_STRATEGY_AND_VERIFICATION_MATRIX.md` green; complete Day-0 Pre-Flight Checklist in `10_PLAY_LAUNCH_LEGAL_AND_OPS.md` §5; confirm staged rollout starts at **1%**.
```

---

## 4. Master Traceability Matrix (138 Actionable Tickets → Session → Test Gates)

| Workstream / Session | Ticket IDs (Exact Count = 138 + 1 Keep) | Count | Primary `TC-*` Gates (`09_*`) |
|---|---|---:|---|
| **Session 1 (`WS-1`)** | `SEC-01, 02, 04, 05, 08, 11, 13, 17` | 8 | `TC-SEC-01..03, 06, 08, 12, 14` |
| **Session 2 (`WS-2`)** | `PLAT-01, 02, 03`, `SEC-07`, `PERF-06, 07, 08`, `OBS-08` | 8 | `TC-SEC-14, 15`, `TC-PERF-04`, `TC-PLAY-01` |
| **Session 3 (`WS-3`)** | `NOTCH-01..36`, `AI-04` | 37 | `TC-NOTCH-01..15`, `TC-VOICE-01..02` |
| **Session 4 (`WS-4`)** | `DB-01..20`, `AUTH-01..11`, `SEC-06, 09, 10, 12, 14, 15` | 37 | `TC-DB-01..18`, `TC-AUTH-01..12`, `TC-SEC-04..05, 07, 09..11` |
| **Session 5 (`WS-5`)** | `AI-01..03, 05..20`, `SEC-03` | 20 | `TC-AI-01..09`, `TC-SAFE-01..06`, `TC-VOICE-03`, `TC-PLAY-03` |
| **Session 6 (`WS-6`)** | `OBS-01..07`, `FLUT-01..16`, `PERF-01..05` | 28 | `TC-FLUT-01..07`, `TC-PERF-01..04`, `TC-A11Y-01..03`, `TC-SEC-13`, `TC-PLAY-01..02` |
| **PASS / Keep** | `SEC-16` (`network_security_config.xml` + `data_extraction_rules.xml`) | *(1)* | `TC-SEC-14` |
| **TOTAL** | **`25 P0` \| `60 P1` \| `48 P2` \| `5 P3`** | **138** *(+1 Keep)* | **95 concrete test cases** |
