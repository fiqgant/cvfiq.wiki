# Quick Start

## Hand Tracking

```python
import cv2
from cvfiq.HandTrackingModule import HandDetector

cap = cv2.VideoCapture(0)
detector = HandDetector(maxHands=1)

while True:
    success, img = cap.read()
    hands, img = detector.findHands(img)

    if hands:
        lmList = hands[0]["lmList"]
        fingers = detector.fingersUp(hands[0])
        print(f"Fingers up: {fingers.count(1)}")

    cv2.imshow("Hand", img)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

## Face Detection

```python
import cv2
from cvfiq.FaceDetectionModule import FaceDetector

cap = cv2.VideoCapture(0)
detector = FaceDetector()

while True:
    success, img = cap.read()
    img, bboxs = detector.findFaces(img)

    if bboxs:
        print(f"Face at {bboxs[0]['center']}")

    cv2.imshow("Face", img)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

## Background Removal

```python
import cv2
from cvfiq.SelfiSegmentationModule import SelfiSegmentation

cap = cv2.VideoCapture(0)
seg = SelfiSegmentation()

while True:
    success, img = cap.read()
    imgOut = seg.removeBG(img, imgBg=(0, 255, 0), smooth=True)

    cv2.imshow("Segmented", imgOut)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

## FPS Counter

```python
import cv2
from cvfiq.FPS import FPS

cap = cv2.VideoCapture(0)
fps = FPS(avgCount=10)

while True:
    success, img = cap.read()
    f, img = fps.update(img)

    cv2.imshow("Stream", img)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```
