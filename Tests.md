# Tests

All test scripts are in the `tests/` folder.

## Batch Test (No Camera / No GUI)

```bash
cd tests
python run_all.py
```

Tests: All imports, FPS, PIDModule, PlotModule, ColorModule, ArucoModule, VideoStabilizer

## Individual Tests

### No camera needed
```bash
python test_fps.py
python test_pid.py
python test_plot.py      # opens a window
python test_utils.py     # opens a window
```

### Webcam required
```bash
python test_hand_tracking.py       # finger count, distance, angle
python test_face_detection.py      # bounding box + 6 keypoints
python test_face_mesh.py           # 468 landmarks + blink + mouth
python test_pose.py                # 33 body landmarks + angle
python test_selfie_segmentation.py # background removal (color/blur)
python test_aruco.py               # ArUco marker detect + generate
python test_video_stabilizer.py    # side-by-side stabilization demo
python test_color.py               # HSV color tracking
```

### Tasks API (model auto-downloaded)
```bash
python test_gesture.py         # gesture recognition
python test_face_landmarker.py # 478 landmarks + expressions
python test_object_detector.py # 80-class object detection
```

## Controls (Camera Tests)

| Key | Action |
|---|---|
| `q` | Quit |
| `r` | Reset (VideoStabilizer) |
| `s` | Cycle smooth radius (VideoStabilizer) |
| `b` | Blur background (SelfiSegmentation) |
| `c` | Cycle color (SelfiSegmentation / ColorModule) |
| `t` | Toggle trackbar (ColorModule) |
| `g` | Show generated marker (ArUco) |
