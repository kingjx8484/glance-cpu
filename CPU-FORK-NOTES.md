# CPU fork: build and verification

## Summary

The target's GPU translation layer makes GPU inference unreliable.
`glance/InferenceComputePolicy.swift` checks `MLModel.availableComputeDevices`
for `.neuralEngine` once, regardless of CPU architecture. The fork changes
compute selection only, not recognition thresholds, liveness decisions,
credentials, Keychain access, or unlock logic.

| Path | Neural Engine present (upstream) | No Neural Engine |
| --- | --- | --- |
| ArcFace | `.cpuAndNeuralEngine` | `.cpuOnly` instead of `.all` |
| All five Vision requests | Vision chooses devices as before | Require CPU for every stage or do not submit the batch |
| Camera frames and crops | Core Image `.priorityRequestLow` | Request `.useSoftwareRenderer` |

This is a compute-selection policy, not a guarantee of zero GPU activity.
The app does not control how macOS composites windows, UI animations, or
camera previews. Verify actual execution on the translated GPU separately.

## Build

Use a Mac with Xcode 26+ and the macOS 15+ deployment target. From the
repository root, run `open glance.xcodeproj`, let Xcode resolve Sparkle,
select the `glance` scheme and **My Mac**, and choose a local signing team
if needed. Build with **Cmd+B** or run with **Cmd+R**. Xcode includes the
new policy file through the synchronized `glance/` group and compiles the
checked-in `glance/Models/ArcFace.mlpackage`; no Python conversion is needed.

For a compile-only check without configuring signing:

```sh
xcodebuild -project glance.xcodeproj -scheme glance -configuration Debug \
  -destination 'platform=macOS' CODE_SIGNING_ALLOWED=NO build
```

## Core ML at runtime

`glance/ArcFaceEmbedder.swift` has the app's only `MLModelConfiguration`.
`init()` sets `configuration.computeUnits` using the shared hardware check
and passes the configuration to `MLModel`.
`embedding(for:)` calls `model.prediction(from:)` without an override.

The pure `ArcFaceEmbedder.preferredComputeUnits(hasNeuralEngine:)` takes the
Boolean directly so the two branches can be tested on one machine.

## Run the compute-units tests

There is no Xcode test target. From the repository root on macOS 15+ with
Xcode 26+, compile the standalone test against the production sources:

```sh
xcrun swiftc -target "$(uname -m)-apple-macosx15.0" -o /tmp/compute_units_selftest \
  glance/InferenceComputePolicy.swift glance/ArcFaceEmbedder.swift \
  glance/FaceEmbedder.swift glance/FaceDetector.swift glance/FaceAligner.swift \
  glance/Liveness/LandmarkGeometry.swift tools/compute_units_selftest.swift \
  && /tmp/compute_units_selftest
```

Both cases run on either kind of Mac without a camera or model bundle. A
mismatch exits nonzero; success prints `Both compute-units tests passed.`

## Vision audit

Vision can choose the GPU independently of ArcFace. All batches go through
`InferenceComputePolicy.perform(_:with:)`. With a Neural Engine it passes
requests straight to the original handler. Without one, it requires a main
stage, selects a CPU from `supportedComputeStageDevices` for every reported
stage, and checks `computeDevice(for:)` after `setComputeDevice(_:for:)`.
It does not use the deprecated `usesCPUOnly` flag.

A failed query, missing main stage, missing CPU, or failed assignment stops
the whole batch before `handler.perform`. There is no automatic-device retry.
Detection and feature-print errors propagate. The bezel detector keeps its
existing error behavior: it returns `.none`, so an unsupported request means
no bezel evidence for that frame. Verify this request succeeds on the target.

All three request sites use `VNImageRequestHandler` with `options: [:]`.
There are no `VNCoreMLRequest` or `VNCoreMLModel` uses.

| Site | Finding and decision |
| --- | --- |
| `glance/FaceDetector.swift:39` | Apply the policy to `VNDetectFaceRectanglesRequest` before detection. |
| `glance/FaceDetector.swift:46` | Apply it to both `VNDetectFaceCaptureQualityRequest` and `VNDetectFaceLandmarksRequest` after setting `inputFaceObservations`. They still run together. |
| `glance/FaceEmbedder.swift:49` | Apply it to the fallback `VNGenerateImageFeaturePrintRequest`, which does not use ArcFace's model configuration. |
| `glance/Liveness/DeviceBezelDetector.swift:41` | Submit `VNDetectRectanglesRequest` through the policy. Rectangle thresholds, observation limits, and liveness decisions are unchanged. |
| `glance/FaceAligner.swift` | Reads existing Vision landmarks and warps or resizes with Core Graphics. No Vision request to configure. |
| `glance/Liveness/LandmarkGeometry.swift` and `glance/Liveness/LivenessFeatures.swift` | Consume existing landmarks. The latter calls `DeviceBezelDetector`; no other liveness code creates a Vision request. Glare extraction uses Core Graphics. |

## Other compute settings

- `glance/CameraManager.swift:582` creates both frame and crop contexts. Low priority alone did not prevent GPU rendering. Without a Neural Engine both now request software rendering. Apple notes that `.useSoftwareRenderer` has no effect on platforms without OpenCL support, so check the renderer on the target.
- `tools/convert_arcface.py:125` passes `compute_units=ct.ComputeUnit.ALL` to `ct.convert`. This is conversion tooling, not the app's runtime configuration. Model preparation (line 77) and the ONNX side of parity verification (line 153) use `CPUExecutionProvider`.

## Remaining on-device checks

1. Build and run the standalone tests above. In a signed Debug build, confirm
   the bundled ArcFace model loads rather than silently using the fallback.
2. On the target, inspect `hasNeuralEngine == false` and the loaded model's
   `configuration.computeUnits == .cpuOnly`. Run face detection, alignment,
   and embedding with the camera. Check frame and crop output for artifacts.
3. Break at `handler.perform` in the policy. Confirm `.cpu` for every stage
   of each request, including the bezel detector. Exercise the feature-print
   fallback separately in a debug harness. Check that a failed device query
   or unsupported stage never reaches the handler.
4. Profile sustained scans in Instruments for inference GPU work, frame/crop
   rendering, CPU load, latency, and dropped frames. Distinguish display and
   preview rendering from inference. Confirm the bezel request returns results
   on a known rectangle test frame, not just that the app keeps scanning.
5. On a Neural Engine Mac, compare with upstream: `.cpuAndNeuralEngine`, no
   Vision device overrides, the original low-priority camera contexts, and
   comparable face detection, embeddings, and scan timing.
