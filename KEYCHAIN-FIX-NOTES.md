# Glance Keychain fix for ad-hoc CI builds

**Rebuild with `GLANCE_ADHOC_KEYCHAIN`, then sign the app with
`glance/glance-adhoc.entitlements`.** Re-signing an old binary alone does not
change how it stores the session key. Prefer normal provisioned signing when
available.

## Why onboarding failed

Glance saves a 256-bit session key and an AES-GCM encrypted password, not the
plaintext password. The original session key used `SecAccessControl` with
`.userPresence`. On macOS this requires the data protection Keychain and an
authorized access group. CI built with `CODE_SIGNING_ALLOWED=NO`, then used
`codesign --force --deep --sign -` without entitlements. The missing Keychain
authorization explains `errSecMissingEntitlement` (`-34018`) during setup. It
does not indicate a wrong password or establish a Touch ID hardware failure.

`$(AppIdentifierPrefix)` in `glance/glance.entitlements` is an Xcode build
variable, not something `codesign` expands. A literal group would still need
authorization from a provisioning profile. Keep that template for Xcode; do
not embed it in an ad-hoc signature. See Apple TN3125 (provisioning profiles)
and TN3137 (macOS Keychain implementations).

## CI change

The workflow is external to this checkout. In the macOS job, add the Swift
condition to the build and append an **outer-app-only** signing pass after the
existing nested-code pass. Run from the repository root, before packaging:

```sh
set -e
xcodebuild -project glance.xcodeproj -scheme glance -configuration Release \
  -destination 'platform=macOS' -derivedDataPath "$PWD/build" \
  CODE_SIGNING_ALLOWED=NO \
  SWIFT_ACTIVE_COMPILATION_CONDITIONS='$(inherited) GLANCE_ADHOC_KEYCHAIN' build
APP="$PWD/build/Build/Products/Release/glance.app"
codesign --force --deep --sign - "$APP"
codesign --force --sign - --entitlements glance/glance-adhoc.entitlements "$APP"
codesign --verify --deep --strict --verbose=2 "$APP"
codesign -d --entitlements - --xml "$APP"
```

If CI already signs nested code individually from the inside out, keep that
instead of the first `--deep` pass. Never use `--deep` on the entitlements
pass or re-sign the app afterwards. Inspect the final signature: camera and
location should be enabled, with no `keychain-access-groups` or unexpanded
variables. Those two permissions do not grant Keychain access; the build flag
selects the compatible store.

## Storage and fallback policy

- **Provisioned (default):** `sessionKey` uses the data protection Keychain,
  `WhenUnlockedThisDeviceOnly`, and `.userPresence`. The encrypted password
  retains its original macOS Keychain routing for compatibility.
- **Ad hoc (opt-in):** Both accounts use the file-based Keychain under
  `com.jonathan.glance.adhoc`. `SecAccessCreate` starts the session key's
  restricted access list with no trusted apps. Expect a separate Keychain
  prompt after Mac authentication. Choose **Allow**, not **Always Allow**,
  which can persist trust. The encrypted blob uses the default app access
  list. These legacy controls do not provide team isolation or the
  `ThisDeviceOnly` guarantee. A rebuilt app may prompt again.
- **No automatic downgrade:** Both modes retain device-owner authentication
  before opening a new session. A failed add never retries the session key
  without access control. `WhenUnlockedThisDeviceOnly` alone would remove
  the user-presence check without fixing an unauthorized group. It does not
  apply to the file-based store.

`KeychainManager` uses the same class, service, account and store selection
for add, read, existence, update and delete. No query sets `kSecAttrAccessGroup`.
Data protection adds use the default group; searches can see authorized groups
only. The service name is not a group. Only `encryptedPassword` can be updated.
A duplicate key is not replaced, a failed existence check blocks key creation,
and removing an already absent item succeeds.

Switching builds does not migrate keys. If encrypted data is visible but its
key is not, try the original build and Mac before clearing anything. This build
cannot remove items in unauthorized groups and does not delete other services.
The encrypted face file is shared across signing modes.

## On-device verification

Use a disposable macOS account on the target without Touch ID or a Secure
Enclave. Keep manual password login available. Do not log passwords or keys.

- [ ] Verify the packaged app's signature as above. Grant Camera and
      Accessibility access. Optionally run the disposable-item smoke test in
      the README's **Ad-hoc CI builds** section.
- [ ] **Save:** Enroll one face, enter the test account's password and approve
      the Mac and Keychain prompts. Setup should finish without `-34018`.
- [ ] **Quit and relaunch:** Fully quit Glance, then open the same build.
      Cancel Mac authentication and deny Keychain access on separate attempts.
      Both must leave Glance off. Retry and authorize; the saved password and
      enrollment should remain available without setting them up again.
- [ ] **Lock and unlock:** With Glance on, lock the Mac and trigger a scan
      using the configured trigger. The enrolled face should unlock the Mac
      without a Keychain dialog at the lock screen.
- [ ] **Wrong face:** Lock again with the enrolled person out of frame. Have
      a consenting, unenrolled person trigger a scan. Confirm that scanning
      occurs, no password is entered and the Mac stays locked.
- [ ] **Update and remove:** Re-save the password, relaunch and repeat the
      positive test. Remove the test credentials and confirm both items are
      gone. Check English and Simplified Chinese errors for readable text
      without raw status codes. Test a provisioned build separately.

## Review status

Linux-only review: both XML plists parsed with Python `plistlib`. The Swift
changes were reviewed manually, including both conditional branches and their
callers. Session-key validation and error handling changed; device-owner
authentication, face recognition, thresholds, liveness and lock-screen unlock
decisions did not. Xcode compilation, signing, prompts and the checklist above
still require a Mac.
