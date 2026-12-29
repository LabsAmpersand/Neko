# 03 — Database, Schema, State, Encryption & Sync Audit

**Verdict:** **REFACTOR CLOUD + FULL REWRITE LOCAL** — Keep **Cloud Firestore** (hardened with strict `firestore.rules`, App Check, deterministic IDs, and pagination), **replace abandoned Hive 2.2.3 AND `SharedPreferences` chat JSON** with **per-UID encrypted Drift SQLite (`sqlite3mc` via `sqlite3` Dart build hooks)**, and decide explicitly whether vet docs/photos sync to **Firebase Storage / Cloudflare R2** or remain encrypted device-only.  
**Primary Files:** `firestore.rules`, `cat_profile.dart`, `cat_document.dart`, `onboarding_draft.dart`, `onboarding_repository.dart`, `onboarding_persistence.dart`, `onboarding_status_provider.dart`, `profile_repository.dart`, `profile_provider.dart`, `document_repository.dart`, `local_storage_service.dart`, `chat_history_provider.dart`, `chat_conversation.dart`, `tour_persistence.dart`, `timestamp_converter.dart`, `calorie_calculator.dart`, `auth_repository.dart`.

---

## 1. Current Data Store Inventory & Risk Classification

| Store | Path / Key | Contents | PII Class | Critical Defects `[VERIFIED]` |
|---|---|---|---|---|
| Cloud Firestore | `users/{uid}` | `displayName`, `email`, `createdAt`, `onboardingComplete`, `guidedTourComplete` | Medium PII | No `schemaVersion`, no `updatedAt`, no field validation in rules, dual-device overwrite race (`DB-18`). |
| Cloud Firestore | `users/{uid}/cats/{catId}` | `id`, `name`, `breed`, `ageMonths`, `weightKg`, `colorType`, `activityLevel`, `birthday`, `avatarPreset`, `dailyCalorieTarget`, `createdAt` | Low–Med | Static `ageMonths`, no `neutered`/`lifeStage`, no `photoUrl`, no `catCount` cap in rules, unbounded `snapshots()`. |
| Hive 2.2.3 (`neko_media`) | `pfp_{catId}`, `docs_{catId}` | Plaintext file paths & doc metadata list | **High (vet records)** | **Abandoned package**, **NOT UID-scoped**, unencrypted, race condition on concurrent saves! |
| Filesystem | `<appDocs>/neko/cats/<safeId>/...` | Unencrypted photos, vet passports, lab PDFs | **High (vet records/IDs)** | Not UID-scoped, collision-prone `_safeId`, 1 ms filename collision, non-atomic write, lost on uninstall! |
| `SharedPreferences` | `chat_history_v1_{uid}` | **Entire chat history in 1 JSON string!** | **High (health chats)** | Loaded whole into RAM on cold start; rewritten per msg; 1 bad entry wipes ALL; silently wiped on logout! |
| `SharedPreferences` | `onboarding_complete_{uid}`, `onboarding_draft_{uid}`, `home_tour_seen_{uid}` | Flags + draft JSON | Low–Med | Never cleared on logout/delete; `birthday` lacks TZ offset; no schema version. |
| `SharedPreferences` | `notch_enabled`, `notch_restore`, `notch_pending`, `flutter.flutter.*` | Toggle + **base64 album art** + **plaintext notif PII** | **High (OTPs/DMs)** | Double-prefix bloat, XML bloat on every playback tick, plaintext notif text! |
| `SharedPreferences` | `app_theme_palette`, `sound_*`, `hey_neko_wake_enabled` | Device prefs | Low | Keep tiny flags only; migrate wake flag reset to `SessionTeardownService`. |

---

## 2. Exhaustive Findings Table (`DB-01`..`DB-20` — 20 Actionable Tickets)

