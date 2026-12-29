# 04 — Authentication, Authorization, STRIDE Threat Model & Security Audit

**Verdict:** **REFACTOR + CRITICAL SECRET ROTATION** — Rotate leaked secrets & signing keystore immediately, move AI/Search keys behind an authenticated server gateway, upgrade to `firebase_auth 7.x` + `google_sign_in 7.x` (Credential Manager), enforce Firebase App Check (Play Integrity), implement mandatory **in-app + web account deletion**, and isolate sessions completely via `SessionTeardownService`.  
**Primary Files:** Git history (`f90bb074`, `cdd41072`), `app_env.dart`, `firebase_options.dart`, `firestore.rules`, `AndroidManifest.xml`, `network_security_config.xml`, `data_extraction_rules.xml`, `android/app/build.gradle.kts`, `auth_repository.dart`, `auth_provider.dart`, `login_screen.dart`, `register_screen.dart`, `local_storage_service.dart`, `NotchBridge.kt`, `NekoNotificationListenerService.kt`, `chat_message_bubble.dart`, `hey_neko_page.dart`, `search_service.dart`, `validators.dart`, `logger.dart`.

---

## 1. Complete Findings Table (`SEC-01`..`SEC-17`, `AUTH-01`..`AUTH-11`)

### A. Secrets, Signing & Supply Chain

| ID | Sev | Location | Finding & Failure Mode | Verdict |
|---|---|---|---|---|
| SEC-01 | **P0** | Git `f90bb074` → `89928f86` (`.env (for the judges)`) | **Live API keys permanently in git history:** `FIREBASE_API_KEY` (`AIza...lFxs`, len=39), `HACKCLUB_API_KEY` (`sk-hc-v...a056`, len=73), `SEARCH_API_KEY` (`sk-hcs-...ce5b`, len=74), and project/app IDs (`neko...3b1c`). Deleting in `HEAD` leaves blobs forever in history/forks/caches. `[VERIFIED]` | **Rotate + Purge History** |
| SEC-02 | **P0** | Git `cdd41072` → `163aa541` (`release-key.jks`, 2,245 B) | **Android signing keystore permanently in git history.** Offline GPU dictionary cracking (`hashcat -m 15500`). Never reuse for Play Store! Generate fresh 4096-bit RSA PKCS12 upload key + enroll in Play App Signing. `[VERIFIED]` | **Replace Keystore + Purge** |
| SEC-03 | **P0** | `app_env.dart:58-90`, `chat_service.dart:88, 170`, `search_service.dart:83, 108-113` | **AI & Search bearer keys compiled into client APK.** `--dart-define-from-file` offers ZERO secrecy — strings in `libapp.so` are extracted in seconds via `strings`, `blutter`, `ghidra`, or `mitmproxy`/Frida. `[VERIFIED]` | **Full Rewrite** (backend proxy) |
| SEC-04 | **P0** | `android/app/build.gradle.kts:44` | **Release build is debug-signed** (`signingConfigs.getByName("debug")`). Enables sideload malicious-update hijacks & hard-rejected by Play Store. `[VERIFIED]` | **Refactor** |
| SEC-05 | **P1** | `android/app/build.gradle.kts:10, 25` | **`applicationId` / `namespace` = `com.example.neko`.** Play Store rejects `com.example.*`. `[VERIFIED]` | **Refactor** |
| SEC-06 | **P1** | Project-wide (absent) | **Zero Firebase App Check / Play Integrity / API rate limiting.** Exposed Firebase project ID enables direct REST Auth/Firestore spam & billing exhaustion. `[VERIFIED]` | **Implement** |
| SEC-07 | **P2** | `android/gradle/wrapper/gradle-wrapper.properties`, `android/build.gradle.kts` | **No Gradle dependency verification (`verification-metadata.xml`) or `distributionSha256Sum`.** `Neko Issue Fixes.md:155` wrongly claims portable verification is impossible for Flutter (only locking `io.flutter:*` fails; pinning Maven 3rd-party artifacts works). `[VERIFIED]` | **Refactor** |

