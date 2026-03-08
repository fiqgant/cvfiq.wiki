# Modules

All detectors can be created with a single line using the shorthand API.

```python
import cvfiq
from cvfiq import cv2  # cv2 is bundled — no separate install needed
```

> **Tip:** Shorthand functions accept the same parameters as the full class constructors.
> **Tasks API models** (`gesture`, `landmarker`, `detector`) are auto-downloaded on first use — no manual download required.

---

## MediaPipe Solutions

### HandTrackingModule
```python
import cvfiq

detector = cvfiq.hand(maxHands=2, detectionCon=0.8, modelComplexity=1)
hands, img = detector.findHands(img, draw=True)

# hands[0] keys: lmList, bbox, center, type
fingers = detector.fingersUp(hands[0])                              # [0/1 x5]
dist, info, img = detector.findDistance(lmList[4], lmList[8], img) # 2D distance
dist3d = detector.findDistance3D(lmList[4], lmList[8])             # 3D distance
angle  = detector.findAngle(lmList[5], lmList[9], lmList[13])
```

### FaceDetectionModule
```python
import cvfiq

detector = cvfiq.face(minDetectionCon=0.75, modelSelection=0)
img, bboxs = detector.findFaces(img)

# bboxs[0] keys: id, bbox, score, center, keypoints
# keypoints: rightEye, leftEye, nose, mouth, rightEar, leftEar
```

### FaceMeshModule
```python
import cvfiq
from cvfiq.FaceMeshModule import FaceMeshDetector  # needed for region constants

detector = cvfiq.mesh(maxFaces=2, refineLandmarks=True)
img, faces = detector.findFaceMesh(img)

# 468 landmarks per face
region = detector.getRegion(faces[0], FaceMeshDetector.LEFT_EYE)
blink  = detector.blinkDetector(faces[0])   # {"left": bool, "right": bool, ...}
mouth  = detector.mouthOpen(faces[0])       # {"open": bool, "ratio": float}
```

### PoseModule
```python
import cvfiq

detector = cvfiq.pose(smooth=True, smoothAlpha=0.5)
img = detector.findPose(img)
lmList, bboxInfo = detector.findPosition(img)

# 33 body landmarks
angle = detector.findAngle(img, 11, 13, 15)   # shoulder-elbow-wrist
```

### SelfiSegmentationModule
```python
import cvfiq

seg    = cvfiq.segment(model=1)  # 0=general, 1=landscape
imgOut = seg.removeBG(img, imgBg=(0,255,0), threshold=0.1, smooth=True, kernelSize=11)
# imgBg can be a color tuple or another image array
```

---

## MediaPipe Tasks API

> Model files are **auto-downloaded** on first use. Just call `cvfiq.gesture()`, `cvfiq.landmarker()`, or `cvfiq.detector()` — no manual download needed.

### GestureModule
```python
import cvfiq

detector = cvfiq.gesture()  # auto-downloads model if not present
gestures, img = detector.findGestures(img)

# gestures[0] keys: gesture, score, hand, lmList
# Gestures: Thumb_Up, Thumb_Down, Victory, Open_Palm,
#           Closed_Fist, Pointing_Up, ILoveYou, None
```

### FaceLandmarkerModule
```python
import cvfiq
from cvfiq.FaceLandmarkerModule import FaceLandmarker  # needed for blendshape constants

detector = cvfiq.landmarker(maxFaces=1, outputBlendshapes=True)  # auto-downloads model if not present
faces, img = detector.findFaces(img)

smiling     = detector.isSmiling(faces[0])
blink_left  = detector.isBlinking(faces[0], eye='left')
blink_right = detector.isBlinking(faces[0], eye='right')
mouth_open  = detector.isMouthOpen(faces[0])
expression  = detector.getExpression(faces[0])
jaw_score   = detector.getBlendshape(faces[0], FaceLandmarker.JAW_OPEN)
```

### ObjectDetectorModule
```python
import cvfiq

detector = cvfiq.detector(maxResults=5, scoreThreshold=0.4)  # auto-downloads model if not present
objects, img = detector.findObjects(img)

people = detector.getObjectsByLabel(objects, 'person')
count  = detector.countObjects(objects, 'person')
# objects[0] keys: label, score, bbox (x,y,w,h), center (cx,cy)
```

---

## OpenCV Modules

### ArucoModule
```python
import cvfiq

detector = cvfiq.aruco(dictType='DICT_4X4_50')
markers, img = detector.findMarkers(img)
# markers[0] keys: id, corners, center

poses, img = detector.estimatePose(img, markers, markerSize=0.05)
# poses[0] keys: id, distance (meters), rvec, tvec

marker_img = detector.generateMarker(markerId=1, size=200)
```

### DNNModule
```python
import cvfiq

clf = cvfiq.dnn('model.onnx', 'labels.txt', imgSize=(224, 224))
clf.useGPU()  # enable CUDA if available

scores, index, confidence = clf.getPrediction(img)
topK = clf.getTopK(img, k=3)   # [("cat", 0.92), ...]
```

### VideoStabilizerModule
```python
import cvfiq

stab = cvfiq.stabilizer(smoothRadius=15, maxCorners=200, border='black')
# border: 'black', 'replicate', 'reflect'

imgStab = stab.stabilize(img)
score   = stab.getSmoothness()  # 0.0 (shaky) to 1.0 (smooth)
stab.reset()                    # reset when switching source
```

