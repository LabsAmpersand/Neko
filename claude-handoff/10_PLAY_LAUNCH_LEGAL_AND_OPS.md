# 10 — Google Play Launch, Legal, Privacy, IP/Licenses & SRE Operations Pack

**Purpose:** Closes every non-code gap required to ship **Neko** publicly to thousands → 100k+ real users on Google Play without store rejections, copyright takedowns, GDPR/CCPA exposure, or Day-1 operational blindness.  
**Note:** Privacy/Terms/Disclaimer templates below are engineering checklists — **have qualified legal counsel review final published copy before launch.**

---

## 1. Google Play Store Asset & IP / Third-Party License Audit (`P0/P1` Risk!)

Inspecting embedded metadata inside `assets/` revealed **real commercial IP & attribution gaps** `[VERIFIED]`:

| Asset | Embedded Metadata / Finding `[VERIFIED]` | Commercial / Play Risk | Required Action Before Launch |
|---|---|---|---|
| `assets/animations/rainbow_cat.json` | **`'nm': 'nyan cat'`** (88 KB, 60fps, used in `SettingsScreen`) | **HIGH IP RISK!** "Nyan Cat" is a famous copyrighted/trademarked character (Chris Torres). Shipping it commercially invites DMCA takedown / Play suspension! | **REMOVE or replace** with original Neko rainbow cat animation commissioned or verified CC0/commercial! |
| `assets/images/avatars/avatar_1..9.jpg` | Plain JFIF headers, **0 author/license metadata**; `3/6/8` are low-res non-square (`220×158`..`236×206`) | **HIGH IP RISK!** Unproven provenance (could be Pinterest/stock/copyrighted pet photos!). | Replace with **original illustrated/licensed 512×512 WebP avatars** with documented commercial license (keep receipts in `docs/LICENSES.md`)! |
| `assets/sounds/freesound_community-cottagecore-17463.mp3` | 4.16 MiB MP3; Freesound filename, **no attribution or license record** | **MEDIUM–HIGH!** Freesound tracks vary (CC0 vs CC-BY 3.0/4.0 vs CC-BY-NC — **NC forbids commercial Play apps!**). | **REMOVE from APK** (also fixes `PERF-01` cold-start bloat & audio-focus steal!), or verify CC0 / credit CC-BY in OSS/Credits screen. |
| `assets/animations/{404 Sleep Cat, Cat_in_Box, cat_typing, loading_cat, Neko.ai, noir cat whitemode, Sleeping Cat Breathing Loop}.json` | Created via LottieFiles AE/Creator/`svg2lottie`; **0 author/license records** (`404 Sleep Cat.json` embeds a PNG data URI) | **MEDIUM!** LottieFiles Simple License permits commercial app use, *but* some downloads require attribution or prohibit standalone redistribution — audit each source URL! | Record exact download URL + license tier per file in `THIRD_PARTY_NOTICES.md` (and delete unused `Le Petit Chat _Cat_ Noir.json` + `loader_cat.json`). |
| `assets/images/google-icon.svg` | Font Awesome Free 7.3.0 monochrome `"G"` | **MEDIUM** (violates Google Sign-In branding guidelines — `PLAT-02`). | Replace with **official Google Identity 4-color `"G"` asset** per Google brand guidelines. |
| `assets/fonts/Fredoka.ttf`, `Nunito.ttf` | Google Fonts (SIL Open Font License 1.1) | **LOW** — requires preserving copyright/OFL notice! | Register both OFL 1.1 licenses via `LicenseRegistry.addLicense(...)` so `showLicensePage()` displays them. |
| `LICENSE` (root) | MIT License (`Copyright (c) 2026 Dhruvin Sarkar`) | Note: MIT covers your code if public — does NOT grant rights to third-party assets or cover closed-source binaries. | Clarify `LICENSE` scope if repo goes private or closed-source commercial! |

**Play Store Listing Assets Checklist:**
- Hi-res icon: `512×512` 32-bit PNG (no rounded corners/badges; matches adaptive icon).
- Feature graphic: `1024×500` PNG/JPG (no unverified claims like *"Vet-approved"* or *"100% safe detector"*!).
- Screenshots: 4–8 phone screenshots (`1080×1920` or `1080×2400`) + tablet screenshots (if supporting tablets) showing real UI.
- Copy guardrails: Describe AI as *"educational cat-care assistant"* — **never** *"replaces your vet"* or *"diagnoses illnesses"*.

---

## 2. Google Play Console App Content Declarations (2026 Exact Answers)