### B. Authentication Lifecycle & Account Isolation

| ID | Sev | Location | Finding & Failure Mode | Verdict |
|---|---|---|---|---|
| AUTH-01 | **P0** | `auth_repository.dart`, `settings_screen.dart` | **No account deletion (in-app OR web URL).** Violates mandatory Google Play policy `[VERIFIED via search_web]`. Must re-authenticate (`requires-recent-login`), delete Auth + Firestore tree + Storage server-side, and wipe local vault. `[VERIFIED]` | **Implement** |
| AUTH-02 | **P0** | `auth_provider.dart:90-103` | **Incomplete sign-out cleanup leaks data across accounts.** Only calls `repository.signOut()` + `clearChatHistoryFor()`. **Leaks 8 surfaces:** (1) Hive `neko_media` + unencrypted vet docs/photos, (2) Firestore offline cache (`clearPersistence()`), (3) `NotchController` feeding timer + `notch_restore` + `notch_pending` + overlay cards, (4) `OnboardingPersistence` draft/flags, (5) `TourPersistence` flag + `HomeTour._handledUid`, (6) `notch_pill.dart` `_lastArtKey`/`_lastArtBytes`, (7) `hey_neko_wake_enabled` if signed out headlessly, (8) race where `authStateChanges -> null` fires before cleanup completes! `[VERIFIED]` | **Refactor** (`SessionTeardownService`) |
| AUTH-03 | **P1** | `auth_repository.dart:226-259` | **Catch-all `_runAuth()` hack swallows all non-`FirebaseAuthException` errors.** Workaround for `firebase_auth 4.x` `PigeonUserDetails` bug masks timeouts, programming bugs, and stale sessions. Upgrade to `firebase_auth 7.x` and delete `_runAuth()`. `[VERIFIED]` | **Upgrade & Refactor** |
| AUTH-04 | **P1** | `auth_repository.dart:270-291` | **Silent `_ensureUserDocument()` failure** leaves orphaned Auth accounts with no `users/{uid}` Firestore doc. Use Cloud Function `onCreate` trigger or retry queue. `[VERIFIED]` | **Refactor** |
| AUTH-05 | **P1** | `auth_repository.dart:312-320`, `login_screen.dart:56-68` | **Residual email enumeration + fake password-reset success.** `login_screen.dart:64-67` does NOT `await resetPassword()` and shows `"a reset link is on its way"` even offline or rate-limited! Also verify Firebase **Email Enumeration Protection** is enabled in Console `[NEEDS RUNTIME TEST]`. `[VERIFIED]` | **Patch** |
| AUTH-06 | **P1** | `auth_repository.dart:114-147` | **Legacy `google_sign_in 6.3.0` + redundant `signOut()` before sign-in** + missing `account-exists-with-different-credential` linking flow. Migrate to `google_sign_in 7.x` / Credential Manager. `[VERIFIED]` | **Upgrade & Refactor** |
| AUTH-07 | **P1** | `auth_repository.dart` (missing) | **No email verification, no MFA / step-up auth, no session revocation handling.** Credential stuffing exposes vet records & health chats immediately. `[VERIFIED]` | **Refactor** |
| AUTH-08 | **P1** | `firebase_providers.dart:30-36` | **`currentUserProvider` throws synchronously during `AsyncLoading`.** Should fall back cleanly or return nullable/async. `[VERIFIED]` | **Patch** |
| AUTH-09 | **P2** | `validators.dart:6, 15-20, 38-42` | **Runtime-verified validation bugs `[VERIFIED AT RUNTIME]`:** rejects valid subdomain/UK/IDN emails (`user@mail.sub.co.uk`, `bücher@example.de`), accepts `a..b@example.com`, `.a@example.com`, `a.@example.com`, 266-char emails, 8-space/5000-char/null-byte passwords, and `catName` containing RTL override `\u202E`, `\n`, `\u0000`! Counts UTF-16 units instead of `characters.length` (26 cat emojis rejected). `[VERIFIED]` | **Patch** |
| AUTH-10 | **P2** | `neko_text_field.dart`, `login_screen.dart`, `register_screen.dart` | **0 `autofillHints` / `AutofillGroup` occurrences app-wide** — breaks password managers & Credential Manager. Also validates eagerly before blur (shows green checkmark on `"x"` for sign-in password!). `[VERIFIED]` | **Patch** |
| **AUTH-11** | **P2** | `auth_repository.dart:307` | **NEW: `_displayNameFromEmail` leaks email prefix & splits UTF-16 surrogate pairs** (`local[0].toUpperCase() + local.substring(1)`). Use neutral default `'Friend'` or ask during onboarding instead of publishing email local-parts! `[VERIFIED]` | **Patch** |

