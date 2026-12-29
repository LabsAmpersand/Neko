# 00 — Setup, Environment, Secret Rotation & Baseline Checks

**Audit Mode:** STRICT READ-ONLY (zero edits inside `./Neko`)  
**Repository:** `https://github.com/dhruvin-sarkar/Neko`  
**Audit Date:** 2026-12-29  
**Audited Commit (HEAD):** `89928f860656602e49dd93407365167fe2e3d9e0` (`main`, 2026-07-27 19:37:40 +0400, `"Delete .env (for the judges)"`)  
**Report Output Directory:** `c:\Projects\New folder\neko-audit-reports\` (sibling outside git repo)

---

## 1. Repository Metadata, Composition & Size Audit

- **Branch / Remote:** Single branch `main` tracking `origin/main` (`https://github.com/dhruvin-sarkar/Neko.git`). Zero tags, zero release branches. `[VERIFIED]`
- **Commit Count:** **215 commits** (`Documentation/ProjectReport.md:192` erroneously claims "126 commits across the team"). `[VERIFIED]`
- **Commit Span:** `2026-06-25 12:44:48 +0400` → `2026-07-27 19:37:40 +0400` (~32-day hackathon sprint + 1 post-hackathon deletion commit). `[VERIFIED]`
- **Authors (`git shortlog -sn --all`):**
  - `165` `dhruvin-sarkar`
  - `18` `Dhruvin Sarkar` *(duplicate identity — consolidate in `.mailmap` if desired)*
  - `16` `Akshat Sharma`
  - `16` `unknown`
- **Tracked Files:** **247 files** (`git ls-files`). `[VERIFIED]`
- **Codebase Composition (Measured via `deep_scan.py` `[VERIFIED]`):**
  - Hand-written Dart (`lib/`): **131 files**, **21,987 total LOC** (20,112 non-empty lines)
  - Generated Dart (`.g.dart` / `.freezed.dart`): **21 files**, **2,377 LOC**
  - Test Dart (`test/`): **4 files**, **309 LOC** (**1.4%** test-to-source line ratio; industry baseline for production mobile apps is 40–80%+ on core logic)
  - Kotlin (`android/app/src/main/kotlin/`): **7 files**, **1,232 total LOC** (**0%** unit test coverage!)
  - XML (`android/`): **9 files** | Gradle KTS: **3 files** | Rules: **1 file** (`firestore.rules`, 20L)
- **Disk Footprint:**
  - Working tree (excl. `.git`): **90,140,370 bytes (85.96 MiB)** `[VERIFIED]`
  - `.git` directory: **114,833,114 bytes (109.51 MiB)** `[VERIFIED]`
  - `Documentation/readmeAssets/*.gif`: **82,647,085 bytes (78.82 MiB)** in working tree + an orphaned **28.67 MB** older `readmeAssets/Notch.gif` blob persists in `.git` history! `[VERIFIED]`
  - Shipped APK media bloat: `assets/sounds/freesound_community-cottagecore-17463.mp3` = **4,361,280 bytes (4.16 MiB)** bundled inside APK and decoded before `runApp()`! `[VERIFIED]`

### Largest Tracked Binary Blobs
| File | Bytes | MiB | In APK? | Action |
|---|---:|---:|---|---|
| `Documentation/readmeAssets/Notch.gif` | 19,493,751 | 18.59 | No | Move to GitHub Release/CDN + purge history |
| `Documentation/readmeAssets/NewCat.gif` | 19,207,997 | 18.32 | No | Move to GitHub Release/CDN + purge history |
| `Documentation/readmeAssets/AI Chat.gif` | 16,152,462 | 15.40 | No | Move to GitHub Release/CDN + purge history |
| `Documentation/readmeAssets/Neko.gif` | 11,921,019 | 11.37 | No | Move to GitHub Release/CDN + purge history |
| `Documentation/readmeAssets/Themes.gif` | 7,555,806 | 7.21 | No | Move to GitHub Release/CDN + purge history |
| `Documentation/readmeAssets/CatProfile.gif` | 5,216,397 | 4.97 | No | Move to GitHub Release/CDN + purge history |
| `assets/sounds/freesound_community-cottagecore-17463.mp3` | 4,361,280 | 4.16 | **YES** | Remove from APK or make lazy opt-in stream (verify Freesound CC0 vs CC-BY!) |
| `Documentation/readmeAssets/Voice.gif` | 1,722,816 | 1.64 | No | Move to GitHub Release/CDN |
| `Documentation/readmeAssets/Maneki.gif` | 1,376,837 | 1.31 | No | Move to GitHub Release/CDN |