### A. Health Apps Declaration `[VERIFIED via search_web]`
- **Requirement:** Mandatory for *every* Google Play app.
- **Scope:** Covers **human** health/medical/fitness only — veterinary/pet care apps are exempt from human medical gates.
- **How to answer:** Select **"My app does not have any health features"** (unless you later add human health/Health Connect integration). Re-check copy so no human medical claim exists!

### B. Photo & Video Permissions Policy (`READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO`) `[VERIFIED via search_web]`
- **Rule:** Apps needing only occasional/one-time picks (cat avatar, chat photo, vet doc, safety scan) are **PROHIBITED** from declaring `READ_MEDIA_IMAGES` or `READ_MEDIA_VIDEO`! MUST use **Android Photo Picker**.
- **Critical trap:** Third-party plugins (`image_picker`, `file_picker`, `open_filex`) can silently inject these permissions into your merged manifest — AND Google scans **ALL tracks** (Production, Open, Closed, AND old builds left on Internal Testing!).
- **Required guard in `android/app/src/main/AndroidManifest.xml`:**
  ```xml
  <uses-permission android:name="android.permission.READ_MEDIA_IMAGES" tools:node="remove" />
  <uses-permission android:name="android.permission.READ_MEDIA_VIDEO" tools:node="remove" />
  <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" tools:node="remove" />
  ```
- **Verify merged manifest in CI** (`grep -E "READ_MEDIA_|READ_EXTERNAL_STORAGE"` → 0 matches!).

### C. Complete Google Play Data Safety Form Mapping

> **Critical Ephemeral Rule `[VERIFIED via search_web]`:** Data processed strictly in-memory for a real-time request and immediately discarded (never logged/stored) may qualify as ephemeral — **saved cats, chats, vet docs, and Crashlytics logs are NOT ephemeral!** Ensure every item below matches the **shipped code** 100%.

| Data Category | Data Type | Collected? | Shared w/ 3rd Party? | Purpose | Optional? | Encrypted in Transit? | Deletable? |
|---|---|---|---|---|---|---|---|
| Personal info | Name (`displayName`) | Yes | No *(subprocessor: Google Firebase)* | App functionality, Account mgmt | Optional (if changed from email) | Yes (HTTPS) | Yes |
| Personal info | Email address | Yes | No | Account mgmt, Auth | Required (email auth) | Yes | Yes |
| Personal info | User IDs (`uid`) | Yes | No | Account mgmt, Quota enforcement | Required | Yes | Yes |
| Photos & videos | Cat / Safety-scan photos | Yes *(cloud safety scan = ephemeral server processing; local cat photo stays on device unless cloud sync enabled)* | Sent to AI subprocessor (Gemini/Vertex AI — contractually no training on paid API!) | App functionality (safety scan, chat) | Optional | Yes | Yes |
| Files & docs | Vet records / PDFs | **No** (if device-only v1.0) / **Yes** (if cloud sync added!) | No | App functionality | Optional | Yes | Yes |
| Audio | Voice / speech input | **No** (if `onDevice: true` only) / **Yes (ephemeral)** if OS cloud STT fallback used | OS speech engine (disclose clearly!) | App functionality (tap-to-talk) | Optional | Yes | N/A (not stored) |
| App activity | AI chat prompts & messages | Yes (processed on gateway; stored on device or synced) | Processed by AI subprocessor | App functionality | Optional | Yes | Yes |
| App activity | App interactions (analytics) | Yes (if Firebase Analytics enabled w/ consent) | No | Analytics | Toggleable | Yes | Yes |
| App info & perf | Crash logs & Diagnostics | Yes (Crashlytics / Sentry) | No | Analytics, Reliability | Required / opt-out | Yes | N/A (pseudonymous) |
| Device or other IDs | App Check / Firebase Installation ID | Yes | No | Fraud prevention, Security | Required | Yes | Yes |
| **Notifications** *(only if Option B NLS retained!)* | Installed app notification text | **Processed on-device only — NEVER transmitted off-device** | No | Dynamic Island mirroring | Optional | N/A | Cleared on disable |

### D. Other Mandatory Play Console Forms
- **Ads:** `"No, my app does not contain ads"` (update immediately if ads are ever added).
- **Target Audience & Content:** Select **`13+`** (or **`16+`** / **`18+`**) — **do NOT select under 13** unless you implement full **Google Play Families Policy** + verifiable parental consent + COPPA! (Cat apps look kid-friendly, so explicitly document *not directed to children under 13* and avoid playful cartoon child-targeting claims in listing!)
- **Government / News / Financial / Social / UGC:** `"No"` (no public user-to-user feed; AI responses are private single-user — still include in-app **"Report offensive/wrong AI response"** button per **Google Play Generative AI policy**!).
- **CRITICAL — Google Play AI-Generated Content Policy:** Any app with user-facing generative AI **MUST** include an **in-app reporting/flagging mechanism** for inappropriate, harmful, or inaccurate AI outputs (e.g., flag icon on every AI message bubble & safety-scan card → sends anonymized report + reason + model version to backend/Firestore `ai_reports` collection — zero raw user PII!).