### C. Transport, Manifest, Injection & Privacy Security

| ID | Sev | Location | Finding & Failure Mode | Verdict |
|---|---|---|---|---|
| SEC-08 | **P1** | `NotchBridge.kt:139-147`, `chat_message_bubble.dart:110`, `hey_neko_page.dart:347`, `search_service.dart:148-158` | **Unvalidated external URL launching across 4 call sites.** Accepts `javascript:`, `content:`, `file:`, `tel:`, `sms:`, `intent://`, arbitrary deep links from AI/search output. Enforce single `SafeUrlLauncher` allowing ONLY `https://` with non-empty host. `[VERIFIED]` | **Patch** |
| SEC-09 | **P1** | `local_storage_service.dart:15, 19, 88, 129` | **Unencrypted sensitive vet records/passports/chats at rest.** Replace with per-UID Drift + `sqlite3mc` + Android Keystore/Tink keys (`flutter_secure_storage` 10+, NOT deprecated `EncryptedSharedPreferences`). `[VERIFIED]` | **Refactor** |
| SEC-10 | **P1** | `NekoNotificationListenerService.kt:422-437` | **SSRF / redirect / decompression-bomb album-art fetch.** Follows redirects, no private/loopback IP block, no `Content-Type: image/*`, no byte cap, no `inJustDecodeBounds` (see `NOTCH-36`). `[VERIFIED]` | **Refactor** |
| SEC-11 | **P1** | `file_picker_service.dart:28-36`, `document_repository.dart:47-55, 84-88`, `documents_section.dart:54` | **File-extension spoofing & unvalidated `OpenFilex.open()`.** No magic-byte MIME verification, no 10 MB size cap, un-allowlisted extension copy. `[VERIFIED]` | **Patch** |
| SEC-12 | **P2** | `chat_service.dart:309-316`, `image_picker_service.dart` | **Potential EXIF GPS/device metadata leakage to AI provider.** Re-encode all picked images to clean JPEG/WebP (max 1280px, EXIF stripped) before upload & delete temp files in `finally`. `[VERIFIED / NEEDS RUNTIME TEST]` | **Patch** |
| SEC-13 | **P2** | `AndroidManifest.xml` | **Exported component audit:** `MainActivity` (`exported="true"`, `taskAffinity=""` StrandHogg mitigation — good!). `OverlayService`, `NotchBootService`, `NLS` (permission-guarded), `HeyNekoListenerService`, `BootReceiver` all `exported="false"`. Missing `android:enableOnBackInvokedCallback="true"` for API 36 predictive back. `[VERIFIED]` | **Patch** |
| SEC-14 | **P2** | `search_service.dart:166` | **Naive regex HTML stripper** leaves `&quot;`, `&#39;`, `&lt;`, `&gt;` raw (safe in `Text`, never pass to WebView/HTML). `[VERIFIED]` | **Patch** |
| SEC-15 | **P2** | `logger.dart:15-22`, `auth_repository.dart:329`, `chat_service.dart:102` | **Release logging leaks.** `PrettyPrinter` emits ANSI output + raw `$e` (potentially containing emails, URLs, tokens) and developer env-var names (`HACKCLUB_API_KEY`) to `logcat`. Scrub PII & route errors to Crashlytics breadcrumbs. `[VERIFIED]` | **Refactor** |
| SEC-16 | **P3** | `data_extraction_rules.xml`, `network_security_config.xml` | **PASS/Keep:** `cleartextTrafficPermitted="false"`, system trust store only, all backup/D2D excluded. Confirm Play Data Safety reflects zero backup. `[VERIFIED]` | **Keep** |
| **SEC-17** | **P1** | `search_service.dart:117` | **NEW: Host-header spoofing via `_baseUrl.contains('brave')`.** Any URL containing `"brave"` in path/query/subdomain (e.g., `https://evil.example.com/brave`) causes `X-Subscription-Token` to be sent to that host! Compare exact `Uri.parse(_baseUrl).host == 'api.search.brave.com'`. *(Eliminated if search moves server-side.)* `[VERIFIED]` | **Patch** |

