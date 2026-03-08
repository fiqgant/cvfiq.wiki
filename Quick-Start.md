# Quick Start

## Hand Tracking

```python
import cvfiq
from cvfiq import cv2

cap      = cv2.VideoCapture(0)
detector = cvfiq.hand(maxHands=1)

while True:
    success, img = cap.read()
    hands, img = detector.findHands(img)

    if hands:
        lmList  = hands[0]["lmList"]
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
import cvfiq
from cvfiq import cv2

cap      = cv2.VideoCapture(0)
detector = cvfiq.face()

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
import cvfiq
from cvfiq import cv2

cap = cv2.VideoCapture(0)
seg = cvfiq.segment()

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
import cvfiq
from cvfiq import cv2

cap       = cv2.VideoCapture(0)
fpsReader = cvfiq.fps(avgCount=10)

while True:
    success, img = cap.read()
    f, img = fpsReader.update(img)

    cv2.imshow("Stream", img)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

## All Detectors at Once

```python
import cvfiq
from cvfiq import cv2

cap  = cv2.VideoCapture(0)
hand = cvfiq.hand(maxHands=1)
face = cvfiq.face()
body = cvfiq.pose()
seg  = cvfiq.segment()
fps  = cvfiq.fps()

while True:
    success, img = cap.read()

    hands, img      = hand.findHands(img)
    img, bboxs      = face.findFaces(img)
    img             = body.findPose(img)
    img             = seg.removeBG(img, imgBg=(0, 200, 0))
    f, img          = fps.update(img)

    cv2.imshow("cvfiq", img)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```
