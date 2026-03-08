# Modules

## MediaPipe Solutions

### HandTrackingModule
```python
from cvfiq.HandTrackingModule import HandDetector

detector = HandDetector(maxHands=2, detectionCon=0.8, modelComplexity=1)
hands, img = detector.findHands(img, draw=True)

# hands[0] keys: lmList, bbox, center, type
fingers = detector.fingersUp(hands[0])                    # [0/1 x5]
dist, info, img = detector.findDistance(lmList[4], lmList[8], img)  # 2D distance
dist3d = detector.findDistance3D(lmList[4], lmList[8])   # 3D distance
angle, img = detector.findAngle(lmList[5], lmList[9], lmList[13], img)
```

### FaceDetectionModule
```python
from cvfiq.FaceDetectionModule import FaceDetector

detector = FaceDetector(minDetectionCon=0.75, modelSelection=0)
img, bboxs = detector.findFaces(img)

# bboxs[0] keys: id, bbox, score, center, keypoints
# keypoints: rightEye, leftEye, nose, mouth, rightEar, leftEar
```

### FaceMeshModule
```python
from cvfiq.FaceMeshModule import FaceMeshDetector

detector = FaceMeshDetector(maxFaces=2, refineLandmarks=True)
img, faces = detector.findFaceMesh(img)

# 468 landmarks per face
region = detector.getRegion(faces[0], FaceMeshDetector.LEFT_EYE)
blink  = detector.blinkDetector(faces[0])   # {"left": bool, "right": bool, ...}
mouth  = detector.mouthOpen(faces[0])       # {"open": bool, "ratio": float}
```

### PoseModule
```python
from cvfiq.PoseModule import PoseDetector

detector = PoseDetector(smooth=True, smoothAlpha=0.5)
img = detector.findPose(img)
lmList, bboxInfo = detector.findPosition(img)

# 33 body landmarks
angle = detector.findAngle(img, 11, 13, 15)   # shoulder-elbow-wrist
dist, img, _ = detector.findDistance(23, 24, img)
```

### SelfiSegmentationModule
```python
from cvfiq.SelfiSegmentationModule import SelfiSegmentation

seg = SelfiSegmentation(model=1)  # 0=general, 1=landscape
imgOut = seg.removeBG(img, imgBg=(0,255,0), threshold=0.1, smooth=True, kernelSize=11)
# imgBg can be a color tuple or another image array
```

---

## MediaPipe Tasks API

> These modules require external model files. Files are auto-downloaded when using the test scripts.

### GestureModule
```python
from cvfiq.GestureModule import GestureDetector

detector = GestureDetector('gesture_recognizer.task')
gestures, img = detector.findGestures(img)

# gestures[0] keys: gesture, score, hand, lmList
# Gestures: Thumb_Up, Thumb_Down, Victory, Open_Palm,
#           Closed_Fist, Pointing_Up, ILoveYou, None
```

### FaceLandmarkerModule
```python
from cvfiq.FaceLandmarkerModule import FaceLandmarker

detector = FaceLandmarker('face_landmarker.task', maxFaces=1, outputBlendshapes=True)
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
from cvfiq.ObjectDetectorModule import ObjectDetector

detector = ObjectDetector('efficientdet_lite0.tflite', maxResults=5, scoreThreshold=0.4)
objects, img = detector.findObjects(img)

people = detector.getObjectsByLabel(objects, 'person')
count  = detector.countObjects(objects, 'person')
# objects[0] keys: label, score, bbox (x,y,w,h), center (cx,cy)
```

---

## OpenCV Modules

### ArucoModule
```python
from cvfiq.ArucoModule import ArucoDetector

detector = ArucoDetector(dictType='DICT_4X4_50')
markers, img = detector.findMarkers(img)
# markers[0] keys: id, corners, center

poses, img = detector.estimatePose(img, markers, markerSize=0.05)
# poses[0] keys: id, distance (meters), rvec, tvec

marker_img = detector.generateMarker(markerId=1, size=200)
```

### DNNModule
```python
from cvfiq.DNNModule import DNNClassifier

clf = DNNClassifier('model.onnx', labelsPath='labels.txt', imgSize=(224, 224))
clf.useGPU()  # enable CUDA if available

scores, index, confidence = clf.getPrediction(img)
topK = clf.getTopK(img, k=3)   # [("cat", 0.92), ...]
```

### VideoStabilizerModule
```python
from cvfiq.VideoStabilizerModule import VideoStabilizer

stab = VideoStabilizer(smoothRadius=15, maxCorners=200, border='black')
# border: 'black', 'replicate', 'reflect'

imgStab = stab.stabilize(img)
score   = stab.getSmoothness()  # 0.0 (shaky) to 1.0 (smooth)
stab.reset()                    # reset when switching source
```

---

## Utility Modules

### ColorModule
```python
from cvfiq.ColorModule import ColorFinder

cf = ColorFinder(trackBar=True)   # trackBar=True shows HSV sliders
hsvVals = {'hmin':35,'smin':80,'vmin':80,'hmax':85,'smax':255,'vmax':255}

imgColor, mask = cf.update(img, hsvVals)
results = cf.updateMulti(img, [hsvVals1, hsvVals2])
cf.saveColor('green', hsvVals, 'colors.json')
loaded  = cf.loadColor('green', 'colors.json')
```

### FPS
```python
from cvfiq.FPS import FPS

fps = FPS(avgCount=10)
f = fps.update()                        # returns float
f, img = fps.update(img, pos=(20,50))   # draws on image
```

### PIDModule
```python
from cvfiq.PIDModule import PID

pid = PID([Kp, Ki, Kd], targetVal=320, axis=0,
          limit=[-100, 100], iLimit=[-500, 500])
output = pid.update(currentVal)
pid.reset()
pid.draw(img, [cx, cy])
```

### PlotModule
```python
from cvfiq.PlotModule import LivePlot

plot = LivePlot(w=640, h=480, yLimit=[-100, 100])
imgPlot = plot.update(value, color=(255, 0, 255))
```

### SerialModule
```python
from cvfiq.SerialModule import SerialObject

arduino = SerialObject(portNo=None, baudRate=9600, digits=3, timeout=1)
arduino.sendData([1, 0, 1])
data = arduino.getData()
```

### ClassificationModule
```python
from cvfiq.ClassificationModule import Classifier

clf = Classifier('keras_model.h5', 'labels.txt', imgSize=224)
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