---

## 2. STRIDE Threat Model (All Trust Boundaries)

| Trust Boundary | S (Spoofing) | T (Tampering) | R (Repudiation) | I (Info Disclosure) | D (DoS / Billing) | E (Elevation) |
|---|---|---|---|---|---|---|
| **APK / Client → External AI** | Cloned APK steals `HACKCLUB_API_KEY` (`SEC-03`) → **App Check + Server Gateway** | Modified prompt bypasses `SAFE:` check (`AI-16`) → **Server schema + toxin DB** | No request ID / audit log → **Trace IDs in Cloud Logging** | EXIF GPS leaked (`SEC-12`) → **Strip EXIF** | Quota theft **\$50k/day** (`AI-05`) → **Per-UID quota + global kill-switch** | Free user hits paid tier → **Server-verified entitlements** |
| **Client → Firebase Auth/Firestore** | Credential stuffing (`AUTH-07`) → **MFA + rate limit** | Client writes junk/negative docs (`DB-03`) → **Strict `firestore.rules`** | No account-delete audit → **Server event log** | Email enum (`AUTH-05`) → **Enable Console EEP** | Bot signups / 100k doc writes → **App Check + rules + alerts** | Client edits `catCount`/roles → **Rules deny + Functions** |
| **OS Notifications → NLS → Overlay** | Spoofed notif payload | Malformed JSON crashes Dart (`NOTCH-27`) → **Strict schema** | — | OTPs/DMs on lockscreen (`NOTCH-15`) → **`isKeyguardLocked` gate** | 10k×10k PNG OOMs NLS (`NOTCH-36`) → **2-pass decode + 2 MB cap** | `ACTION_VIEW` opens `intent://` / `file://` (`SEC-08`) → **HTTPS allowlist** |
| **On-Device Storage (Shared Device)** | — | Corrupt 1 chat wipes all (`DB-12`) → **Drift SQLite** | — | User B reads User A's vet docs (`DB-01`, `AUTH-02`) → **UID-scoped `sqlite3mc` + teardown** | 500 MB file OOMs RAM (`DB-04`) → **10 MB streaming cap** | Symlink escape in `_isInsideRoot` (`DB-19`) → **`resolveSymbolicLinksSync`** |
| **Git Repo & CI Supply Chain** | Leaked `release-key.jks` (`SEC-02`) → **Rotate + Play App Signing** | Unpinned Gradle wrapper (`SEC-07`) → **`distributionSha256Sum`** | Unsigned local releases (`OBS-04`) → **CI-only signed AAB** | `.env (for the judges)` (`SEC-01`) → **Rotate + `gitleaks` CI** | — | Debug-signed APK hijacked (`SEC-04`) → **Real upload key** |

---

## 3. OWASP MASVS v2 (2026) Compliance Scorecard

