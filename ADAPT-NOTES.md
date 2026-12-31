# Glance stage 2: compatibility review

## Summary

**9 findings addressed or already supported; 4 deferred.** The target is an
arm64 Mac-compatible machine with no Touch ID, Secure Enclave or notch and a
standard front camera. The comparison is against the stage 1 build `ae7ea07`;
its CPU policy (`CPU-FORK-NOTES.md:5`) is separate from these changes. References
below point to the stage 2 working tree.

The existing macOS password path remains available. Stage 2 checks the result
explicitly, names the available authentication method and uses a floating pill
when no valid notch is reported. Normal Touch ID and notch operation retain
the upstream authentication policy, geometry and scan decisions. Help text and
invalid-display handling are intentionally different. No desktop-specific lock
default needed changing. **First device check:** confirm password setup and
protected Keychain readback after relaunch on the actual target.

Severity describes impact: **High** blocks setup or use, **Medium** can stop a
feature or select the wrong device, **Low** is guidance or usability, **Info**
means the existing path fits. **Fixed** includes requirements the code already
met. **Deferred** means no change was justified without more evidence or a
separate product decision. These statuses do not imply on-device testing.

## 1. LocalAuthentication and Keychain

**Info — Fixed: Mac password fallback.** The shared session authorization entry point is
`glance/SecureCredentialManager.swift:126`: an existing session returns early;
otherwise `LAContext` evaluates `.deviceOwnerAuthentication` (line 130). Launch
and Settings go through `glance/glanceApp.swift:381` and `glance/POCController.swift:46`.
Enrollment, setup, Your Face and Face Lab call the same gate directly
(`glance/Onboarding/OnboardingController.swift:286`, `glance/Onboarding/OnboardingController.swift:1331`,
`glance/Settings/Pages/YourFaceSettingsPage.swift:249`, `glance/FaceLabController.swift:132`).
The existing policy lets macOS offer the account password without biometrics.
The call now explicitly requires a `true` result before any session-key access.
Neither cancellation nor a failed evaluation starts a second prompt or unlocks
the session. Biometry availability affects text only, never enrollment or access.

**High if unsupported — Deferred: protected Keychain verification.**
`glance/SecureCredentialManager.swift:136` reads with the authenticated context;
line 150 creates a 256-bit `SymmetricKey` on first use and line 160 reads it back
before caching it. `glance/KeychainManager.swift:54` passes the context to a
generic-password query; `glance/KeychainManager.swift:145` uses
`kSecAttrAccessibleWhenUnlockedThisDeviceOnly` with `.userPresence`. Apple's
`LAPolicy.deviceOwnerAuthentication` and `SecAccessControlCreateFlags.userPresence`
documentation allows password authentication without enrolled biometrics. The app
does not request a Secure Enclave key or token. That does not prove this target's
OS and signing configuration support the whole transaction. Policy errors are
collapsed to one failure (`glance/SecureCredentialManager.swift:131`); enrollment-only
flows return `false` without an explanation (`glance/Onboarding/OnboardingController.swift:289`).
This needs a signed build on the target. If a failure is reproduced, distinguish
unavailable authentication from cancellation in the UI. Do not replace an existing
key or retry unprotected. No Keychain changes were made.

**Low — Fixed: wording no longer requires Touch ID.**
`glance/SecureCredentialManager.swift:119` uses `LAEnvironment` only to label the
method: “Touch ID” when usable and “your Mac password” otherwise. See the menu (`glance/glanceApp.swift:423`),
idle notice (`glance/SessionAutoLocker.swift:71`), locked-state messages
(`glance/POCController.swift:114`, `glance/SecureCredentialManager.swift:25`,
`glance/SecureFaceStore.swift:17`) and setup guidance (`README.md:70`, `README.md:76`,
`README.md:90`, `README.md:166`).
The security comparison at `glance/Onboarding/OnboardingStepViews.swift:111` is
not a hardware requirement.

## 2. NotchOverlay on a notchless display