---

## New Modules

### QRModule
```python
import cvfiq

scanner = cvfiq.qr()
codes, img = scanner.findCodes(img)
# codes[0] keys: data, type, corners, center
```

### MotionModule
```python
import cvfiq

detector = cvfiq.motion(threshold=500, history=200, detectShadows=True)
detected, regions, img = detector.findMotion(img)
# regions[0] keys: bbox (x,y,w,h), center, area
```

### TrackerModule
```python
import cvfiq

tracker = cvfiq.tracker(algo='CSRT')  # CSRT (default), KCF, MIL, MOSSE
bbox    = tracker.select(img)         # open ROI selector, returns (x,y,w,h)
tracker.init(img, bbox)               # initialize manually
success, bbox, img = tracker.update(img)
tracker.reset()
```

### OCRModule *(requires pytesseract)*
```python
import cvfiq

reader = cvfiq.ocr(lang='eng', minConf=50)
texts, img = reader.findText(img)
# texts[0] keys: text, confidence, bbox, center
raw = reader.readText(img)   # returns plain string
```

### DepthModule *(model auto-downloaded)*
```python
import cvfiq

estimator = cvfiq.depth()
depthMap, colorized = estimator.findDepth(img)
# depthMap: normalized float32 array
# colorized: COLORMAP_MAGMA visualization
```

### EmotionModule *(requires deepface)*
```python
import cvfiq

detector = cvfiq.emotion()
emotions, img = detector.findEmotions(img)
# emotions[0] keys: emotion, scores, bbox, center
```

### AgeGenderModule *(models auto-downloaded)*
```python
import cvfiq

detector = cvfiq.age_gender()
results, img = detector.findAgeGender(img)
# results[0] keys: gender, genderConf, age, ageConf, bbox, center
```

---

## Helpers

### pipeline()
```python
import cvfiq

hand = cvfiq.hand()
face = cvfiq.face()

pipe = cvfiq.pipeline(
    lambda img: hand.findHands(img)[1],
    lambda img: face.findFaces(img)[0],
)
cvfiq.run(pipe)
```

### text() and snapshot()
```python
import cvfiq

cvfiq.text(img, "Hello", (10, 30))                            # plain text
cvfiq.text(img, "Label", (10, 60), color=(0,255,0), bg=True)  # with background
path = cvfiq.snapshot(img)                                     # saves snap_001.jpg
path = cvfiq.snapshot(img, prefix="frame", folder="output")
```

### run() — full parameters
```python
cvfiq.run(fn,
    source=0,         # camera index or video file path
    title="cvfiq",    # window title
    showFPS=True,     # overlay FPS counter
    quitKey='q',      # key to exit
    width=None,       # set camera resolution
    height=None,
    show=True,        # False = headless mode
    record=None,      # file path to save output video
    keys=None,        # dict of key callbacks
)
```

---

## Utility Modules

### ColorModule
```python
import cvfiq

cf      = cvfiq.color(trackBar=True)   # trackBar=True shows HSV sliders
hsvVals = {'hmin':35,'smin':80,'vmin':80,'hmax':85,'smax':255,'vmax':255}

imgColor, mask = cf.update(img, hsvVals)
results = cf.updateMulti(img, [hsvVals1, hsvVals2])
cf.saveColor('green', hsvVals, 'colors.json')
loaded  = cf.loadColor('green', 'colors.json')
```

### FPS
```python
import cvfiq

fps = cvfiq.fps(avgCount=10)
f        = fps.update()                      # returns float
f, img   = fps.update(img, pos=(20,50))     # draws on image
```

### PIDModule
```python
import cvfiq

pid    = cvfiq.pid([Kp, Ki, Kd], targetVal=320, axis=0,
                   limit=[-100, 100], iLimit=[-500, 500])
output = pid.update(currentVal)
pid.reset()
pid.draw(img, [cx, cy])
```

### PlotModule
```python
import cvfiq

plotter = cvfiq.plot(w=640, h=480, yLimit=[-100, 100])
imgPlot = plotter.update(value, color=(255, 0, 255))
```

### SerialModule
```python
import cvfiq

arduino = cvfiq.serial(portNo=None, baudRate=9600, digits=3, timeout=1)
arduino.sendData([1, 0, 1])
data = arduino.getData()
```

### ClassificationModule
```python
import cvfiq

clf = cvfiq.classify('keras_model.h5', 'labels.txt', imgSize=224)
scores, index, confidence = clf.getPrediction(img)
```

### Utils
```python
import cvfiq

stacked  = cvfiq.stackImages([img1, img2, img3], cols=3, scale=0.5)
img      = cvfiq.cornerRect(img, bbox=(x,y,w,h), l=30, t=5)
conFound, imgCon = cvfiq.findContours(img, mask, minArea=1000, filter=4)
img      = cvfiq.overlayPNG(imgBack=img, imgFront=imgPNG, pos=[50,50])
img      = cvfiq.rotateImage(img, angle=45)
img, box = cvfiq.putTextRect(img, "Hello", pos=(50,50), scale=2)
```