| Category | Current Status | Blocking Gaps |
|---|---|---|
| **MASVS-STORAGE** | **FAIL** | Unencrypted Hive, plaintext `SharedPreferences` chats/notifs, no UID scoping, un-stripped EXIF (`DB-01/02`, `SEC-09/12`). *(Pass: `allowBackup="false"`, `data_extraction_rules.xml`.)* |
| **MASVS-CRYPTO** | **FAIL** | No local DB encryption; leaked JKS signing key (`SEC-02`). |
| **MASVS-AUTH** | **FAIL** | Legacy `google_sign_in 6.3`, no email verification/MFA, incomplete logout, no account deletion (`AUTH-01..07`). |
| **MASVS-NETWORK** | **PARTIAL** | *(Pass: `cleartextTrafficPermitted="false"`, system trust store.)* Fails: SSRF/redirect art loader (`SEC-10`), `brave` substring check (`SEC-17`), no request timeouts (`AI-06`). |
| **MASVS-PLATFORM** | **FAIL** | Unvalidated `ACTION_VIEW`/`launchUrl` (`SEC-08`), `overlay`/`NLS` lockscreen leakage (`NOTCH-15`), `BootReceiver` Direct Boot (`NOTCH-12`), `SYSTEM_ALERT_WINDOW` abuse risk. |
| **MASVS-CODE** | **FAIL** | Release debug-signed (`SEC-04`), 34 unsafe casts, 40 `!`, extension-only file check (`SEC-11`), zero Gradle checksums (`SEC-07`). *(Pass: `isMinifyEnabled = true`, `isShrinkResources = true`!)* |
| **MASVS-RESILIENCE** | **FAIL** | No App Check / Play Integrity (`SEC-06`), client-compiled API keys (`SEC-03`), no `--obfuscate --split-debug-info` CI enforcement (`OBS-04`). |
| **MASVS-PRIVACY** | **FAIL** | Continuous cloud STT claimed as "on-device" (`AI-04`), temp camera photos never deleted (`AI-17`), missing Privacy Policy/Terms/account deletion (`AUTH-01`, `OBS-07`). |

---

## 4. Target Implementation Specs

### A. Centralized `SessionTeardownService` (Fixes `AUTH-02`)
**Rule:** Capture `uid` *before* calling `FirebaseAuth.signOut()`, cancel active streams/controllers via generation token, wipe ALL 8 stores cleanly, and block route transition to `/welcome` until teardown completes (or surfaces safe retry + clears UI anyway):

```dart
class SessionTeardownService {
  SessionTeardownService(this._deps);
  final TeardownDeps _deps;

  Future<void> signOut({required String uid, bool wipeLocalVault = true}) async {
    // 1. Invalidate in-flight AI streams, Firestore listeners, and tour runner
    _deps.sessionEpoch.bump();
    await _deps.voice.stopAndClear();
    await _deps.aiClient.cancelAll();
    _deps.tourRunner.forceCancel();

    // 2. Tear down native overlay & clear persisted notch restore/pending/art cache
    await _deps.notch.clearAndDisableForAccount(uid);

    // 3. Sign out Firebase Auth + Google Credential Manager (ignore network glitches)
    await _deps.authRepo.signOut();

    // 4. Close & (if requested or on account deletion) wipe per-UID encrypted DB & files
    await _deps.userVault.close(uid);
    if (wipeLocalVault) {
      await _deps.userVault.deleteVault(uid);
    }

    // 5. Clear Firestore local offline cache (prevents User B reading User A offline!)
    try {
      await _deps.firestore.terminate();
      await _deps.firestore.clearPersistence();
    } catch (e) {
      // Log non-fatal — recreate client instance cleanly on next login
    }

    // 6. Clear per-UID SharedPreferences flags (onboarding draft, tour flag, wake pref)
    await _deps.prefs.clearForUid(uid);

    // 7. Reset in-memory Riverpod providers & Crashlytics user ID
    _deps.crashlytics.setUserIdentifier('');
    _deps.invalidateAccountProviders();
  }
}
```
*(UX Fix: Update Settings `"Sign out?"` dialog copy accurately: if chats are device-only, warn explicitly `"Signing out removes unsynced chats from this device"`, OR keep encrypted per-UID vault on device during voluntary sign-out and wipe completely on **Delete Account** or explicit `"Remove data from this device"` toggle!)*