---

## 2. Secret, Keystore & Sensitive Artifact Scan (Working Tree + Full 215-Commit History)

> **All raw secret values are intentionally redacted** (prefix/suffix + length only). Treat every credential below as **publicly compromised**.

### Working Tree Check (`HEAD`)
- `.env` present: `False` `[VERIFIED]`
- `android/app/google-services.json` present: `False` `[VERIFIED]`
- `android/key.properties` present: `False` `[VERIFIED]`
- `release-key.jks` present: `False` `[VERIFIED]`
- Hardcoded keys in `lib/firebase_options.dart`: `False` (migrated to `AppEnv.*` `--dart-define` constants in `24799ce7`). `[VERIFIED]`

### Full Git History Leaks (`P0` — Permanent Until Rotated & Purged)

| # | Artifact / Secret | Added | Deleted | Lifetime in `HEAD` | Redacted Fingerprint | Required Action |
|---|---|---|---|---|---|---|
| 1 | `.env (for the judges)` — `FIREBASE_API_KEY` | `f90bb074` (2026-07-07) | `89928f86` (2026-07-27) | 20 days (+ forever in git history) | `AIza...lFxs` (len=39) | Restrict by Android package + SHA-1 + allowed APIs in GCP Console; rotate if unrestricted. Enable App Check. `[VERIFIED]` |
| 2 | `.env (for the judges)` — `HACKCLUB_API_KEY` | `f90bb074` (2026-07-07) | `89928f86` (2026-07-27) | 20 days (+ forever in history) | `sk-hc-v...a056` (len=73) | **Revoke immediately** on `ai.hackclub.com/dashboard`. Do NOT replace with another client key — move to server gateway (`AI-01`, `SEC-03`). `[VERIFIED]` |
| 3 | `.env (for the judges)` — `SEARCH_API_KEY` | `f90bb074` (2026-07-07) | `89928f86` (2026-07-27) | 20 days (+ forever in history) | `sk-hcs-...ce5b` (len=74) | **Revoke immediately.** Remove client search call or move behind gateway (`AI-03`). `[VERIFIED]` |
| 4 | `.env (for the judges)` — Firebase project/app IDs | `f90bb074` (2026-07-07) | `89928f86` (2026-07-27) | 20 days (+ forever in history) | `neko...3b1c` (len=10), `2006...7209` (len=12), `neko....app` (len=30), `neko....com` (len=26) | Note: Firebase identifiers are *not* secrets by themselves, but paired with missing App Check & permissive `firestore.rules`, attackers can directly target REST endpoints. Consider clean **production Firebase project** (`neko-prod`) separate from dev/hackathon (`neko-dev`). `[VERIFIED]` |
| 5 | `release-key.jks` (binary Android JKS keystore) | `cdd41072` (2026-06-25) | `163aa541` (2026-06-28) | 3 days (+ forever in history) | Binary JKS, 2,245 bytes | **Permanent signing-key compromise.** Offline GPU dictionary attacks (`hashcat -m 15500` / `john`) crack weak JKS passwords in seconds. **Never reuse for Play Store.** Generate a brand-new 4096-bit RSA upload key stored outside git/CI secrets + enroll in Google Play App Signing. `[VERIFIED]` |

### Blind Spots in Existing `Documentation/Security Scan/*.png` (9 screenshots inspected)
- SonarQube (`Screenshot 2026-07-07 120010.png`, `120332.png`) scanned only **1.2k LOC** at commit `2f77d9e8` — it **completely skipped all 22k LOC of Dart** and ran **before** `.env (for the judges)` was committed (`f90bb074`)! `[VERIFIED]`
- Aikido (`Screenshot 2026-07-07 122014.png`) marked `"Hard-Coded Credentials"` as resolved **prior** to commit `f90bb074`! `[VERIFIED]`
- **Lesson:** Never trust point-in-time hackathon scan screenshots. Enforce automated `gitleaks`, Semgrep, `dart analyze`, and OSV dependency scanning on **every PR** in CI (`OBS-04`).