| ID | Sev | Location | Finding & Failure Mode | Verdict |
|---|---|---|---|---|
| DB-01 | **P0** | `local_storage_service.dart:19, 41, 88, 129`, `document_provider.dart:15-19` | **Un-namespaced local storage & missing logout/delete wipe.** Hive box `neko_media` and `<appDocs>/neko/cats/` are NOT scoped by `uid`. Switching accounts exposes User A's vet docs/photos to User B on shared devices and survives sign-out/account deletion unencrypted. `[VERIFIED]` | **Full Rewrite** |
| DB-02 | **P0** | `chat_history_provider.dart:15, 65, 91-96` | **All chats stuffed into 1 `SharedPreferences` JSON key.** Android parses entire `FlutterSharedPreferences.xml` into heap on cold start and atomically rewrites the whole XML on every message. 200+ chats = multi-MB XML → ANRs, cold-start stalls, OOMs. Silently wiped on sign-out despite `"You can always sign back in"` copy! `[VERIFIED]` | **Full Rewrite** |
| DB-03 | **P0** | `firestore.rules:9-12` | **Zero schema validation, type checks, field allowlists, or doc-count/size limits.** `allow read, write: if request.auth != null && request.auth.uid == userId;` lets any authenticated attacker write 1 MB junk blobs, negative weights, arbitrary extra keys, XSS strings, or 100,000 cat docs under their own UID — running up storage/egress bills and crashing their own client on unbounded `watchAll()`. `[VERIFIED]` | **Refactor** |
| DB-04 | **P0** | `local_storage_service.dart:123-147`, `document_repository.dart:47`, `onboarding_repository.dart:68`, `chat_service.dart:311` | **3 unbounded `readAsBytes()` OOMs + non-atomic Hive list writes.** Picking a 300–500 MB file/video crashes the Dart heap immediately (`OutOfMemoryError`). Concurrent `saveDocument()` calls race on read-modify-write of `docs_$catId`, silently losing uploaded vet records! `_safeName` lacks length cap (crashes ext4 255-byte filename limit). `[VERIFIED]` | **Full Rewrite** |
| DB-05 | **P1** | `onboarding_repository.dart:41-63` | **Non-idempotent onboarding commit creates duplicate cats.** `batch.commit().timeout(15s)` throws locally while Firestore's offline queue finishes at `t=18s`. Retry generates a NEW random `doc()` ID → **duplicate cat profile**. Fix: store deterministic UUIDv4/v7 `draftCatId` in `OnboardingDraft`. `[VERIFIED]` | **Patch** |
| DB-06 | **P1** | `profile_repository.dart:36` | **Unbounded `_catsRef.snapshots()` with no `.limit()`.** Combined with `onboardingCompleteProvider`, opens **2 concurrent listeners** on cold cache! Add `.limit(50)` + pagination cursor + single shared provider. `[VERIFIED]` | **Refactor** |
| DB-07 | **P1** | `onboarding_status_provider.dart:51-96`, `router.dart:179` | **Offline/error bounce sends returning users back to `/onboarding`.** Retries 4× (500ms apart) then returns `false`; `router.dart:179` coerces `AsyncError` via `valueOrNull ?? false` → **`false`**! Return tri-state (`complete` / `incomplete` / `unknownError`) and show retry screen on error. `[VERIFIED]` | **Patch** |
| DB-08 | **P1** | `profile_repository.dart:54-60` | **`removeWhere((_, v) => v == null)` makes optional fields undeletable.** Once `birthday` or `avatarPreset` is set, it can never be cleared (pass `FieldValue.delete()` explicitly). `[VERIFIED]` | **Patch** |
| DB-09 | **P1** | `timestamp_converter.dart:11-20`, `onboarding_draft.dart:17` | **Timezone / DST drift.** Local `DateTime` `2024-05-01 00:00` (UTC+4) converts to UTC `2024-04-30 20:00Z` → displays **April 30** in UTC/Americas! Store calendar dates (`birthday`) as `'YYYY-MM-DD'` strings; store instants (`createdAt`, `updatedAt`) strictly as UTC `Timestamp`. `[VERIFIED]` | **Refactor** |
| DB-10 | **P1** | `profile_repository.dart:72-73` | **No cascading delete & offline `delete()` hang.** No Cloud Function `recursiveDelete` for future subcollections/Storage; un-timed `delete()` waits indefinitely for server ack when offline. `[VERIFIED]` | **Refactor** |
| DB-11 | **P1** | `cat_profile.dart:17` | **Static `ageMonths` drifts stale.** Compute age dynamically from `birthday` (preferred) or `(ageMonthsRecorded, ageRecordedAt)`. `[VERIFIED]` | **Refactor** |
| DB-12 | **P2** | `chat_conversation.dart:37-54`, `chat_history_provider.dart:68-78` | **1 corrupt chat record wipes ALL history.** Unchecked `as String`/`as Map` throws inside load loop; catch returns `const []`, next `upsert()` permanently erases user's chats! `[VERIFIED]` | **Refactor** |
| DB-13 | **P2** | `auth_repository.dart:270-291` | **Redundant `get()` + `set()` on every login.** Hits Firestore with 1 read + 1 write just to refresh `displayName`/`email` already present on Auth token. `[VERIFIED]` | **Patch** |
| DB-14 | **P2** | `home_tour.dart:74` | **Redundant cold-cache `.get()`** on `users/{uid}` instead of reusing a single shared `userProfileProvider`. `[VERIFIED]` | **Refactor** |
| DB-15 | **P2** | `onboarding_persistence.dart:51-64`, `chat_history_provider.dart` | **Zero schema versioning / migration framework** across Firestore, Hive, and JSON blobs. `[VERIFIED]` | **Refactor** |
| DB-16 | **P2** | `calorie_calculator.dart:11-20` | **Runtime crash on `NaN`/`Infinity` + oversimplified formula `[VERIFIED AT RUNTIME]`.** `dailyTarget(NaN, 'indoor')` & `dailyTarget(Infinity, 'indoor')` throw `UnsupportedError`; `500 kg` returns `8,882 kcal`. Ignores neutered status (`1.2×` vs intact `1.4×`), kitten growth (`2.5× RER`), senior/weight-loss (`0.8–1.0×`), and lacks disclaimer! `[VERIFIED]` | **Patch** |
| DB-17 | **P3** | `cat_profile.dart:33-46`, `cat_document.dart:20-26` | **Silent type coercion** in `fromFirestore` / `fromLocal` hides schema regressions without logging. `[VERIFIED]` | **Patch** |
| **DB-18** | **P1** | `auth_repository.dart:283-294` | **NEW: Dual-device / concurrent first-login race.** Two simultaneous logins for a new account both read `!existing.exists`; the second `set()` overwrites `onboardingComplete: false` **resetting a user who already completed onboarding**! Fix with Firestore transaction or Cloud Function `onCreate`. `[VERIFIED]` | **Patch / Refactor** |
| **DB-19** | **P1** | `local_storage_service.dart:101-116, 177-180, 191-196` | **NEW: Path-safety gaps — symlink bypass, non-atomic write, colliding `clearCatData`.** (1) `getProfilePicturePath()` & `profilePicturePathSync()` omit `_isInsideRoot(path)`. (2) `_isInsideRoot()` uses `Uri.file().normalizePath()` which resolves `..` but **NOT symlinks** (`resolveSymbolicLinksSync()`). (3) `saveProfilePicture()` overwrites `profile.jpg` directly (crash mid-write = 0-byte corrupt image; use write-to-temp + `rename()`). (4) `_safeId` collapses `"?"` and `"!"` both to `"_"` — `clearCatData("?")` wipes cat `"!"`'s entire folder! `[VERIFIED]` | **Full Rewrite** |
| **DB-20** | **P2** | `local_storage_service.dart:134` | **NEW: Millisecond timestamp filename collision.** Two uploads within 1 ms sharing a display name generate identical `${ms}_$safe` and silently overwrite each other. Use UUIDv4/v7 prefix. `[VERIFIED]` | **Patch** |

