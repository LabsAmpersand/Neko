# 00 — Executive Summary: Neko Production Readiness Audit (Deepened Edition)

**Repository:** `https://github.com/dhruvin-sarkar/Neko` (HEAD `89928f86`, 2026-07-27)  
**Target Scale:** Public Google Play Launch — **100,000+ MAU**  
**Audit Coverage:** **247 / 247 tracked files (100%)** | **215 git commits scanned** | **Pure-Dart Runtime Fuzz Executed** | **Strict Read-Only**  
**Total Actionable Findings:** **138** — **25 `P0`** | **60 `P1`** | **48 `P2`** | **5 `P3`** *(+ 1 `PASS/Keep`: `SEC-16`)*  
**Dossier Size:** **14 reports** incl. full STRIDE threat model, OWASP MASVS v2 scorecard, hardened `firestore.rules`, Drift + `sqlite3mc` schema, Android 16 Live Updates & `DisplayCutout` Kotlin specs, Cloud Functions Gen 2 AI gateway spec, GitHub Actions CI/CD YAML, **95 concrete test cases**, **Play Store Data Safety / Legal / IP-license / SRE Ops pack**, and **7 ready-to-paste Claude execution prompts**.

---

## 1. Brutally Candid Ship-Readiness Verdict: **NO-GO (Red Block)**

Neko is a genuinely creative, well-styled hackathon companion app — **and it is completely unsafe, Play-Store-unshippable, and architecturally unable to survive even 100 active users as built.**

| Scale Tier | Guaranteed Failure Mode |
|---|---|
| **Play Store Upload (0 users)** | Hard-rejected: `com.example.neko` ID, debug-signed release, leaked `release-key.jks`, floating `targetSdk` (must pin **API 36 / Android 16**), **no in-app or web account deletion**, unverified 16 KB `.so` alignment (`Feb 1, 2027` hard block), and 4 high-risk permissions (`BIND_NOTIFICATION_LISTENER_SERVICE`, `SYSTEM_ALERT_WINDOW`, `FOREGROUND_SERVICE_SPECIAL_USE`, `FOREGROUND_SERVICE_MICROPHONE`) with zero prominent disclosures. |
| **100 Active Users** | Shared Hack Club AI key hits **\$3/day hard cap (`402`)**; ToS forbids proxy/commercial use. Live API keys & keystore sit permanently in git history. `BootReceiver` crashes on **Android 15/16 reboots** (`ForegroundServiceStartNotAllowedException` + Direct Boot `IllegalStateException`). Triple `FlutterEngine` OOMs 2–3 GB phones. Infinite `450ms/900ms` `SpeechRecognizer` loop drains batteries, beeps nonstop, and silently streams home audio to Google cloud STT. |
| **10,000 MAU** | Zero Crashlytics/Sentry = total blindness across Samsung One UI, Xiaomi HyperOS, OnePlus, Vivo, and Pixel crashes. All chats inside 1 `SharedPreferences` JSON key + base64 album art bloat XML into ANRs/OOMs. Permissive `firestore.rules` + zero App Check invite trivial bot abuse. One prompt-injected or stale-photo safety scan (`AI-18`!) showing green `"Looks safe"` on a lily creates severe real-world harm/legal liability. |
| **100,000 MAU** | Unoptimized AI cost hits **\$3,000–\$15,000+/mo** (or **\$50,000+/day** under key-extraction abuse). Without Remote Config kill-switches, backend quotas, structured logging, CI/CD, and automated tests (**currently 1.4% test ratio; 0% Kotlin/Rules/AI tests**), one regression takes down the entire fleet with no emergency lever. |

---

## 2. All 25 `P0` Launch Blockers (Grouped by Blast Radius)

| Rank | Ticket(s) | Blocker | Blast Radius |
|---|---|---|---|
| 1 | `SEC-01`, `SEC-02`, `SEC-03` | Live Firebase/Hack Club/Search keys + `release-key.jks` leaked in git history; AI & Search keys compiled into APK | Total credential & signing-key compromise; unbounded quota theft |
| 2 | `AI-01`, `AI-02`, `AI-05` | Direct client → Hack Club AI (\$3/day cap, teen-only ToS, legacy `gemini-3-flash-preview`), zero quotas/kill-switch | Global AI outage from ~50–150 users or single abuser |
| 3 | `AI-16`, **`AI-18`** | Green `"Looks safe"` with zero vet disclaimer + OCR injection + **cross-turn stale photo reuse on failed Turn 5 safety scan (`chat_service.dart:152-168`)** | Lethal pet poisoning / wrongful-death liability |
| 4 | `AUTH-01`, `PLAT-01`, `SEC-04` | Missing in-app + web account deletion, floating `targetSdk` (pin API 36 + 16 KB `.so`), debug-signed release | Guaranteed Google Play rejection |
| 5 | `NOTCH-11`, `NOTCH-12`, `NOTCH-13` | Triple `FlutterEngine` OOM; `BootReceiver` crashes on API 35/36 & Direct Boot; uncaught mic FGS crashes | Boot crashes & OOM kills across global Android fleet |
| 6 | `NOTCH-14`, `AI-04` | Infinite `SpeechRecognizer` wake loop claiming "on-device" while streaming ambient home audio to cloud STT | Severe privacy/GDPR/wiretap risk, battery drain, Play rejection |
| 7 | `NOTCH-01`, `NOTCH-02` | Hardcoded `topInset = 28` & `topCenter` (0 `DisplayCutout` API) + `showOverlay` px vs `resizeOverlay` dp mismatch | Broken notch positioning across OEM punch-holes & foldables |
| 8 | `DB-01`, `DB-02`, `AUTH-02` | Un-namespaced abandoned Hive 2.2.3 + all chats in 1 `SharedPreferences` JSON blob + incomplete logout leaking **8 surfaces** | Cross-account vet/chat leak, startup XML OOMs, data loss |
| 9 | `DB-03`, `DB-04` | `firestore.rules` has 0 schema/size/quota checks + **3 unbounded `readAsBytes()` OOMs** + Hive race | Bot billing attacks; instant OOM on large file uploads |
| 10 | `AI-03` | Broken `search.hackclub.com` (`422`) + bearer token in APK | Dead feature + exposed secret |
| 11 | `OBS-01` | Zero crash reporting (Crashlytics/Sentry), Remote Config kill-switches, or CI/CD | Total blindness across 100k fragmented OEM devices |