### Emergency Secret-Rotation & History-Purge Runbook
Execute **in order** (do NOT purge before rotating — rotation invalidates live abuse immediately):
1. Revoke `HACKCLUB_API_KEY` and `SEARCH_API_KEY` in provider dashboards.
2. Audit GCP Cloud Logging / Firebase Auth / Firestore billing for `neko...3b1c` across `2026-07-07` → present for anomalous signups, reads/writes, or API calls.
3. Restrict `FIREBASE_API_KEY` in GCP Console (Application restriction: Android apps + new `applicationId` + SHA-1; API restrictions: Identity Toolkit, Token Service, Firestore, Firebase Installations, App Check only) — or spin up a fresh `neko-prod` Firebase project.
4. Generate a new upload keystore outside any repo:
   ```bash
   keytool -genkeypair -v -storetype PKCS12 -keystore neko-upload.p12 \
     -alias upload -keyalg RSA -keysize 4096 -validity 9125
   ```
   Store base64-encoded keystore + passwords solely in GitHub Actions Secrets / GCP Secret Manager; enroll in **Play App Signing**.
5. *(Optional if repo stays public; coordinate with all collaborators)* Rewrite history with `git filter-repo`:
   ```bash
   git clone --mirror https://github.com/dhruvin-sarkar/Neko.git neko-mirror.git
   cd neko-mirror.git
   git filter-repo --invert-paths \
     --path ".env (for the judges)" \
     --path "release-key.jks" \
     --path-glob "Documentation/readmeAssets/*.gif"
   git push --force --all && git push --force --tags
   ```
   Then contact GitHub Support to garbage-collect cached unreachable commits/PR views, and delete/re-clone all developer forks.
6. Harden `.gitignore` immediately:
   ```gitignore
   .env*
   !.env.example
   *.jks
   *.keystore
   *.p12
   key.properties
   android/app/google-services.json
   .vscode/
   ```
7. Add pre-commit + CI `gitleaks` scanning (see `06_FLUTTER_QUALITY_AND_SCALE.md` CI YAML).

---

## 3. Declared vs. Late-2026 Target Toolchain Matrix

| Layer | Repo Current (`89928f86`) | Source | Late-2026 Production Target `[VERIFIED via search_web]` | Gap / Risk |
|---|---|---|---|---|
| Dart SDK | `^3.11.0` (`>=3.11.0 <4.0.0`) | `pubspec.yaml:8`, `pubspec.lock:1609` | **3.14.x** (stable) | 3 minor behind |
| Flutter SDK | `>=3.38.4` | `pubspec.lock:1610` | **3.50.x** (stable) | 16 KB page support + Android 16 predictive back |
| AGP | `8.11.1` | `android/settings.gradle.kts:23` | **8.11.x / 9.x** (verify w/ Flutter 3.50) | Must support 16 KB ELF packaging (`>=8.6.0` OK) |
| Kotlin Plugin | `2.2.20` | `android/settings.gradle.kts:24` | **2.2.x / 2.3.x** | Forced `kotlin-stdlib:2.2.20` (`app/build.gradle.kts:71`) |
| Gradle Wrapper | `8.13-bin.zip` (no SHA-256!) | `gradle-wrapper.properties:3` | Pin **`distributionSha256Sum`** + Gradle 8.13+/9.x | Unverified wrapper zip download |
| Java / JVM | `JavaVersion.VERSION_17` | `app/build.gradle.kts:15-20` | **JDK 17** (or 21 w/ Gradle 9) | Local host has **JDK 8 & JDK 25** (mismatch!) |
| Android NDK | `rive.ndk.version=28.2.13676358` (stale!) | `android/gradle.properties:17` | **NDK r28+** explicitly (only if native plugins need it; remove `rive.` prefix & `suppressMinSdkVersionError`) | Mandatory for 16 KB page alignment (`Feb 1, 2027` hard update block `[VERIFIED via search_web]`) |
| `compileSdk` / `targetSdk` | Floating (`flutter.*Version`) | `app/build.gradle.kts:11,32` | **Pin `compileSdk = 36`, `targetSdk = 36`** | Google Play **requires API 36 (Android 16)** since Aug 31, 2026 |
| `minSdk` | `maxOf(24, flutter.minSdkVersion)` | `app/build.gradle.kts:31` | **`24`** (or `26` to drop legacy notification/keystore/adaptive-icon branches!) | Stale comment references removed `live_activities` |
| `applicationId` | `com.example.neko` | `app/build.gradle.kts:10,25` | Real reverse-domain (e.g., `app.neko.companion`) | Hard Play Store upload rejection |
| Release signing | `signingConfigs.getByName("debug")` | `app/build.gradle.kts:44` | Play App Signing + external upload keystore via env vars / CI | Hard Play Store rejection + sideload hijack |
| Google Services | `4.5.0` | `android/build.gradle.kts:2` | Keep current; supply `google-services.json` per flavor (`dev`/`staging`/`prod`) via CI secret | Clean checkout fails to build without it |
| Native extras | `firebase-messaging:23.4.1`, `play-services-auth:21.0.0`, `kotlinx-coroutines-play-services:1.7.3` | `app/build.gradle.kts:57-81` | **Remove all 3** (legacy/unused; upgrade Firebase BoM + `google_sign_in 7` Credential Manager!) | Conflicts + stale pins |
| Backend / Functions | **NONE** | `git ls-files` | **Cloud Functions Gen 2 / Cloud Run** (Node 22 TS + Zod) | Blocks AI safety, quotas, account deletion |
| CI/CD | **NONE** | `git ls-files` | **GitHub Actions** (lint, test, secrets, 16 KB check, signed AAB) | Zero automated gates |