---

## 3. Target Production `firestore.rules` (Drop-In Hardened Spec)

> Note: Remember Cloud Firestore charges 1 billable read per external `get()`/`exists()` inside security rules `[VERIFIED via search_web]`. Prefer **self-contained field/type/size checks** + server-side Cloud Functions for hard collection-count quotas (`catCount <= 25`) rather than calling `get()` on every cat write!

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    function isSignedIn() {
      return request.auth != null;
    }

    function isOwner(userId) {
      return isSignedIn() && request.auth.uid == userId;
    }

    function isNonEmptyStr(v, maxLen) {
      return v is string && v.size() >= 1 && v.size() <= maxLen;
    }

    function isIsoDateOrNull(v) {
      return v == null || (v is string && v.matches('^[0-9]{4}-[0-9]{2}-[0-9]{2}$'));
    }

    function validUserFields(d) {
      return d.keys().hasOnly([
        'displayName', 'email', 'createdAt', 'updatedAt',
        'onboardingComplete', 'guidedTourComplete',
        'schemaVersion', 'catCount'
      ])
      && isNonEmptyStr(d.displayName, 80)
      && d.email is string && d.email.size() <= 254
      && d.onboardingComplete is bool
      && d.guidedTourComplete is bool
      && d.schemaVersion is int && d.schemaVersion >= 1 && d.schemaVersion <= 10;
    }

    function validCatFields(d) {
      return d.keys().hasOnly([
        'id', 'name', 'breed', 'ageMonthsRecorded', 'ageRecordedAt',
        'weightKg', 'colorType', 'activityLevel', 'neutered',
        'birthday', 'avatarPreset', 'dailyCalorieTarget',
        'schemaVersion', 'createdAt', 'updatedAt'
      ])
      && isNonEmptyStr(d.id, 64)
      && isNonEmptyStr(d.name, 50)
      && !d.name.matches('.*[\\u0000-\\u001F\\u202A-\\u202E\\u2066-\\u2069].*')
      && isNonEmptyStr(d.breed, 80)
      && d.ageMonthsRecorded is int && d.ageMonthsRecorded >= 0 && d.ageMonthsRecorded <= 480
      && d.weightKg is number && d.weightKg >= 0.1 && d.weightKg <= 30.0
      && d.colorType in ['ginger','black','white','tabby','calico','grey','tortoiseshell','cream','silver','lilac','chocolate','other']
      && d.activityLevel in ['couch','indoor','outdoor']
      && (d.neutered == null || d.neutered is bool)
      && isIsoDateOrNull(d.birthday)
      && (d.avatarPreset == null || isNonEmptyStr(d.avatarPreset, 64))
      && d.dailyCalorieTarget is int && d.dailyCalorieTarget >= 20 && d.dailyCalorieTarget <= 1500
      && d.schemaVersion is int && d.schemaVersion >= 1 && d.schemaVersion <= 10;
    }

    match /users/{userId} {
      allow read: if isOwner(userId);
      allow create: if isOwner(userId)
        && validUserFields(request.resource.data)
        && request.resource.data.createdAt == request.time
        && request.resource.data.updatedAt == request.time
        && request.resource.data.get('catCount', 0) == 0;
      allow update: if isOwner(userId)
        && validUserFields(request.resource.data)
        && request.resource.data.createdAt == resource.data.createdAt
        && request.resource.data.updatedAt == request.time
        // Prevent client spoofing catCount directly; increment via transaction/Function!
        && request.resource.data.get('catCount', 0) == resource.data.get('catCount', 0)
        // Once onboardingComplete is true, prevent accidental downgrade via stale race
        && (resource.data.onboardingComplete == false || request.resource.data.onboardingComplete == true);
      allow delete: if false; // Server-side Cloud Function recursive delete only!

      match /cats/{catId} {
        allow read: if isOwner(userId);
        allow create: if isOwner(userId)
          && catId.matches('^[A-Za-z0-9\\-_]{8,64}$')
          && request.resource.data.id == catId
          && validCatFields(request.resource.data)
          && request.resource.data.createdAt == request.time
          && request.resource.data.updatedAt == request.time
          // Enforce max 25 cats server-side (1 read, cached per request)
          && get(/databases/$(database)/documents/users/$(userId)).data.get('catCount', 0) < 25;
        allow update: if isOwner(userId)
          && request.resource.data.id == catId
          && request.resource.data.createdAt == resource.data.createdAt
          && request.resource.data.updatedAt == request.time
          && validCatFields(request.resource.data);
        allow delete: if isOwner(userId);
      }

      // Deny unknown subcollections until explicitly modeled!
      match /{sub=**} {
        allow read, write: if false;
      }
    }

    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```
*(Bonus: enable **App Check enforcement** on Cloud Firestore in Firebase Console so requests without valid Play Integrity attestation are rejected before rule evaluation! And track `catCount` via transactional create/delete or Cloud Function trigger `onDocumentWritten('users/{uid}/cats/{catId}')` — note if using trigger, remove strict `catCount` equality or use Cloud Function callable `createCat`/`deleteCat` for strict atomic quota enforcement!)*

---

## 4. Target Encrypted Local Database: Drift + `sqlite3mc` (2026 Standard)

> **2026 Ecosystem Note `[VERIFIED via search_web]`:** Do **NOT** use deprecated `sqlcipher_flutter_libs`. Use **`sqlite3` Dart build hooks with `source: sqlite3mc` (`SQLite3MultipleCiphers`)** in `pubspec.yaml`, with per-UID 256-bit CSPRNG key stored in `flutter_secure_storage` (Android Keystore/Tink).

```yaml
# pubspec.yaml (2026 Drift + SQLite3MultipleCiphers hook)
hooks:
  user_defines:
    sqlite3:
      source: sqlite3mc
