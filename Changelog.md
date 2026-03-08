# Changelog

## v0.3.1 (2026-03-08)
- Add `tests/` folder with full test suite for all 18 modules
- Fix `Utils.findContours` return order and `drawContours` bug
- Fix `SelfiSegmentationModule.removeBG` — add `smooth` and `kernelSize` params for smoother edges using Gaussian mask blur + alpha blending
- Update README with Tests section and updated SelfiSegmentation example

## v0.3 (2026-03-08)

### New Modules
- `ArucoModule` — ArUco marker detection, 3D pose estimation, marker generation
- `DNNModule` — OpenCV DNN classifier (ONNX/TFLite/Caffe), no TensorFlow needed
- `VideoStabilizerModule` — Real-time video stabilization via Lucas-Kanade optical flow
- `GestureModule` — MediaPipe Tasks API GestureRecognizer (8 built-in gestures)
- `FaceLandmarkerModule` — MediaPipe Tasks API FaceLandmarker (478 landmarks + 52 blendshapes)
- `ObjectDetectorModule` — MediaPipe Tasks API ObjectDetector (80 COCO classes)

### Updated Modules
- `HandTrackingModule` — add `modelComplexity`, `findDistance3D()`, `findAngle()`, fix `fingersUp()` None return
- `FaceDetectionModule` — add `modelSelection`, expose 6 facial keypoints
- `FaceMeshModule` — add `refineLandmarks`, region constants, `getRegion()`, `blinkDetector()` (EAR), `mouthOpen()` (MAR)
- `PoseModule` — add smoothing, coordinate clamping, fix critical `[1:]` → `[1:3]` unpack bug
- `ColorModule` — fix `imgColor = [],` tuple bug, add `saveColor()`, `loadColor()`, `updateMulti()`
- `PIDModule` — fix `ptime` typo, add `iLimit` windup clamp, `reset()`, division-by-zero guard, remove circular import
- `FPS` — add `avgCount` rolling average buffer, fix bare `except`
- `SerialModule` — add `timeout` param, fix bare excepts, `getData()` returns `[]` on timeout
- `ClassificationModule` — fix Keras import for TF 2.16+, add `confidence` return, `verbose=0`
- `SelfiSegmentationModule` — fix positional arg deprecation

### Other
- Migrate `setup.py` from `distutils` to `setuptools`, add `extras_require`
- Add version ranges for all dependencies
- Add `.gitignore` with `.claude/`, `dist/`, models, IDE, logs
- Update `LICENSE.txt` year to 2026
- Complete README rewrite in English

## v0.2 and earlier
- Initial release with HandTracking, FaceDetection, FaceMesh, Pose, SelfiSegmentation, Classification, Serial, FPS, PID, Plot, Color, Utils