---

## 4. Deep Static Baseline Metrics (Measured Across Entire Repo)

Run via read-only Python analyzer (`deep_scan.py`) on `HEAD 89928f86` `[VERIFIED]`:

| Metric | Dart (`lib/`, 131 files, 21,987L) | Kotlin (`android/`, 7 files, 1,232L) | Risk Signal |
|---|---:|---:|---|
| Null assertions (`!` / `!!`) | **40** (17 files) | 0 | 14 inside `notch_pill.dart` alone! |
| Broad `catch` (`on Object` / `Exception`) | **56** (21 files) | **19** (2 files) | High risk of masking real crashes |
| Silent `.catchError((_) {})` | **1** (`notch_pill.dart:869`) | — | Leaves overlay blocking status bar |
| `unsafe_cast` (`as String/Map/List`) | **34** (11 files) | — | Crashes on malformed JSON/prefs |
| `Future<void>.delayed` / `scheduleMicrotask` | **23** (11 files) | — | Blind sleep races (`700ms`, `450ms`, `900ms`, polling loops!) |
| `Timer.periodic` / `Timer` | **6 / 8** | — | 13 timers inside `notch_pill.dart`! |
| `unawaited(...)` | **126** (27 files) | — | Unhandled rejections unless explicitly caught |
| `readAsBytes()` | **3** (`chat_service`, `document_repository`, `onboarding_repository`) | — | Unbounded heap OOM reads |
| `launchUrl` / `ACTION_VIEW` | **3** (`notch_pill`, `chat_message_bubble`, `hey_neko_page`) | **1** (`NotchBridge.kt:145`) | Zero `https://` scheme validation |
| `BackdropFilter` / `ImageFiltered.blur` | **6** (2 files) | — | Full-screen GPU jank in transitions |
| `MediaQuery.disableAnimationsOf` | **33** (19 files) | — | Good partial adoption; missed in `neko_loader`, `neko_dialog`, `pressable` |
| `Semantics(` / `semanticLabel:` | **25** (22 files) | — | **0** inside `notch_pill.dart` (2,468L)! |
| `MediaQuery.textScalerOf` | **3** (1 file: `notch_pill.dart`!) | — | Never tested at `2.0x` font scale app-wide |
| `autofillHints` / `AutofillGroup` | **0** | — | Breaks password managers & Credential Manager |
| `PopScope` / `WillPopScope` | **1** (`onboarding_flow_view.dart`) | — | Missing Android 16 predictive-back review |
| `print` / `debugPrint` | **0** | — | Good — uses `AppLogger` (though `PrettyPrinter` active in release!) |
| `TODO` / `FIXME` / `HACK` / `// ignore:` | **0 / 0** | **0** | Clean comment hygiene (note Kotlin `TODO` is in Gradle `app/build.gradle.kts:24`) |
| Cross-layer / cross-feature relative imports | **68** (out of 458 `..` imports) | — | Heavy architectural coupling (see `01_ARCHITECTURE_AND_DATAFLOW.md`) |
| Kotlin sync `.commit()` | — | **3** (`NotchBridge:229`, `NotchPreferencesCompat:29,37`) | ANR risk on main/binder thread |
| Kotlin raw `Thread { }` | — | **1** (`NekoNotificationListenerService:422`) | Unbounded thread spawn + OOM |
| Kotlin `startForeground(Service)?` | — | **7** (5 files) | Uncaught `ForegroundServiceStartNotAllowedException` |
| Kotlin `DisplayCutout` / `KeyguardManager` | — | **0 / 0** | Root cause of cutout & lockscreen leaks! |