---

## 3. Strategic "Patch vs. Rewrite" ADRs & Quantified Delta

| ADR | Subsystem | Decision | Target Architecture (2026 Verified) | Impact Delta |
|---|---|---|---|---|
| **ADR-1** | **Notch / Dynamic Island** | **FULL REWRITE** | Default timers → **Android 16 `Notification.ProgressStyle` Live Updates** (zero overlay perm!). Opt-in island → **1 native Kotlin + Compose/Views service** w/ real `DisplayCutout` + exact-bounds touch. Delete `NotchBootService` + `flutter_overlay_window`. | **3 → 1 FlutterEngine** (-80–160 MB RAM); boot crashes eliminated |
| **ADR-2** | **AI Pipeline & Search** | **FULL REWRITE** | Thin **Cloud Functions Gen 2 / Cloud Run** gateway (Node 22 TS + Zod) verifying ID Token + App Check (Play Integrity), atomic quotas, global daily spend kill-switch, sliding-window compaction, `max_tokens`, structured safety JSON + toxin override DB. | **\$3k–\$15k+/mo → \$300–\$600/mo** at 100k MAU; 0 keys in APK |
| **ADR-3** | **DB & Local Storage** | **REFACTOR + REPLACE LOCAL** | Hardened **Cloud Firestore** (strict schema rules, PITR, App Check) + **per-UID Drift SQLite w/ `sqlite3mc` build hook** (NOT deprecated `sqlcipher_flutter_libs`!) + atomic UUID file vault. | Eliminates XML OOMs, Hive abandonment & cross-user leaks |
| **ADR-4** | **Auth & Session** | **REFACTOR + UPGRADE** | `firebase_auth 7.x` + **`google_sign_in 7.x` (Credential Manager)**; delete `_runAuth` hack; add **in-app + web Account Deletion** + `SessionTeardownService` (all 8 leak surfaces!). | Play compliant; zero cross-account residue |
| **ADR-5** | **Wake Word** | **REMOVE / DEFER** | Ship **tap-to-talk only** v1.0 (`speech_to_text`, zero background mic FGS). v2.0 options: **Picovoice Porcupine** (~\$6k/yr Foundation) or custom-trained **openWakeWord** (Apache 2.0 code; *default models are non-commercial!*). | Eliminates battery drain, beeps & wiretap liability |
| **ADR-6** | **Flutter Core & Ops** | **REFACTOR** | Flutter 3.50+ / **Riverpod 3** (`ref.mounted`, watch auto-retry!) / GoRouter 17 / API 36. Clean up **68 cross-layer/feature imports**. Add Crashlytics, Remote Config, GitHub Actions CI (incl. 16 KB `.so` check), WCAG AA `4.5:1`, `l10n`, **≥75% core tests**. | APK ~24–28 → ≤18–20 MiB; cold start >2× faster |

---

## 4. Newly Verified Highlights From Deepening Pass (v2 Dossier)