```

```sql
-- Per-UID encrypted DB file: <appSupport>/users/<sha256(uid)>/neko_v1.sqlite
PRAGMA foreign_keys = ON;
PRAGMA journal_mode = WAL;

CREATE TABLE schema_meta (
  key TEXT PRIMARY KEY,
  value TEXT NOT NULL
);

CREATE TABLE cats (
  id TEXT PRIMARY KEY CHECK (length(id) BETWEEN 8 AND 64),
  name TEXT NOT NULL CHECK (length(name) BETWEEN 1 AND 50),
  breed TEXT NOT NULL,
  age_months_recorded INTEGER NOT NULL CHECK (age_months_recorded BETWEEN 0 AND 480),
  age_recorded_at_ms INTEGER NOT NULL,
  weight_kg REAL NOT NULL CHECK (weight_kg >= 0.1 AND weight_kg <= 30.0),
  color_type TEXT NOT NULL,
  activity_level TEXT NOT NULL CHECK (activity_level IN ('couch','indoor','outdoor')),
  neutered INTEGER, -- nullable bool (0/1)
  birthday_iso TEXT CHECK (birthday_iso IS NULL OR birthday_iso GLOB '[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]'),
  avatar_preset TEXT,
  photo_rel_path TEXT, -- relative inside UID vault only!
  daily_calorie_target INTEGER NOT NULL,
  updated_at_ms INTEGER NOT NULL,
  deleted_at_ms INTEGER, -- soft-delete tombstone for sync
  sync_state TEXT NOT NULL DEFAULT 'synced' CHECK (sync_state IN ('synced','pending','conflict'))
);

