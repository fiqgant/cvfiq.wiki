# Quick Start

## The Simplest Possible Program

```python
import cvfiq

hand = cvfiq.hand()

def process(img):
    hands, img = hand.findHands(img)
    return img

cvfiq.run(process)
```

`cvfiq.run()` handles everything: opens the camera, calls your function every frame, shows FPS, and exits when you press `q`.

---

## Using `cvfiq.Camera` (manual control)

```python
import cvfiq

hand = cvfiq.hand(maxHands=1)

with cvfiq.Camera(0, showFPS=True, title="Hand Demo") as cam:
    for img in cam:
        hands, img = hand.findHands(img)
        cam.show(img)
```

---

## Face Detection

```python
import cvfiq

detector = cvfiq.face()

def process(img):
    img, bboxs = detector.findFaces(img)
    if bboxs:
        cvfiq.circle(img, bboxs[0]["center"], 5, (255, 0, 255), cvfiq.FILLED)
    return img

cvfiq.run(process)
```

---

## Background Removal

```python
import cvfiq

seg = cvfiq.segment()

def process(img):
    return seg.removeBG(img, imgBg=(0, 255, 0), smooth=True)

cvfiq.run(process)
```

---

## Gesture Recognition *(model auto-downloaded)*

```python
import cvfiq

detector = cvfiq.gesture()  # downloads model on first run

def process(img):
    gestures, img = detector.findGestures(img)
    for g in gestures:
        print(g["gesture"], g["score"])
    return img

cvfiq.run(process)
```

---

## All Detectors at Once

```python
import cvfiq

hand = cvfiq.hand(maxHands=1)
face = cvfiq.face()
body = cvfiq.pose()
seg  = cvfiq.segment()

def process(img):
    hands, img = hand.findHands(img)
    img, bboxs = face.findFaces(img)
    img        = body.findPose(img)
    img        = seg.removeBG(img, imgBg=(0, 200, 0))
    return img

cvfiq.run(process, title="cvfiq Demo")
```

---

## `cvfiq.run()` Parameters

| Parameter | Default | Description |
|---|---|---|
| `fn` | — | Function that receives `img` and returns processed `img` |
| `source` | `0` | Camera index or video file path |
| `title` | `"cvfiq"` | Window title |
| `showFPS` | `True` | Overlay FPS counter |
| `quitKey` | `'q'` | Key to exit |
| `width` / `height` | `None` | Set camera resolution |