**Info — Fixed: validate the cutout before choosing a notch.**
`glance/NotchOverlay/NotchGeometry.swift:237` now requires a positive finite top
inset, two nonempty auxiliary regions and a positive finite gap narrower than the
display. Missing or invalid data yields the existing `.pill`, not a screen-wide
notch. Valid notch dimensions use the original formula. Unpinned selection uses
the same check, then `NSScreen.main` (line 277). The closed pill is 80 × 24 pt,
3 pt below the top edge; the full scan is 160 × 160 pt (line 43). The window is
centered on the screen's top edge (`glance/NotchOverlay/NotchWindowController.swift:181`).
Arming docks the pill; disarming slides it away (`glance/NotchOverlay/NotchOverlayController.swift:123`).
Onboarding has pill-specific sizing (`glance/Onboarding/OnboardingMetrics.swift:55`)
and receives the style from `glance/NotchOverlay/NotchOverlayView.swift:330`.

**Medium, conditional — Fixed: setup with a disconnected display pin.** A fresh
install has no pin (`glance/Settings/GlanceSettings.swift:394`). The final review
separated the temporary camera-display override and last-resort first screen into
`onboardingScreen()` (`glance/NotchOverlay/NotchGeometry.swift:258`). Setup can use
the main or first connected screen if a saved pin is missing. The window selects
its mode **before** measuring and priming (`glance/NotchOverlay/NotchOverlayController.swift:288`).
Sizing and repositioning use the same resolver (`glance/NotchOverlay/NotchWindowController.swift:103`,
line 182), as do step sizing (`glance/Onboarding/OnboardingController.swift:327`)
and the intro sweep (`glance/Onboarding/IntroSweepWindowController.swift:24`).
Arming and standalone previews reset the mode (controller lines 127 and 268).
Setup does not clear the pin. The regular resolver (`glance/NotchOverlay/NotchGeometry.swift:267`)
still returns `nil` when the pin is disconnected, so neither automatic nor Space
triggers can use the setup fallback
(`glance/FaceUnlockCoordinator.swift:142`, `glance/FaceUnlockCoordinator.swift:237`).
Use General → Display on → Main display to clear a stale pin
(`glance/Settings/Pages/GeneralSettingsPage.swift:249`).

**Low — Fixed: retry instructions follow the display.** Hover activates the visible panel
in either style (`glance/NotchOverlay/NotchOverlayView.swift:365`), subject to
`retryOnHover` (`glance/NotchOverlay/NotchOverlayController.swift:383`). Settings
uses “Retry on hover” without a notch (`glance/Settings/Pages/GeneralSettingsPage.swift:241`).
Failure messages name the pill or notch and omit the hint if the overlay or retry
is disabled (`glance/FaceUnlockCoordinator.swift:368`). Retry logic is unchanged.

## 3. Session auto-lock and Trusted Places

**Low — Fixed: explain Glance session inactivity.** The default
is 30 days; options are 7, 14, 30 days or Never (`glance/Settings/GlanceSettings.swift:13`,
`glance/Settings/GlanceSettings.swift:398`). Caching the key and successfully reading
the stored password reset the clock, not typing or moving the mouse
(`glance/SecureCredentialManager.swift:71`, `glance/SecureCredentialManager.swift:204`).
`glance/SessionAutoLocker.swift:18` checks at initialization, every five minutes
and on system wake; elapsed sleep counts. It locks Glance, not macOS (line 47).
An always-on machine needs no lid event. Regular use can keep the session active
indefinitely; even Never does not survive relaunch (`glance/glanceApp.swift:378`).
The slider help (`glance/Settings/Pages/PasswordSettingsPage.swift:105`) and
`README.md:90` now explain the timer. No default or stored preference changed:
defaulting to Never would weaken idle protection, not fix a laptop dependency.

**Low — Fixed: explain immediate scanning on lock.** Wake and lock are both
selected by default, Space is not (`glance/Settings/GlanceSettings.swift:369`).
Screen lock, screensaver stop, display wake and system wake are observed without
a lid sensor (`glance/LockMonitor.swift:61`, `glance/LockMonitor.swift:92`).
`glance/FaceUnlockCoordinator.swift:170` can auto-scan while the person who just
locked the Mac is still facing the camera. This does not lock the Glance session.
Pill onboarding explains On lock (`glance/Onboarding/OnboardingStepViews.swift:751`);
`README.md:77` explains wake-only selection. Trigger defaults and saved choices are unchanged.

