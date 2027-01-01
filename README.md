# Glance CPU fork (patches)

Patches against [jonnyoo/glance](https://github.com/jonnyoo/glance) (MIT)
at commit `2e85c53`, for arm64 Mac-compatible machines with no Apple Neural
Engine, no Touch ID, and no notch, where GPU inference goes through a
translation layer and is unreliable.

- `patches/0001-*.patch` — CPU-only inference when no Neural Engine is
  present: ArcFace `.cpuOnly`, Vision requests pinned to CPU per compute
  stage, software-rendered camera frames. Machines with a Neural Engine
  keep upstream behavior. See `CPU-FORK-NOTES.md`.
- `patches/0002-*.patch` — password fallback wording/flow without Touch ID,
  notchless floating-pill overlay, safe defaults. See `ADAPT-NOTES.md`.

CI clones upstream at the pinned commit, applies the patches, builds with
Xcode, ad-hoc signs, and publishes a zip on the Releases page.

Local build:

```sh
git clone https://github.com/jonnyoo/glance.git
cd glance && git checkout 2e85c53
git am ../patches/*.patch
xcodebuild -project glance.xcodeproj -scheme glance -configuration Release \
  -destination 'platform=macOS' CODE_SIGNING_ALLOWED=NO build
```
- `patches/0003-*.patch` — Simplified Chinese localization, 412 strings.
  See `LOCALIZATION-NOTES.md`.