CREATE TABLE documents (
  id TEXT PRIMARY KEY, -- UUIDv4/v7 (fixes millisecond collision & _safeId!)
  cat_id TEXT NOT NULL REFERENCES cats(id) ON DELETE CASCADE,
  doc_type TEXT NOT NULL CHECK (doc_type IN ('passport','vaccine','lab','prescription','receipt','other')),
  display_name TEXT NOT NULL CHECK (length(display_name) BETWEEN 1 AND 120),
  mime_type TEXT NOT NULL, -- verified via magic bytes!
  size_bytes INTEGER NOT NULL CHECK (size_bytes BETWEEN 1 AND 10485760), -- 10 MB cap!
  sha256 TEXT NOT NULL,
  rel_path TEXT NOT NULL, -- <uuid>.<allowlisted_ext>, never derived from display_name!
  created_at_ms INTEGER NOT NULL,
  UNIQUE(cat_id, sha256) -- deduplicates accidental double-uploads!
);
CREATE INDEX idx_documents_cat ON documents(cat_id, created_at_ms DESC);

CREATE TABLE conversations (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL CHECK (length(title) BETWEEN 1 AND 120),
  cat_id TEXT REFERENCES cats(id) ON DELETE SET NULL,
  summary TEXT, -- rolling 1-paragraph compaction for cheap LLM turns!
  created_at_ms INTEGER NOT NULL,
  updated_at_ms INTEGER NOT NULL
);
CREATE INDEX idx_conversations_updated ON conversations(updated_at_ms DESC);