**Medium, opt-in only — Fixed: explain an empty Places configuration.** Places
and its lock-screen notice default **off**, both rule lists empty
(`glance/Settings/GlanceSettings.swift:411`). Off means `.notRequired`. After
Location authorization, turning it on immediately tries to trust the current SSID
(`glance/Places/PlacesMonitor.swift:132`, lines 162 and 176). CoreWLAN can return
no SSID; Ethernet isn't a rule (`glance/Places/PlacesMonitor.swift:264`). Without
a matching SSID or sufficiently accurate saved location, Glance pauses. Missing
permission and pending checks also block scans (`glance/Places/PlacesMonitor.swift:66`,
lines 395 and 420; `glance/FaceUnlockCoordinator.swift:155`). System sleep clears
both signals; wake refreshes them, while display-only wake refreshes the SSID
(`glance/Places/PlacesMonitor.swift:315`). When authorized but no rules exist,
Settings explains the pause and points to the existing controls
(`glance/Settings/Pages/PlacesSettingsPage.swift:171`, lines 156, 276 and 305).
No network is implicitly trusted for having a wired connection. The gate still
fails closed, including the final pre-unlock check (`glance/FaceUnlockCoordinator.swift:498`).

## 4. Camera selection

**Info — Fixed (already supported): a single standard camera.** All three saved IDs start unset
(`glance/Settings/GlanceSettings.swift:400`). Discovery includes built-in wide-angle,
external and Continuity video devices with `.unspecified` position; no name or
`.front` requirement. Disconnected and suspended devices are skipped, as is
Continuity while locked (`glance/CameraDeviceCatalog.swift:40`, line 68).
Onboarding, preview, Face Lab and scans all start `CameraManager`
(`glance/Onboarding/OnboardingController.swift:775`, `glance/Settings/Pages/CameraSettingsPage.swift:114`,
`glance/FaceLabController.swift:107`, `glance/FaceUnlockCoordinator.swift:307`).
It rediscovers at attachment (`glance/CameraManager.swift:228`, `glance/CameraDeviceCatalog.swift:78`).
No changes needed for a sole usable camera; permission and availability checks remain in place.

**Medium, multiple cameras — Deferred: “System default” is a display heuristic.**
`glance/CameraDeviceCatalog.swift:54` classifies `NSScreen.main` (unknown means
built-in), not the pinned overlay display. Line 86 tries the corresponding display
override, then the global ID. Line 103 ranks usable devices: built-in first on a
built-in screen, external first otherwise, Continuity last. `AVCaptureDevice.default(for: .video)`
is consulted only for an empty candidate list. Another webcam can therefore win
over the system front camera even with “System default” selected
(`glance/Onboarding/OnboardingControls.swift:112`, `glance/Settings/Pages/CameraSettingsPage.swift:139`).
Changing priority could silently switch cameras on existing Macs. If a multi-camera
change is requested, after explicit IDs prefer a usable non-Continuity system video
default before the heuristic. Label an unset display override “Use default camera”
since it inherits the global choice. Selecting the front camera explicitly already
works if the corresponding display override is clear.

**Low — Deferred: onboarding can describe a different camera from capture.**
`glance/Onboarding/OnboardingController.swift:875` labels the global choice or
fallback; lines 901 and 912 use that choice to pin a built-in camera to a built-in
screen only with multiple displays. This skips display overrides and can use a
stale ID. This needs multi-display testing alongside the selection policy above;
the target's single-camera path does not require a new resolver. A follow-up can
use the capture resolver for the effective label and temporary pin.

**Medium, conditional — Deferred: built-in camera format recovery.**
`glance/CameraManager.swift:333` selects a custom capture format. After no first
frame, the watchdog retries but excludes `.builtInWideAngleCamera` from conservative
format recovery (`glance/CameraManager.swift:401`, lines 412 and 423). No such
failure is confirmed on this camera. Only consider a conservative retry after
reproducing repeated no-frame starts; changing capture quality is outside this fix.

## Final self-review

Manual Swift and source-diff review on Linux, **not** a build or hardware test.

- **Upstream parity:** usable Touch ID retains the Touch ID label. Valid notch
  screens keep the original width calculation, height, position, animation and
  hover action. Only the status text changed in the recognition coordinator.
  Triggers, idle expiry, Places decisions, camera selection, thresholds, liveness
  and the authoritative lock checks are unchanged from stage 1.
