# Installation

## Basic Install

```bash
pip install cvfiq
```

## With Optional Dependencies

For `ClassificationModule` (Teachable Machine models), choose one:

```bash
pip install cvfiq[keras]        # standalone Keras
pip install cvfiq[tensorflow]   # TensorFlow
```

## From Source

```bash
git clone https://github.com/fiqgant/cvfiq.git
cd cvfiq
pip install -e .
```

## Conda Environment

```bash
conda create -n cv python=3.10
conda activate cv
pip install cvfiq
```

## Verify Installation

```python
import cvfiq
print(dir(cvfiq))
```

## Tasks API Model Files

Three modules require model files that are **auto-downloaded** when you run their test scripts:

| Module | Model File | Size |
|---|---|---|
| `GestureModule` | `gesture_recognizer.task` | ~8 MB |
| `FaceLandmarkerModule` | `face_landmarker.task` | ~8 MB |
| `ObjectDetectorModule` | `efficientdet_lite0.tflite` | ~4 MB |
