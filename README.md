# 🚗🧍 Object Detection using YOLOv8 — Car & Human Detection

A real-time object detection system built using **YOLOv8** to detect **cars** and **humans** in images and video streams. This project demonstrates the application of state-of-the-art computer vision techniques for multi-class object detection.

---

## 📌 Table of Contents

- [Overview](#overview)
- [Demo](#demo)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Dataset](#dataset)
- [Results](#results)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## 📖 Overview

This project uses **YOLOv8 (You Only Look Once)** — a single-stage, real-time object detection model — to identify and localize two primary classes:

- 🚗 **Car**
- 🧍 **Human (Person)**

The model is capable of processing both static images and live video/webcam feeds with high inference speed and accuracy.

---

## 🎬 Demo

> Detection on sample image/video:

```
Input Image → YOLO Inference → Bounding Boxes + Labels + Confidence Scores
```

> Example Output:
```
[car]    confidence: 0.91 | bbox: [x1, y1, x2, y2]
[person] confidence: 0.87 | bbox: [x1, y1, x2, y2]
```

---

## ✨ Features

- ✅ Real-time detection on images, videos, and webcam
- ✅ Detects multiple objects in a single frame
- ✅ Bounding boxes with class labels and confidence scores
- ✅ Focused on two classes: **Car** and **Human**
- ✅ Lightweight and fast inference using YOLOv8
- ✅ Easy to extend to additional object classes

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python 3.x | Core programming language |
| YOLOv8 (Ultralytics) | Object detection model |
| OpenCV | Image/video processing & visualization |
| NumPy | Numerical operations |
| PyTorch | Deep learning backend for YOLO |

---

## 📁 Project Structure

```
object-detection-yolo/
│
├── data/
│   ├── images/               # Sample input images
│   ├── videos/               # Sample input videos
│   └── dataset/              # Training/validation dataset (if custom trained)
│       ├── images/
│       │   ├── train/
│       │   └── val/
│       └── labels/
│           ├── train/
│           └── val/
│
├── models/
│   └── best.pt               # Trained YOLOv8 weights
│
├── outputs/
│   ├── images/               # Detection results on images
│   └── videos/               # Detection results on videos
│
├── detect.py                 # Main inference script
├── train.py                  # Training script (if custom trained)
├── requirements.txt          # Python dependencies
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/object-detection-yolo.git
cd object-detection-yolo
```

### 2. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
source venv/bin/activate        # On Linux/Mac
venv\Scripts\activate           # On Windows
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

**requirements.txt:**
```
ultralytics
opencv-python
numpy
torch
torchvision
```

---

## 🚀 Usage

### Run Detection on an Image

```bash
python detect.py --source data/images/sample.jpg --weights models/best.pt
```

### Run Detection on a Video

```bash
python detect.py --source data/videos/sample.mp4 --weights models/best.pt
```

### Run Detection on Webcam (Real-time)

```bash
python detect.py --source 0 --weights models/best.pt
```

### Using Ultralytics CLI directly

```bash
yolo detect predict model=models/best.pt source=data/images/sample.jpg classes=0,2
```

---

### Sample `detect.py` snippet

```python
from ultralytics import YOLO
import cv2

model = YOLO("models/best.pt")

results = model.predict(source="data/images/sample.jpg", conf=0.5)

for result in results:
    result.show()       # Display result
    result.save()       # Save to outputs/
```

---

## 📦 Dataset

This project uses the **YOLO annotation format** with the following target classes:

| Class ID | Class Name |
|---|---|
| 0 | person |
| 2 | car |

> Dataset source: Subset of [COCO Dataset](https://cocodataset.org/) filtered for `person` and `car` classes, converted to YOLO format.

**Label format (YOLO):**
```
<class_id> <x_center> <y_center> <width> <height>
```
All values normalized between 0 and 1 relative to image dimensions.

---

## 📊 Results

| Metric | Value |
|---|---|
| Model | YOLOv8n / YOLOv8s |
| Classes | Car, Human |
| mAP@0.5 | ~XX% |
| Inference Speed | ~XX ms/frame |
| Framework | Ultralytics YOLOv8 |

> *(Update with your actual training results)*

---

## 🔮 Future Improvements

- [ ] Add support for more object classes (truck, bike, motorcycle)
- [ ] Deploy as a web app using Flask or FastAPI
- [ ] Integrate with live CCTV/IP camera feed
- [ ] Add object tracking using DeepSORT or ByteTrack
- [ ] Export model to ONNX / TensorRT for edge deployment

---

## 👤 Author

**Saurav**
- 🔗 [LinkedIn](https://linkedin.com/in/saurav-nigam2002)
- 💻 [GitHub](https://github.com/SauravNigam01)

---



---

> ⭐ If you found this project helpful, consider giving it a star!
