# PUNCHX

**One app. Assistant + animated notifications.**

PUNCHX unifies the native floating-assistant foundation from AssistX with the animated notification-character engine from PullNotify.

## Unified source lineage
- Floating assistant, customizable orb, radial shortcut menu, action execution, haptics, settings and accessibility foundation: [Flux-assist-](https://github.com/puttishiva147/Flux-assist-)
- Notification listener, selected-app filtering, character registry, procedural character renderer and cue overlay: [Punchoo](https://github.com/puttishiva147/Punchoo)

## Product scope
- Floating assistant overlay with shape, style, size, opacity and position controls.
- Shortcut menu layouts including radial orbit and grid-style presentation.
- Customizable shortcut symbols and supported Android system actions.
- Accessibility-backed Back, Home, Recents, Screenshot and Lock actions where Android permits.
- Notification listener gated by Android's explicit notification-access settings.
- Selected-app filtering and animated character cues.
- Character pull animation states: idle, enter, grab, pull, struggle, success and release.
- Cue overlay permission and notification click-through handling.
- Reduced-motion-aware animation and user-controlled permissions.

## Important implementation notes
The notification engine source has been integrated under `com.punchx.notifications` and the notification-listener service is registered in the manifest. The existing assistant UI and service remain the base. This branch is an integration build, not yet a release-certified product. Version target: 2.0.0 (version code 9). Full device-level validation remains required.

Notification listener access and display-over-other-apps are special permissions that users must explicitly enable in Android Settings. Android/OEM background limits can affect overlay uptime. Notification text should not be persisted; only app label and event time may be retained for the recent-event summary. Validate that behaviour during testing.

## Build
Use Android Studio with Android SDK 36:
```bash
./gradlew assembleDebug
./gradlew testDebugUnitTest
```

## Branch
Current rebuild branch: `punchx-full-rebuild`