CREATE TABLE messages (
  id TEXT PRIMARY KEY,
  conversation_id TEXT NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
  role TEXT NOT NULL CHECK (role IN ('user','assistant')),
  content TEXT NOT NULL CHECK (length(content) <= 16000),
  is_error INTEGER NOT NULL DEFAULT 0, -- NEVER re-sent to LLM!
  attachment_rel_path TEXT,
  attachment_summary TEXT, -- text vision summary so base64 never re-uploads!
  created_at_ms INTEGER NOT NULL
);
CREATE INDEX idx_messages_conv ON messages(conversation_id, created_at_ms ASC);

-- Fast local search across chat transcripts without loading everything into RAM!
CREATE VIRTUAL TABLE messages_fts USING fts5(content, content='messages', content_rowid='rowid');

CREATE TABLE pending_mutations (
  idempotency_key TEXT PRIMARY KEY,
  entity_type TEXT NOT NULL,
  entity_id TEXT NOT NULL,
  op TEXT NOT NULL CHECK (op IN ('upsert','delete')),
  payload_json TEXT NOT NULL,
  attempts INTEGER NOT NULL DEFAULT 0,
  next_retry_at_ms INTEGER NOT NULL
);
```

### Safe Atomic File Write & Path Containment (Fixes `DB-04`, `DB-19`, `DB-20`)
- Never use `catId` or `filename` in filesystem paths! Store files strictly as `<appSupport>/users/<sha256(uid)>/files/<uuidv4>.<allowlisted_ext>` (`jpg`, `png`, `webp`, `pdf`).
- Stream from SAF/picker (`file_picker` `withReadStream: true`) enforcing **10 MB hard byte cap** + **magic-byte MIME verification** (`FF D8 FF` JPEG, `89 50 4E 47` PNG, `RIFF....WEBP`, `%PDF-`).
- Write to `<uuid>.tmp`, `flush()`, verify byte count, then `File.rename()` atomically!
- On read/delete, verify `File(path).resolveSymbolicLinksSync().startsWith(uidVaultResolved + Platform.pathSeparator)`.

### Zero-Data-Loss Migration Plan (`Hive 2.2.3 + SharedPrefs` → `Drift + sqlite3mc`)
1. On first v2.0 launch after sign-in (`uid` known): check sentinel `migrated_v2_<uid>`.
2. **Chats:** Read `chat_history_v1_<uid>` with **per-element `try/catch`** (skip corrupt single record instead of dropping all — fixes `DB-12`!). Insert into `conversations` + `messages` in one Drift transaction; verify row count matches before deleting legacy key.
3. **Media/Docs:** Because legacy Hive `neko_media` wasn't UID-scoped, **only migrate records whose `catId` belongs to the signed-in user's Firestore `cats` list!** Copy files into `<sha256(uid)>/files/<uuid>.<ext>` (verify magic bytes + ≤10 MB), insert metadata into `documents`, then purge orphaned legacy files once verified. *(Log migration failure counts to Crashlytics without blocking app open.)*
4. **Rollback safety:** Keep legacy keys read-only for 1 successful launch session, then zero-fill and delete.

---

## 5. Offline, Concurrency & Timezone Edge-Case Matrix

| Scenario | Current Failure | Target Invariant |
|---|---|---|
| Flaky onboarding save (`15s` client timeout, server commits at `18s`) | Retry creates duplicate cat (`DB-05`) | Deterministic `draftCatId` UUID generated once per draft → idempotent upsert! |
| Two devices log into brand-new account simultaneously | Second write clobbers `onboardingComplete: false` (`DB-18`) | Rules reject `true → false` downgrade + `onCreate` trigger or transaction! |
| Offline returning user opens app on new device | Coerced to `false` → trapped in `/onboarding` (`DB-07`) | Tri-state auth/onboarding gate (`complete` / `incomplete` / `errorRetry`) |
| DST / timezone travel (`UTC+4` → `UTC-8`) for cat birthday `2024-05-01` | Shifts backward to `2024-04-30` (`DB-09`) | Calendar dates stored as `'YYYY-MM-DD'`; instants strictly UTC `Timestamp` |
| Two concurrent `saveDocument()` calls | Read-modify-write race drops one doc (`DB-04`) | SQLite `INSERT` row per document (atomic, zero shared array!) |
| User signs out while AI stream & Firestore batch in flight | Writes leak into next user's session (`AUTH-02`) | Cancel stream tokens, abort `SessionTeardownService` generation ID, close UID DB! |
| Clearing optional `birthday` / `avatarPreset` | `removeWhere(== null)` silently keeps old value (`DB-08`) | Explicit `FieldValue.delete()` sentinel |
| User pastes 500 KB text or picks 400 MB video | OOM crash (`DB-04`) | Composer `maxLength: 4000`, streaming 10 MB file cap |

---

## 6. Scale & Cost Sensitivity Model (1k → 1M MAU)

**Assumptions `[INFERRED]`:** Standard Firestore pricing (`us-central1`/multi-region: `\$0.06 / 100k reads`, `\$0.18 / 100k writes`, `\$0.02 / 100k deletes`, free tier 50k R / 20k W / 20k D per day `[VERIFIED via search_web]`); 30 sessions/MAU/mo; 2 cats/user; 5% cold-cache reinstalls/mo.

| Workload | 1k MAU | 10k MAU | 100k MAU | 1M MAU |
|---|---:|---:|---:|---:|
| Current tiny schema (cats + profile only) | \$0 (free) | ~\$0.50 | **~\$5–\$15/mo** | ~\$80–\$160/mo |
| **+ Optional cloud feeding logs** (2 logs/day × 30 = 60 writes/MAU/mo) | \$0 | ~\$1 | **~\$12–\$25/mo** | ~\$150–\$250/mo |
| **+ Optional cloud chat sync** (10 msgs/MAU/mo, paginated 20/page) | \$0 | ~\$1 | **~\$10–\$20/mo** | ~\$120–\$220/mo |
| **+ Optional cloud media (R2/GCS)** (avg 5 MB/user, 20% egress) | ~\$0 | ~\$5 | **~\$40–\$150/mo** | ~\$400–\$1,500/mo |
| **Unprotected rule abuse** (100 bots × 100k junk 1 MB docs = 10 GB + 10M writes) | — | — | **\$180+ writes + unbounded storage/egress!** | **\$1,000s/day!** |

**Mandatory Production DB Controls:**
- Enable **Firestore Point-in-Time Recovery (PITR)** + daily scheduled backups to GCS bucket (Blaze plan `[VERIFIED via search_web]`).
- Set GCP Budget Alerts at `\$25`, `\$100`, `\$250`, `\$500/mo` with automated Pub/Sub notifications.
- Define **Data Retention & GDPR Deletion Policy** (`04_AUTH_AND_SECURITY.md`): hard-delete `users/{uid}`, subcollections, Cloud Storage prefix `users/{uid}/`, and Firebase Auth record within **immediately → max 30 days for encrypted backups**.
- Avoid composite-index surprises: pre-declare `firestore.indexes.json` in repo and deploy via CI.

*(Exact test cases & emulator test skeletons: see `09_TEST_STRATEGY_AND_VERIFICATION_MATRIX.md` §`TC-DB-*`.)*