- **68 cross-layer / cross-feature relative imports** exposed (previously missed by `package:` scan; cycles: `auth ↔ onboarding ↔ profiles`!).
- **Runtime-verified Dart fuzz failures (`dart run fuzz_logic.dart`):** `CalorieCalculator` crashes on `NaN`/`Infinity`; `Validators` rejects `user@mail.sub.co.uk` & `bücher@example.de` while accepting `a..b@`, `\u202E`, `\n`, `\u0000`, 5,000-char passwords; `SafetyVerdict` outputs `SAFE` when body says `"Easter lily, fatal"`; `isSearchQuery` hijacks `"stop vomiting"` & `"cannot find my cat"`; `NotchActivity`/`NotchCommand` crash on `NaN.toInt()` & `removeType: 123`.
- **14 newly added deep findings:** `NOTCH-32..36` (invalid `mipmap` small icon + `IMPORTANCE_MIN`, Service `context` leak, unconditional `true` in `deliverToOverlay`, single-slot `notch_pending` overwrite, **400 MB PNG decompression bomb** + poisoned `downloadingArtUri`), `DB-18..20` (dual-device `onboardingComplete` race, symlink/non-atomic/colliding `clearCatData`, 1 ms filename collision), `AUTH-11` (`_displayNameFromEmail` leak + surrogate split), `SEC-17` (`brave` substring header spoof), `AI-18..20` (**cross-turn Turn 1→5 safety photo reuse!**), `FLUT-16` (sync `File.existsSync()` in `build()`, UX copy gaps).
- **Commercial Launch, IP & Play Policy Risks (`10_PLAY_LAUNCH_LEGAL_AND_OPS.md`):** **`rainbow_cat.json` has embedded name `'nyan cat'`** (DMCA/trademark risk!), `avatar_1..9.jpg` & Freesound MP3 lack commercial license records, **`READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO`** must be stripped via `tools:node="remove"` across all tracks, **Play Generative AI policy** requires an in-app `"Report issue"` button, and **Android Vitals (Mar 2026)** penalizes partial wake locks `>= 2h/24h` in `> 5%` of sessions!

---

## 5. Open Product Decisions Required From Humans Before Claude Codes

1. **Google Play Permission Strategy (`BIND_NOTIFICATION_LISTENER_SERVICE` & `SYSTEM_ALERT_WINDOW`):** Ship v1.0 with **Neko-only Android 16 Live Updates** (fastest, safest Play approval — strongly recommended) OR pursue full Dynamic Island mirroring with prominent disclosure + demo video + rejection fallback plan?
2. **Always-On "Hey Neko" Wake Word:** Ship tap-to-talk only for v1.0 (strongly recommended), or budget ~\$6,000/yr for Picovoice Porcupine / ML investment for custom openWakeWord?
3. **Cloud Storage & Sync Scope:** Add encrypted opt-in **Firebase Storage / R2** sync for vet docs/photos (~\$40–\$150/mo at 100k MAU) or keep **encrypted device-only** (and remove false sync claims from docs/UI)?
4. **Final Package ID, Firebase Env & Legal URLs:** Confirm reverse-domain `applicationId` (e.g., `app.neko.companion`), separate `neko-dev`/`neko-prod` Firebase projects, Privacy Policy URL, Terms URL, and **hosted Account Deletion web URL**.
5. **AI Provider, Free-Tier Quotas & Legal Review:** Confirm Gemini API / Vertex AI paid tier, free vs. **Neko Pro (\$3.99–\$4.99/mo)** quotas, and legal sign-off on veterinary disclaimer wording.
6. **Background Cottagecore MP3:** Remove 4.16 MiB bundled MP3 (recommended — saves APK size & avoids audio focus / Freesound license issues) or make it opt-in streamed?
7. **Git History Rewrite:** Confirm if `github.com/dhruvin-sarkar/Neko` stays private or public — if public, run `git filter-repo` after rotating keys/keystore AND removing 78.82 MiB GIFs.
8. **iOS / Cross-Platform Timeline:** Confirm Android-only for v1.0 (if iOS within 12 mo, plan ActivityKit / Live Activities instead of Android overlays).

---

## 6. Complete Report Navigation Index

`00_EXECUTIVE_SUMMARY.md` (this file) · `00_SETUP_AND_BASELINE.md` (secrets/rotation/metrics) · `FILE_LEDGER.md` (247/247 `[x]`) · `01_ARCHITECTURE_AND_DATAFLOW.md` (diagrams/deps/68-import matrix) · `02_NOTCH_AND_ANDROID_PLATFORM.md` (`NOTCH-01..36`, Kotlin specs, FMEA) · `03_DATABASE_AND_DATA_ARCHITECTURE.md` (`DB-01..20`, rules, Drift `sqlite3mc`) · `04_AUTH_AND_SECURITY.md` (`SEC-01..17`, `AUTH-01..11`, STRIDE, MASVS v2) · `05_AI_PIPELINE_AND_ECONOMICS.md` (`AI-01..20`, gateway TS, toxin DB, ROI) · `06_FLUTTER_QUALITY_AND_SCALE.md` (`FLUT-01..16`, `PERF-01..08`, `OBS-01..08`, CI YAML) · `07_FILE_BY_FILE_AUDIT.md` (247 files line-by-line) · `08_CLAUDE_HANDOFF_PLAN.md` (`WS-1..6` tickets) · `09_TEST_STRATEGY_AND_VERIFICATION_MATRIX.md` (95 test cases, skeletons, OEM matrix, rollout) · **`10_PLAY_LAUNCH_LEGAL_AND_OPS.md` (Data Safety, Legal/GDPR, IP audit, Vitals, SRE runbook)** · **`11_CLAUDE_EXECUTION_KIT.md` (Decision sheet, `CLAUDE.md`, 7 kickoff prompts, traceability)**.