---

## 3. Legal Documents, Global Privacy & Account Deletion Web Page

### Mandatory Hosted URLs (HTTPS `200`, publicly accessible, mobile-friendly)
1. `https://neko.app/privacy` — **Privacy Policy** (linked in Play Console **AND** `Settings → About → Privacy Policy`):
   - Legal entity / controller name, physical/registered address, DPO/privacy email (`privacy@neko.app`).
   - Exact data collected (mirroring Data Safety table above), purposes & **GDPR Art. 6 lawful bases** (Contract for account/core features, Consent for analytics/optional camera/mic/overlay, Legitimate interest for fraud/App Check/crash telemetry).
   - **Subprocessors list + Data Processing Agreements (DPAs):** Google Cloud / Firebase (Auth, Firestore, Crashlytics, Remote Config, Cloud Run/Functions, Gemini/Vertex AI paid API — **explicitly state paid Gemini API does NOT train foundation models on user data** `[verify DPA terms!]`).
   - **Retention schedule:** Account/cats/synced data kept until deleted; anonymized crash logs 90 days; server request metadata 30 days; backups purged within 30 days of deletion; temp safety-scan images deleted immediately.
   - **User rights:** Access, rectification, erasure ("right to be forgotten"), **JSON/PDF data export** (GDPR Art. 20 portability — nice v1.1 feature, manual email export acceptable v1.0!), objection, withdraw consent, complain to Supervisory Authority (EU/UK/CA/India/Brazil).
   - **International transfers:** EU Standard Contractual Clauses (SCCs) / EU-US DPF where applicable.
   - **Children:** Under-13 prohibition (under-16 EEA parental notice as counseled).
2. `https://neko.app/terms` — **Terms of Service**:
   - **Veterinary / Medical Disclaimer:** App is educational/informational only, NOT veterinary care, NOT emergency triage; limitations of liability & indemnification (to extent permitted by law).
   - **Acceptable Use:** No abuse/scraping/prompt-injection attacks/quota bypassing; right to suspend abusive accounts.
   - **Subscription / Billing (if Neko Pro added):** Google Play Billing auto-renewal, cancellation, refund terms.
   - **Governing law & dispute resolution.**
3. `https://neko.app/delete-account` — **Mandatory Account Deletion Web Page** (Play Console Data Safety URL):
   - Explains clearly what is deleted (Auth account, Firestore profile + cats, synced storage, server quotas; local device vault deleted in-app) and what anonymized records remain briefly (billing/tax receipts if Pro, security audit hashes ≤30d).
   - Allows signed-out users who uninstalled the app to authenticate via Firebase Web Auth (or verified email link) and trigger the **exact same idempotent `deleteAccount` Cloud Function** (`AUTH-01`).
   - Shows confirmation timestamp & deletion reference ID.
4. **In-App Veterinary Disclaimer + AI Report Button:**
   - Persistent short disclaimer on Safety Scan result card & AI Chat header/info sheet.
   - One-tap `"Report issue"` (e.g., `"Wrong safety verdict"`, `"Harmful advice"`, `"Off-topic"`, `"Bug"`) logged to backend (`ai_reports`).

---

## 4. Release Engineering, Firebase Environments & IAM Separation

| Environment | Firebase Project | `applicationId` | App Check Provider | Signing | Deploy Trigger |
|---|---|---|---|---|---|
| **`dev`** | `neko-dev` | `app.neko.companion.dev` | Debug token (CI/dev only) | Debug keystore | Local / PR previews |
| **`staging`** | `neko-staging` | `app.neko.companion.staging` | Play Integrity (internal) | Upload key (Internal Track) | Merge to `main` |
| **`prod`** | `neko-prod` | `app.neko.companion` | **Play Integrity (ENFORCED)** | **Play App Signing** (external PKCS12 upload key) | Signed tag `v*` + manual approval |

**Security & Reliability Checklist:**
- **Zero shared credentials** between `dev` and `prod`.
- **GCP IAM Least Privilege:** CI service account uses **Workload Identity Federation** (NO long-lived JSON keys!) scoped only to Artifact/Play upload/Functions deploy/Crashlytics symbols.
- **GCP Billing Budgets & Kill-Switch:** Budget alerts at `\$25`, `\$100`, `\$250`, `\$500/mo` publishing to Pub/Sub → Cloud Function disables `ai_enabled` / alerts Slack/Discord/PagerDuty automatically!
- **Firestore PITR + Backups:** Enable 7-day Point-in-Time Recovery + daily export to GCS bucket in `neko-prod`; **test 1 restore drill into `neko-staging` before launch!**
- **Release Versioning:** Semantic `versionName` (`1.0.0`) + monotonically increasing `versionCode` in CI (`github.run_number + 100`).
- **Git Branch Protection:** Require PR reviews, green CI (`gitleaks`, `analyze`, `test`, `16 KB`, `strings libapp.so`), forbid force-push to `main`.

