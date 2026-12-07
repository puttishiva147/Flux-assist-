# PUNCHX Stage 1 — AssistX Source Audit

## Repository and baseline
- Repository: https://github.com/puttishiva147/Flux-assist-
- Baseline branch: main (preserved)
- Development branch: punchx/stage1-assistx
- Application ID: com.aistudio.assistx.fkrq
- Namespace: com.example
- Source version: 1.5.0 / versionCode 8
- minSdk 24; compileSdk 36 (36.1); targetSdk 36
- Kotlin, Jetpack Compose, Material 3, Gradle Kotlin DSL, Java 11 bytecode target.

## Verified source inventory
- MainActivity, AssistXApp, Compose MainSettingsScreen and AssistXViewModel.
- FloatingBallService (foreground service) and OverlayController.
- FloatingBallView, ShortcutMenuView, RadialShortcutMenuView.
- AppPickerOverlay and BrightnessSliderOverlay.
- ActionExecutor and ActionType definitions.
- SettingsRepository, BallSettings, BallStyle, FloatingShape, MenuStyle.
- HapticManager / HapticModels.
- AssistXAccessibilityService, BootReceiver, AssistXDeviceAdminReceiver.
- AppHelper and AppUsageTracker.
- Existing tests include FloatingBallTouchTest, FluxAssistServiceTest, ExampleUnitTest, Robolectric and instrumentation test scaffolding.

## Permissions / platform integration found
- SYSTEM_ALERT_WINDOW, FOREGROUND_SERVICE, FOREGROUND_SERVICE_SPECIAL_USE,
  POST_NOTIFICATIONS, RECEIVE_BOOT_COMPLETED, VIBRATE, WRITE_SETTINGS,
  CAMERA and PACKAGE_USAGE_STATS.
- Foreground overlay service declares specialUse subtype.
- Accessibility service is configured with eventTypes=0 and no event stream;
  global actions are invoked only through explicit user-selected shortcuts.
- Device-admin receiver supports lock-screen action.
- Camera, usage access, write settings, overlay, notification and accessibility access
  are special or runtime-granted capabilities and must be requested only when needed.

## Verified capabilities in source (not all device-validated)
- Configurable floating assistant ball and overlay.
- Grid/radial shortcut menu, action ordering, icon customisation.
- Back, Home, Recents, Screenshot, Lock, volume, brightness, flashlight,
  Settings, Notifications, Quick Settings and frequent-app actions.
- Quick app selection and persisted position/shape/size/opacity/edge/fade settings.
- Haptic settings and intensity/pattern implementation.
- Light/dark/system theme selection.

## Known risks / unverified items
- Back navigation uses delayed AccessibilityService.performGlobalAction after menu closure;
  timing and OEM behaviour require real-device validation.
- Accessibility service availability is user-controlled and cannot be assumed.
- Overlay foreground-service behaviour is subject to Android 12–16 and OEM restrictions.
- Camera, usage stats, write-settings and device-admin actions need permission-specific tests.
- Repository CI last inspected: successful AssistX build on 2026-11-29; not a current build of this branch.
- Existing unit/instrumentation tests have not yet been run against this branch.

## Preservation rules
- Do not alter main or remove legacy actions while Stage 1 is underway.
- Keep the original package ID until an explicit migration plan exists.
- Do not introduce Accessibility event monitoring.
- Do not claim hardware verification without a physical-device run.
