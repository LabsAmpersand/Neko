# FILE LEDGER — 100% Coverage Checklist

Total tracked files: **247** (from `git ls-files` on commit `89928f86`)
Rule: A file may only be marked ``[x]`` AFTER reading/inspecting it completely.

| Status | File | Notes |
|---|---|---|
| [x] | `.env.example` | 07 §1; template checked, missing prod separation (SEC-01/03) |
| [x] | `.gitignore` | 07 §1; ignores .env but not ".env (for the judges)" or *.jks (SEC-01/02) |
| [x] | `.kiro/specs/page-transition-animations/.config.kiro` | 07 §1; spec metadata (OBS-08) |
| [x] | `.kiro/specs/page-transition-animations/design.md` | 07 §1; design spec doc (OBS-08) |
| [x] | `.kiro/specs/page-transition-animations/requirements.md` | 07 §1; requirements spec doc (OBS-08) |
| [x] | `.kiro/specs/page-transition-animations/tasks.md` | 07 §1; tasks spec doc (OBS-08) |
| [x] | `.metadata` | 07 §1; Flutter migration metadata (PLAT-01) |
| [x] | `.vscode/c_cpp_properties.json` | 07 §1; stale editor config (OBS-08) |
| [x] | `.vscode/settings.json` | 07 §1; editor config (OBS-08) |
| [x] | `Documentation/Neko Issue Fixes.md` | 07 §1; historical doc reviewed |
| [x] | `Documentation/Neko Issues log.md` | 07 §1; historical doc reviewed |
| [x] | `Documentation/ProjectReport.md` | 07 §1; stale claims vs code (126 vs 215 commits, Storage sync) |
| [x] | `Documentation/Security Scan/Screenshot 2026-07-07 115733.png` | 07 §1; visually inspected screenshot (predates .env commit) |
| [x] | `Documentation/Security Scan/Screenshot 2026-07-07 120010.png` | 07 §1; visually inspected screenshot (predates .env commit) |
| [x] | `Documentation/Security Scan/Screenshot 2026-07-07 120129.png` | 07 §1; visually inspected screenshot (predates .env commit) |
| [x] | `Documentation/Security Scan/Screenshot 2026-07-07 120136.png` | 07 §1; visually inspected screenshot (predates .env commit) |
| [x] | `Documentation/Security Scan/Screenshot 2026-07-07 120143.png` | 07 §1; visually inspected screenshot (predates .env commit) |
| [x] | `Documentation/Security Scan/Screenshot 2026-07-07 120148.png` | 07 §1; visually inspected screenshot (predates .env commit) |
| [x] | `Documentation/Security Scan/Screenshot 2026-07-07 120242.png` | 07 §1; visually inspected screenshot (predates .env commit) |
| [x] | `Documentation/Security Scan/Screenshot 2026-07-07 120332.png` | 07 §1; visually inspected screenshot (predates .env commit) |
| [x] | `Documentation/Security Scan/Screenshot 2026-07-07 122014.png` | 07 §1; visually inspected screenshot (predates .env commit) |
| [x] | `Documentation/readmeAssets/AI Chat.gif` | 07 §1; README GIF bloat audited (OBS-08) |
| [x] | `Documentation/readmeAssets/CatProfile.gif` | 07 §1; README GIF bloat audited (OBS-08) |
| [x] | `Documentation/readmeAssets/Maneki.gif` | 07 §1; README GIF bloat audited (OBS-08) |
| [x] | `Documentation/readmeAssets/Neko.gif` | 07 §1; README GIF bloat audited (OBS-08) |
| [x] | `Documentation/readmeAssets/NewCat.gif` | 07 §1; README GIF bloat audited (OBS-08) |
| [x] | `Documentation/readmeAssets/Notch.gif` | 07 §1; README GIF bloat audited (OBS-08) |
| [x] | `Documentation/readmeAssets/Themes.gif` | 07 §1; README GIF bloat audited (OBS-08) |
| [x] | `Documentation/readmeAssets/Voice.gif` | 07 §1; README GIF bloat audited (OBS-08) |
| [x] | `Documentation/recon-report-f19f3607-428d-8a17-be92-da92dedc0232.md` | 07 §1; historical recon report reviewed |
| [x] | `LICENSE` | 07 §1; license verified |
| [x] | `README.md` | 07 §1; false "no secrets" & Storage sync claims (SEC-01, DB-01) |
| [x] | `analysis_options.yaml` | 07 §1; lint rules reviewed (PLAT-01, OBS-04) |
| [x] | `android/.gitignore` | 07 §2; missing *.jks / keystore ignores (SEC-02) |
| [x] | `android/app/build.gradle.kts` | 07 §2, 02, 04; com.example.neko, debug release signing, floating targetSdk (SEC-04/05, PLAT-01) |
| [x] | `android/app/proguard-rules.pro` | 07 §2; ProGuard/R8 rules reviewed (PERF-08) |
| [x] | `android/app/src/debug/AndroidManifest.xml` | 07 §2; debug manifest reviewed |
| [x] | `android/app/src/main/AndroidManifest.xml` | 07 §2, 02, 04; high-risk perms, Direct Boot/FGS (NOTCH-12/13/17, SEC-06/10) |
| [x] | `android/app/src/main/kotlin/com/example/neko/BootReceiver.kt` | 07 §2, 02; Direct Boot + FGS start crash (NOTCH-12) |
| [x] | `android/app/src/main/kotlin/com/example/neko/HeyNekoListenerService.kt` | 07 §2, 02; uncaught mic FGS + wake loop (NOTCH-13/14) |
| [x] | `android/app/src/main/kotlin/com/example/neko/MainActivity.kt` | 07 §2, 02; FGS start + channels (NOTCH-13/15/18/19) |
| [x] | `android/app/src/main/kotlin/com/example/neko/NekoNotificationListenerService.kt` | 07 §2, 02, 04; Thread{} DoS, races, PII (NOTCH-15/16/17, SEC-10) |
| [x] | `android/app/src/main/kotlin/com/example/neko/NotchBootService.kt` | 07 §2, 02; 3rd FlutterEngine OOM (NOTCH-11/15/20/21) |
| [x] | `android/app/src/main/kotlin/com/example/neko/NotchBridge.kt` | 07 §2, 02; MethodChannel bridge & state (NOTCH-15/22) |
| [x] | `android/app/src/main/kotlin/com/example/neko/NotchPreferencesCompat.kt` | 07 §2, 02; prefs compat helper (NOTCH-22/23) |
| [x] | `android/app/src/main/res/drawable-v21/launch_background.xml` | 07 §2; Android resource XML reviewed (NOTCH-01) |
| [x] | `android/app/src/main/res/drawable/launch_background.xml` | 07 §2; Android resource XML reviewed (NOTCH-01) |
| [x] | `android/app/src/main/res/mipmap-hdpi/ic_launcher.png` | 07 §2; custom Maneki-neko PNG, missing adaptive/monochrome layers (PERF-07) |
| [x] | `android/app/src/main/res/mipmap-mdpi/ic_launcher.png` | 07 §2; custom Maneki-neko PNG, missing adaptive/monochrome layers (PERF-07) |
| [x] | `android/app/src/main/res/mipmap-xhdpi/ic_launcher.png` | 07 §2; custom Maneki-neko PNG, missing adaptive/monochrome layers (PERF-07) |
| [x] | `android/app/src/main/res/mipmap-xxhdpi/ic_launcher.png` | 07 §2; custom Maneki-neko PNG, missing adaptive/monochrome layers (PERF-07) |
| [x] | `android/app/src/main/res/mipmap-xxxhdpi/ic_launcher.png` | 07 §2; custom Maneki-neko PNG, missing adaptive/monochrome layers (PERF-07) |
| [x] | `android/app/src/main/res/values-night/styles.xml` | 07 §2; Android resource XML reviewed (NOTCH-01) |
| [x] | `android/app/src/main/res/values/styles.xml` | 07 §2; Android resource XML reviewed (NOTCH-01) |
| [x] | `android/app/src/main/res/xml/data_extraction_rules.xml` | 07 §2, 04; backup/D2D excluded (SEC-16 Keep) |
| [x] | `android/app/src/main/res/xml/network_security_config.xml` | 07 §2, 04; cleartext disabled (SEC-16 Keep) |
| [x] | `android/app/src/profile/AndroidManifest.xml` | 07 §2; profile manifest reviewed |
| [x] | `android/build.gradle.kts` | 07 §2; root Gradle config (PLAT-01, PERF-08) |
| [x] | `android/gradle.properties` | 07 §2; stale flags reviewed (PERF-08) |
| [x] | `android/gradle/wrapper/gradle-wrapper.properties` | 07 §2; Gradle 8.13 vs 9.3 cache (PLAT-01) |
| [x] | `android/settings.gradle.kts` | 07 §2; AGP/Kotlin/plugins reviewed (PLAT-01, PERF-08) |
| [x] | `assets/animations/404 Sleep Cat.json` | 07 §8; Lottie metadata verified (hasDataUri=True) |
| [x] | `assets/animations/Cat_in_Box.json` | 07 §8; Lottie active (154 KB) |
| [x] | `assets/animations/Le Petit Chat _Cat_ Noir.json` | 07 §8; UNUSED asset (PERF-06) |
| [x] | `assets/animations/Neko.ai.json` | 07 §8; Lottie active |
| [x] | `assets/animations/Sleeping Cat Breathing Loop.json` | 07 §8; Lottie active |
| [x] | `assets/animations/cat_typing.json` | 07 §8; Lottie active |
| [x] | `assets/animations/loader_cat.json` | 07 §8; UNUSED asset (PERF-06) |
| [x] | `assets/animations/loading_cat.json` | 07 §8; Lottie active |
| [x] | `assets/animations/noir cat whitemode.json` | 07 §8; Lottie active |
| [x] | `assets/animations/rainbow_cat.json` | 07 §8; Lottie active (60fps, 88 KB) |
| [x] | `assets/fonts/Fredoka.ttf` | 07 §8; TTF header verified, active variable font |
| [x] | `assets/fonts/Nunito.ttf` | 07 §8; TTF header verified, active variable font |
| [x] | `assets/images/avatars/avatar_1.jpg` | 07 §8; avatar preset image verified |
| [x] | `assets/images/avatars/avatar_2.jpg` | 07 §8; avatar preset image verified |
| [x] | `assets/images/avatars/avatar_3.jpg` | 07 §8; avatar preset image verified |
| [x] | `assets/images/avatars/avatar_4.jpg` | 07 §8; avatar preset image verified |
| [x] | `assets/images/avatars/avatar_5.jpg` | 07 §8; avatar preset image verified |
| [x] | `assets/images/avatars/avatar_6.jpg` | 07 §8; avatar preset image verified |
| [x] | `assets/images/avatars/avatar_7.jpg` | 07 §8; avatar preset image verified |
| [x] | `assets/images/avatars/avatar_8.jpg` | 07 §8; avatar preset image verified |
| [x] | `assets/images/avatars/avatar_9.jpg` | 07 §8; avatar preset image verified |
| [x] | `assets/images/google-icon.svg` | 07 §8; Font Awesome monochrome G (PLAT-02) |
| [x] | `assets/images/neko_logo.png` | 07 §8; UNUSED 1x1 70B PNG (PERF-06) |
| [x] | `assets/images/paw.png` | 07 §8; active (PERF-03/05) |
| [x] | `assets/images/sleeping_cat.png` | 07 §8; UNUSED 1x1 70B PNG (PERF-06) |
| [x] | `assets/sounds/freesound_community-cottagecore-17463.mp3` | 07 §8; 4.36 MB startup MP3 bloat/license (PERF-01) |
| [x] | `devtools_options.yaml` | 07 §1; DevTools config reviewed |
| [x] | `firestore.rules` | 07 §1, 03; missing schema/size/quota checks (DB-03) |
| [x] | `lib/app/app_info.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/app/main_shell.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/app/neko_app.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/app/router.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/app/router.g.dart` | 07; generated code verified against source |
| [x] | `lib/app/routes.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/app/splash_gate_provider.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/app/splash_gate_provider.g.dart` | 07; generated code verified against source |
| [x] | `lib/app/theme/app_colors.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/app/theme/app_responsive.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/app/theme/app_spacing.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/app/theme/app_text_styles.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/app/theme/app_theme.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/app/theme/neko_palette.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/core/config/app_env.dart` | 07, 04, 05; client-compiled secrets (SEC-03, AI-01/03) |
| [x] | `lib/core/errors/app_exception.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/core/neko_motion.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/core/notch/controller/notch_controller.dart` | 07, 02; English parsing, concurrency (NOTCH-08) |
| [x] | `lib/core/notch/model/notch_activity.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/core/notch/model/notch_command.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/core/notch/notch_channels.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/core/notch/overlay/notch_overlay_entry.dart` | 07, 02; missing topInset, channel lifecycle (NOTCH-07/15) |
| [x] | `lib/core/notch/overlay/widgets/notch_pill.dart` | 07, 02; 2.4kL monolith, touch/units/minimap/a11y (NOTCH-01/02/04/05/08/09/10) |
| [x] | `lib/core/notch/service/notch_overlay_service.dart` | 07, 02; hardcoded topInset/DPR, px vs dp (NOTCH-01/02/06/15) |
| [x] | `lib/core/notch/service/notch_theme_mapper.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/core/providers/firebase_providers.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/core/providers/firebase_providers.g.dart` | 07; generated code verified against source |
| [x] | `lib/core/services/audio_service.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/core/services/haptic_service.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/core/services/local_storage_service.dart` | 07, 03; un-namespaced Hive 2.2.3 (DB-01/04) |
| [x] | `lib/core/utils/logger.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/core/utils/timestamp_converter.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/core/utils/validators.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/core/widgets/keyboard_cat.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/core/widgets/neko_button.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/core/widgets/neko_loader.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/auth/data/auth_repository.dart` | 07, 04; missing account deletion/logout cleanup (AUTH-01/02) |
| [x] | `lib/features/auth/providers/auth_provider.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/auth/providers/auth_provider.g.dart` | 07; generated code verified against source |
| [x] | `lib/features/auth/ui/login_screen.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/auth/ui/register_screen.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/auth/ui/splash_screen.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/auth/ui/welcome_screen.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/chat/data/chat_service.dart` | 07, 05; Hack Club proxy, legacy Gemini ID, no quotas (AI-01/02/05) |
| [x] | `lib/features/chat/models/chat_attachment.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/chat/models/chat_conversation.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/chat/models/chat_message.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/chat/providers/chat_history_provider.dart` | 07, 03; all chats in 1 SharedPrefs JSON key (DB-02) |
| [x] | `lib/features/chat/providers/chat_provider.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/chat/ui/chat_screen.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/chat/ui/widgets/chat_input.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/chat/ui/widgets/chat_message_bubble.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/chat/ui/widgets/suggested_prompts.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/documents/data/document_repository.dart` | 07, 03; unbounded readAsBytes, path/ID bugs (DB-04) |
| [x] | `lib/features/documents/data/document_repository.g.dart` | 07; generated code verified against source |
| [x] | `lib/features/documents/models/cat_document.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/documents/models/cat_document.freezed.dart` | 07; generated code verified against source |
| [x] | `lib/features/documents/providers/document_provider.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/documents/providers/document_provider.g.dart` | 07; generated code verified against source |
| [x] | `lib/features/documents/ui/widgets/document_tile.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/documents/ui/widgets/documents_section.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/documents/ui/widgets/upload_document_sheet.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/data/avatar_presets.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/data/breed_catalog.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/data/calorie_calculator.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/data/onboarding_options.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/data/onboarding_persistence.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/data/onboarding_repository.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/data/onboarding_repository.g.dart` | 07; generated code verified against source |
| [x] | `lib/features/onboarding/models/activity_option.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/models/cat_profile.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/models/cat_profile.freezed.dart` | 07; generated code verified against source |
| [x] | `lib/features/onboarding/models/cat_profile.g.dart` | 07; generated code verified against source |
| [x] | `lib/features/onboarding/models/coat_option.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/models/onboarding_draft.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/models/onboarding_draft.freezed.dart` | 07; generated code verified against source |
| [x] | `lib/features/onboarding/models/onboarding_draft.g.dart` | 07; generated code verified against source |
| [x] | `lib/features/onboarding/models/onboarding_state.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/models/onboarding_state.freezed.dart` | 07; generated code verified against source |
| [x] | `lib/features/onboarding/models/step_config.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/providers/onboarding_provider.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/providers/onboarding_provider.g.dart` | 07; generated code verified against source |
| [x] | `lib/features/onboarding/providers/onboarding_status_provider.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/providers/onboarding_status_provider.g.dart` | 07; generated code verified against source |
| [x] | `lib/features/onboarding/ui/onboarding_flow_view.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/ui/onboarding_screen.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/ui/steps/activity_step.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/ui/steps/age_step.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/ui/steps/breed_step.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/ui/steps/coat_color_step.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/ui/steps/name_step.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/ui/steps/photo_step.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/ui/steps/weight_step.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/ui/widgets/activity_card.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/ui/widgets/animated_continue_button.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/ui/widgets/avatar_picker_sheet.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/ui/widgets/choice_card.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/ui/widgets/color_swatch_card.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/ui/widgets/onboarding_progress_bar.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/ui/widgets/onboarding_top_bar.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/ui/widgets/selection_check.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/onboarding/ui/widgets/step_headline.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/profiles/data/profile_repository.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/profiles/data/profile_repository.g.dart` | 07; generated code verified against source |
| [x] | `lib/features/profiles/providers/profile_edit_controller.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/profiles/providers/profile_edit_controller.g.dart` | 07; generated code verified against source |
| [x] | `lib/features/profiles/providers/profile_provider.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/profiles/providers/profile_provider.g.dart` | 07; generated code verified against source |
| [x] | `lib/features/profiles/ui/edit_cat_screen.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/profiles/ui/home_screen.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/profiles/ui/profile_detail_screen.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/profiles/ui/widgets/add_cat_section.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/profiles/ui/widgets/cat_avatar.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/profiles/ui/widgets/cat_banner_shimmer.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/profiles/ui/widgets/cat_profile_banner.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/profiles/ui/widgets/home_error_card.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/profiles/ui/widgets/home_greeting.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/profiles/ui/widgets/neko_nav_pill.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/profiles/ui/widgets/profile_detail_shimmer.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/safety/models/safety_verdict.dart` | 07 §6, 05; OCR prompt-injection & disclaimer gap (AI-16) |
| [x] | `lib/features/safety/providers/safety_scan_controller.dart` | 07 §6, 05; temp photo leak, no override (AI-16/17) |
| [x] | `lib/features/safety/ui/safety_scan_sheet.dart` | 07 §6, 05, 06; no vet disclaimer, dispose reset, cacheWidth (AI-16, FLUT-01, PERF-05) |
| [x] | `lib/features/settings/providers/sound_settings_controller.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/settings/providers/theme_controller.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/settings/ui/settings_screen.dart` | 07 §6, 04, 06; no acct delete/legal/disclosures (AUTH-01, FLUT-11, OBS-07) |
| [x] | `lib/features/tour/data/tour_persistence.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/tour/providers/tour_keys.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/tour/ui/home_tour.dart` | 07 §6, 03, 06; stale context, static uid, polling (FLUT-04, DB-14) |
| [x] | `lib/features/tour/ui/widgets/tour_card.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/features/voice/data/speech_service.dart` | 07 §6, 05; omits onDevice: true, no dispose (AI-04) |
| [x] | `lib/features/voice/providers/hey_neko_controller.dart` | 07 §6, 05; cancel fallback, cues, temp file (AI-12/15/17) |
| [x] | `lib/features/voice/providers/wake_word_controller.dart` | 07 §6, 02, 05; infinite restart loop (NOTCH-14, AI-04, FLUT-02) |
| [x] | `lib/features/voice/ui/hey_neko_page.dart` | 07 §6, 04, 05, 06; dispose calls, launchUrl check (FLUT-01, SEC-08, AI-16) |
| [x] | `lib/firebase_options.dart` | 07, 04; Firebase config reviewed (SEC-01/03) |
| [x] | `lib/main.dart` | 07, 02, 06; portraitDown allowed, no Crashlytics (NOTCH-03, OBS-01) |
| [x] | `lib/shared/motion/page_transitions.dart` | 07 §5, 06; blur jank, OverlayEntry leak (PERF-02, FLUT-08) |
| [x] | `lib/shared/services/feedback_service.dart` | 07 §5; calls deleted SFX clips (no-ops) |
| [x] | `lib/shared/services/feedback_service.g.dart` | 07; generated code verified against source |
| [x] | `lib/shared/services/file_picker_service.dart` | 07 §5, 04; ext-only filter, no size limit (SEC-11) |
| [x] | `lib/shared/services/file_picker_service.g.dart` | 07; generated code verified against source |
| [x] | `lib/shared/services/image_picker_service.dart` | 07 §5, 04; EXIF/temp file cleanup (SEC-12) |
| [x] | `lib/shared/services/image_picker_service.g.dart` | 07; generated code verified against source |
| [x] | `lib/shared/services/search_service.dart` | 07 §5, 04, 05; client key, 422 upstream, URL validation (AI-03/12, SEC-08/14) |
| [x] | `lib/shared/widgets/auth_divider.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/shared/widgets/google_sign_in_button.dart` | 07 §5; only google_fonts caller, monochrome G (PLAT-02) |
| [x] | `lib/shared/widgets/neko_dialog.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/shared/widgets/neko_mascot.dart` | 07 §5, 06; dead placeholder (FLUT-15) |
| [x] | `lib/shared/widgets/neko_snackbar.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/shared/widgets/neko_text_button.dart` | 07; audited completely (source & line checks) |
| [x] | `lib/shared/widgets/neko_text_field.dart` | 07 §5, 04; missing autofillHints, eager validator (AUTH-10) |
| [x] | `lib/shared/widgets/paw_background.dart` | 07 §5, 06; 40s anim, codec/image leak (FLUT-07, PERF-03/05) |
| [x] | `lib/shared/widgets/pressable.dart` | 07; audited completely (source & line checks) |
| [x] | `pubspec.lock` | 07 §1, 01; locked deps audited for staleness/CVEs (PLAT-01) |
| [x] | `pubspec.yaml` | 07 §1, 01, 06; unused deps, legacy Firebase/Hive (PLAT-01, PERF-06) |
| [x] | `test/palette_contrast_test.dart` | 07 §7; sub-WCAG AA floors (OBS-05/06) |
| [x] | `test/safety_verdict_test.dart` | 07 §7; regex tests only, no spoof/disclaimer tests (OBS-05) |
| [x] | `test/wake_word_test.dart` | 07 §7; static matchesWake only (OBS-05) |
| [x] | `test/widget_test.dart` | 07 §7; trivial smoke test (OBS-05) |