### Pure-Dart Runtime Fuzz Harness Results (`dart run fuzz_logic.dart`, Dart 3.12.2) `[VERIFIED AT RUNTIME]`
Because `dart 3.12.2` IS installed locally, we executed verbatim copies of pure-Dart logic in an external scratch harness (never modifying `./Neko`) and **proved at runtime**:
- `CalorieCalculator.dailyTarget(double.nan, 'indoor')` → **THROWS `UnsupportedError: Infinity or NaN toInt`**
- `CalorieCalculator.dailyTarget(double.infinity, 'indoor')` → **THROWS `UnsupportedError: Infinity or NaN toInt`**
- `Validators.email('user@mail.sub.co.uk')` → **REJECTED** (breaks university/corporate/UK/AU/JP emails!)
- `Validators.email('a..b@example.com')` & `email('a.@example.com')` & 266-char email → **ACCEPTED**
- `Validators.password('        ')` & 5,000-char password → **ACCEPTED**
- `Validators.catName('Mittens\u202Ecat')` (RTL override) & `'Line1\nLine2'` & `'A\u0000B'` → **ACCEPTED**
- `SafetyVerdict.parse('SAFE: Actually this is an Easter lily, fatal to cats.')` → **`SAFE`**
- `WakeWordController.matchesWake('pass the naco cheese')` / `'I threw hay neck high'` / `'a neco arc meme'` → **`true`**
- `isSearchQuery('stop vomiting')` / `'laptop charger chewed by cat'` / `'findings from my vet report'` / `'i cannot find my cat'` → **`true`**
- `NotchActivity.fromJson` (`double.nan.toInt()`) → **THROWS `UnsupportedError`**
- `NotchCommand.tryParse` (`{'removeType': 123}`) → **THROWS `_TypeError`**

*(Full vector tables appear in `04_AUTH_AND_SECURITY.md`, `05_AI_PIPELINE_AND_ECONOMICS.md`, and `09_TEST_STRATEGY_AND_VERIFICATION_MATRIX.md`.)*

---

## 5. Local Audit Environment & Why Flutter/Gradle Could Not Run

| Tool | Status | Details |
|---|---|---|
| `git` | Available | `git version 2.53.0.windows.1` `[VERIFIED]` |
| `dart` | Available | `Dart SDK version: 3.12.2 (stable)` (`C:\tools\dart-sdk\bin\dart.exe`) `[VERIFIED]` |
| `flutter` | **ABSENT** | `C:\flutter\bin` in `PATH`, but `Test-Path C:\flutter` is `False` `[VERIFIED]` |
| Android SDK | **ABSENT** | `ANDROID_HOME` / `ANDROID_SDK_ROOT` unset; `%LOCALAPPDATA%\Android\Sdk` missing `[VERIFIED]` |
| Java | **MISMATCH** | `PATH` = OpenJDK `1.8.0_472`; `JAVA_HOME` = `jdk-25.0.2.10-hotspot` (repo expects JDK **17**) `[VERIFIED]` |
| Gradle cache | Partial | `gradle-9.3.0-bin` cached; repo requests `8.13-bin` `[VERIFIED]` |
| `python` / `node` / `pnpm` / `gh` | Available | Used for deep static scanning & cross-layer checks `[VERIFIED]` |
| `gitleaks` / `trufflehog` / `osv-scanner` / `semgrep` | Absent | Install in CI + dev workstations (`WS-6`) `[VERIFIED]` |

### Clean-Checkout Build Blockers (Even on a Machine WITH Flutter + Android SDK)
1. `android/app/build.gradle.kts:4` applies `com.google.gms.google-services` → hard-fails without `android/app/google-services.json` (gitignored, no documented dev/mock setup).
2. `android/settings.gradle.kts:5-8` throws if `android/local.properties` lacks `flutter.sdk` (generated by `flutter pub get`).
3. Missing `.env` means `AppEnv.*` resolves to empty strings (app boots to broken Firebase config / blank AI key error!).
4. Missing `CONTRIBUTING.md` / `bootstrap.ps1` / flavor separation (`dev` vs `staging` vs `prod`).

### Baseline Verification Outcomes
- `flutter pub get` / `flutter analyze` / `gradlew lint` / debug APK build: **`[CANNOT RUN — ENV BLOCKER]`** — must be executed FIRST by the Claude engineering agent in an environment with Flutter 3.50+, Android SDK API 36, NDK r28+, and JDK 17 (exact commands in `09_TEST_STRATEGY_AND_VERIFICATION_MATRIX.md`).
- **Repository Cleanliness:** Verified `git status --porcelain` = **0 lines** throughout Phase 0 → Phase 4. `[VERIFIED]`