### B. Mandatory Account Deletion Flow (`AUTH-01`, Play Store Policy)
1. **In-App Path:** `Settings → Account → Delete Account` → clear warning listing deleted items (Auth profile, cats, cloud data, local vet docs & chats) → **Re-authenticate** (`reauthenticateWithCredential` via password or Google Credential Manager — handles `requires-recent-login`) → call HTTPS Cloud Function `deleteAccount` (`POST /v1/account/delete` w/ ID Token + App Check).
2. **Server-Side Cloud Function:** Uses Admin SDK `firestore.recursiveDelete(doc('users/' + uid))`, deletes Storage prefix `users/${uid}/`, deletes user quota docs, revokes refresh tokens (`admin.auth().revokeRefreshTokens(uid)`), deletes Auth user (`admin.auth().deleteUser(uid)`), writes anonymized audit receipt (`sha256(uid)` + timestamp). **Idempotent!** (Safe to retry if partially failed.)
3. **Client Finalization:** Calls `SessionTeardownService.signOut(uid: uid, wipeLocalVault: true)`, routes to `/welcome` with confirmation toast.
4. **Hosted Web URL (Mandatory in Play Console Data Safety):** Deploy `https://neko.app/delete-account` allowing users who uninstalled the app to sign in via Firebase Web Auth (or email-verified ticket) and trigger the exact same Cloud Function!

### C. Shared `SafeUrlLauncher` (Dart + Kotlin — Fixes `SEC-08`)
```dart
bool isSafeHttpsUrl(String raw) {
  final Uri? uri = Uri.tryParse(raw.trim());
  return uri != null &&
      uri.scheme == 'https' &&
      uri.host.isNotEmpty &&
      uri.userInfo.isEmpty && // blocks https://google.com@evil.com phishing!
      uri.host.contains('.');
}
```
Mirror the exact same check in Kotlin (`uri.scheme.equals("https", true) && !uri.host.isNullOrBlank() && uri.userInfo.isNullOrEmpty()`) before `Intent(ACTION_VIEW, uri)`.

### D. Runtime-Verified `Validators` Attack Vectors (`dart run fuzz_logic.dart` `[VERIFIED AT RUNTIME]`)

| Input | Current Output | Required Target Output |
|---|---|---|
| `email("user@mail.sub.co.uk")` | REJECTED (`Enter a valid email address`) | **VALID** |
| `email("user@sub.example.com")` | REJECTED | **VALID** |
| `email("bücher@example.de")` | REJECTED | **VALID** (or let Firebase validate; check basic `@`, domain dot, `len <= 254`!) |
| `email("a..b@example.com")` | **VALID** (bug) | REJECTED |
| `email(".a@example.com")` / `"a.@example.com"` | **VALID** (bug) | REJECTED |
| `email("user@example.com" + "a"*250)` (266 chars) | **VALID** (bug) | REJECTED (`>254` RFC 5321!) |
| `password("        ")` (8 spaces) | **VALID** (bug) | REJECTED (require non-whitespace!) |
| `password("x" * 5000)` | **VALID** (bug) | REJECTED (`maxLength: 128` — DoS/bcrypt/PBKDF2 safety!) |
| `catName("Mittens\u202Ecat")` (RTL bidi spoof) | **VALID** (bug) | REJECTED / stripped |
| `catName("Line1\nLine2")` (prompt-injection newline) | **VALID** (bug) | REJECTED / stripped |
| `catName("A\u0000B")` (null byte) | **VALID** (bug) | REJECTED / stripped |
| `catName("🐱" * 26)` (26 graphemes, 52 UTF-16) | REJECTED (bug) | **VALID** (`value.trim().characters.length <= 50`!) |

*(Exact `google_sign_in 7` Credential Manager & App Check wiring + test cases: see `09_TEST_STRATEGY_AND_VERIFICATION_MATRIX.md` §`TC-SEC-*`, `TC-AUTH-*`.)*