---

## 5. Launch-Day & Week-1 SRE Runbook (Android Vitals 2026 Thresholds)

### Google Play Android Vitals Bad Behavior Thresholds `[VERIFIED via search_web]`
Exceeding **ANY** threshold below hurts Play Store search ranking, drops editorial/recommendation placement, and displays a **public warning badge** on Neko's store listing!

| Metric | Play Bad Behavior Threshold | Neko Internal Alert (Page Team) | Neko Healthy Target |
|---|---:|---:|---:|
| User-perceived **Crash Rate** (overall) | **1.09%** | ≥ **0.50%** | **< 0.25%** |
| User-perceived **Crash Rate** (per device model) | **8.00%** | ≥ **3.00%** | **< 1.00%** |
| User-perceived **ANR Rate** (overall) | **0.47%** | ≥ **0.25%** | **< 0.15%** |
| User-perceived **ANR Rate** (per device model) | **8.00%** | ≥ **3.00%** | **< 1.00%** |
| **Excessive Partial Wake Locks** *(enforced Mar 1, 2026!)* | **≥ 2h / 24h in > 5% of sessions** (28-day) | ≥ **2%** of sessions | **< 0.5%** *(0% w/o wake loop!)* |
| **R8 / DEX Optimization** | **≥ 25%** if DEX > 10 MB | CI build fails if minify off | `isMinifyEnabled = true` |
| **Memory (RSS + Swap / Bitmap)** | Below P90 RAM-tier threshold | > 180 MB RSS steady-state | **< 95 MB RSS** (single engine!) |
| **AI Gateway Error Rate (5xx)** | — | ≥ **2%** over 5 min | **< 0.5%** |
| **AI Gateway p95 Latency (TTFT)** | — | ≥ **5.0s** | **< 2.0s** |

### Support, Community & Incident Operations
- **Support Mailbox:** `support@neko.app` (monitored daily; SLA: 48h general, 24h urgent safety/privacy, ≤72h GDPR DSR).
- **Play Store Reviews Triage:** Monitor daily during launch week; respond politely with fix version + support email; never argue or reveal user account details publicly!
- **Status / Maintenance Banner:** Remote Config `maintenance_banner_text` displays non-intrusive outage banner in-app within 5–15 min (no app update required!).
- **15-Minute Incident Playbook:**
  1. **Detect** (Crashlytics velocity alert / Billing Pub/Sub / Play Vitals / `ai_reports` false-`SAFE` spike).
  2. **Contain** (Halt Play staged rollout OR flip Remote Config `ai_enabled=false` / `ai_safety_scan_enabled=false` / `overlay_disabled_oem_list`).
  3. **Communicate** (Update `maintenance_banner_text` + Play review replies if user-visible).
  4. **Fix & Verify** (Reproduce via symbolicated trace + write regression test in `09_*` before hotfix!).
  5. **Post-Mortem** (Blameless 1-page doc: timeline, root cause, blast radius, preventive ticket added to CI/tests).

### Day-0 Launch Pre-Flight Checklist (All Must Be `[x]`)
- [ ] All 8 decisions signed off in `11_CLAUDE_EXECUTION_KIT.md`
- [ ] All 25 `P0` tickets fixed & verified (`TC-*-*` P0 = 100% pass)
- [ ] `rainbow_cat.json` ("nyan cat"), `avatar_1..9.jpg`, and Freesound MP3 replaced/removed + `THIRD_PARTY_NOTICES.md` complete
- [ ] `neko-prod` Firebase + App Check **Enforced** + PITR enabled + restore drill passed + budget alerts tested
- [ ] `privacy`, `terms`, `delete-account` live on HTTPS `200`; `support@neko.app` & `privacy@neko.app` delivering
- [ ] In-app AI **"Report issue"** button verified writing to `ai_reports`
- [ ] `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO` stripped (`tools:node="remove"`) & absent from merged manifest on ALL tracks
- [ ] 16 KB `.so` alignment + `strings libapp.so` secret scan green on final AAB
- [ ] Closed Beta (100–500 users, 7 days) met SLOs: crash-free ≥ 99.5%, ANR < 0.2%, 0 false-`SAFE` safety incidents!
- [ ] Staged rollout configured at **1%** (NOT 100%!) on launch day.