- **Credentials:** one owner-authentication evaluation, no biometric prerequisite.
  A false result or error stops before the session-key lookup. The same context is
  used for existing-key and first-write readback. The missing-key guard remains
  (`glance/SecureCredentialManager.swift:145`). Keychain service/accounts, access
  group, `.userPresence`, device-only accessibility, AES-GCM and encrypted face
  storage are unchanged. No new secret storage, logging or migration. Lock-screen
  use still requires an open Glance session and a live lock check
  (`glance/FaceUnlockCoordinator.swift:508`, `glance/POCController.swift:139`).
- **Swift:** checked changed call sites, optional screen/biometry handling and
  access levels against the macOS 15 deployment target and main-actor default
  (`glance.xcodeproj/project.pbxproj:204`, line 301). `LocalAuthentication` is
  imported where `LAEnvironment` and `LAContext` are used. The method label is
  `nonisolated` for notification callbacks and error descriptions. AppKit screen
  selection stays on the main actor; the shared geometry getter and presentation
  method are module-visible, while the window's mode and target remain private.
  The build must still confirm type checking and SDK integration.

### Deferred items

1. **Protected Keychain readback:** requires the signed target build. A failure
   is a release blocker for that device, not a reason to remove access control.
2. **Multi-camera priority:** changing the display heuristic could switch an
   existing user's camera. Test with a second webcam before choosing a policy.
3. **Picker versus capture:** compare display-specific overrides, stale IDs and
   the onboarding label on multiple displays before changing the resolver.
4. **Built-in format recovery:** reproduce a repeated no-frame start before
   changing the capture format or retry behavior.

## On-device verification (pending)

Use a dedicated local test account with a known working Mac password. Keep a
known-good, equivalently signed stage 1 app available. Build and run a **signed**
`glance` scheme on the target and a notched Touch ID Mac; use the same signing
team, bundle ID and Keychain access group across builds on each machine. Test an
already logged-in account's lock screen, not FileVault or initial login. Record
pass/fail and non-sensitive error codes only, never passwords, face data or keys.

1. **Enrollment and cancellation.** Grant Camera and Accessibility. Confirm the
   front-camera preview and complete the guided poses. On the password step,
   cancel the separate macOS prompt once: setup must not complete. Retry and
   authenticate with the Mac password. On the comparison Mac, test Touch ID and
   the system password option separately. Finish setup with liveness enabled.
   Quit and relaunch; cancel once and confirm Glance stays off. Turn it back on
   and verify the same enrollment is available without re-entering it.
2. **Lock-screen unlock.** With Glance on, Places off and On lock selected, lock
   the Mac while out of view. Present the enrolled live face. Expect one unlock,
   camera stop and overlay dismissal. Check the floating pill on the target and
   normal notch on the comparison Mac. Repeat with Minimal and Original styles.
   With Glance turned off, locking must not start a scan; unlock manually.
3. **Wake.** Select only On wake, lock and let the display sleep. Wake it while
   still locked and confirm one scan starts with fresh frames. Repeat after
   system sleep. A short sleep should not expire a recent Glance session. Check
   that the camera stops after success or timeout and the next wake still works.
4. **Wrong face and no face.** With auto-retry off and the enrolled person out
   of frame, have a consenting unenrolled person face the camera. Repeat with
   nobody in view. The Mac must stay locked, with no password submission. Check
   failure or timeout, hover retry when enabled, and manual password recovery.
   Stop testing and turn Glance off if an unexpected unlock occurs.
5. **Other gates.** If available, pin a second display and disconnect it. Setup
   must remain visible; a new locked scan must not start on another display.
   Restore Main display. Check that Places is initially off; with it enabled and
   no matching rule, expect a pause, not a session lock. Restore test settings.

### Rollback and verification

1. Unlock macOS manually, turn Glance off and **Quit** it. Restore the previous
   signed app at the same path. If rebuilding, use `ae7ea07` in a separate
   checkout with the same signing identity and entitlements. Do not run both
   copies, remove the password, clear app data or delete Keychain items.
2. Launch the prior build, authenticate normally and confirm the saved face and
   preferences are still present. Recheck Camera and Accessibility permissions;
   repeat a normal lock/unlock and a wrong-face rejection. No data conversion or
   preference migration is required by stage 2.
3. If the prior build cannot read the session key, quit it and use the Mac
   password. Check the build identity and Keychain access group before retrying;
   leave the encrypted data intact.
