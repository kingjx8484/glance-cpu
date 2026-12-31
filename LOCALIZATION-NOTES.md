# Glance localization

English (`en`) is the source language. Simplified Chinese (`zh-Hans`) has a nonempty translation for **412 of 412 catalog entries**. Counts are unique keys per catalog, not the number of times a label appears.

| Catalog | zh-Hans | Contents |
| --- | ---: | --- |
| `glance/Localizable.xcstrings` | 409/409 | Onboarding, settings, Face Lab, menu bar, notch accessibility labels, notifications, prompts, and user-visible errors |
| `glance/InfoPlist.xcstrings` | 3/3 | Camera and both location usage descriptions |

Brand and model names and language-neutral formats can be identical in both languages. User-entered names, network and device names, identifiers, and diagnostic logs are not translated. macOS and Sparkle supply their own interface text.

## How it works

SwiftUI looks up literal labels such as `Text("Permissions")` in `Localizable`. For AppKit, custom controls accepting `String`, and interpolated messages, the app uses `String(localized:)` before passing the text to the UI. `GlanceDisplayText.swift` handles authentication labels and error presentation without changing credential storage or unlock decisions.

Of the 409 UI keys, 373 come from literal or interpolated strings and 36 are marked `manual` for runtime lookups such as `NSLocalizedString` on a stored pose label. Only the displayed label is translated, not the stored value.

Both catalogs are explicit resources of the `glance` target. The synchronized `glance` folder excludes them from automatic membership so Xcode processes each once. `InfoPlist.xcstrings` produces the localized `InfoPlist.strings` resources; do not add a second copy under `zh-Hans.lproj`.

## Adding strings

1. Use an English literal in a localizing SwiftUI initializer, or `String(localized: "…")` for a `String` value. Localize the whole message, not separate sentence fragments. Leave user input and identifiers out of the lookup key.
2. Build in Xcode to extract the key, then enter the Simplified Chinese translation in `Localizable.xcstrings`. If a runtime lookup cannot be extracted, add its possible keys manually and set `extractionState` to `manual`.
3. Preserve format specifiers in order, including their types and escaped percent signs. For example, `String(localized: "Delete \(identity.name)")` uses `Delete %@` → `删除“%@”`. Do not replace `%lld` with `%d` or `%%` with `%`.
4. If one English word has different meanings, use a distinct key and English default. The distance label uses `String(localized: "Close (distance)", defaultValue: "Close")` → `近`, while the close action uses `Close` → `关闭`.
5. For a new privacy prompt, set the English usage description in both target build configurations and add the matching `NS…UsageDescription` key with English and Chinese values in `InfoPlist.xcstrings`.

## Verification

Run these syntax checks from the repository root:

```sh
python3 -m json.tool glance/Localizable.xcstrings >/dev/null
python3 -m json.tool glance/InfoPlist.xcstrings >/dev/null
git diff --check
```

JSON parsing alone does not reject duplicate keys. The initial review also checked for duplicates at every level, verified nonempty `zh-Hans` values with state `translated`, and compared the ordered format tokens in all 52 formatted entries. Update the counts above when adding or removing keys.

On macOS, build and run the `glance` scheme in English and Simplified Chinese. Check onboarding, settings, menu and VoiceOver labels, and permission prompts. Verify long names and formatted values in the compact notch and menu layouts. The Linux review did not include an Xcode build or visual testing.
