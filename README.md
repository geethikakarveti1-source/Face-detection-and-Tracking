# Real-Time Face Detection Using Python & OpenCV

## 📌 Project Overview
This project implements a real-time face detection system using Python and OpenCV. It captures live video from a webcam and detects human faces using the Haar Cascade Classifier. Detected faces are highlighted with rectangular bounding boxes.

## 🚀 Features
- Real-time face detection using a webcam.
- Haar Cascade Classifier for face recognition.
- Grayscale image processing for detection.
- Rectangular bounding boxes around detected faces.
- Live video display using OpenCV.

## 🛠️ Technologies Used
- **Python** – Programming language.
- **OpenCV (cv2)** – Computer vision and image processing library.
- **Haar Cascade Classifier** – Face detection algorithm.
- **Webcam** – Live video input.

## 📂 Project Structure
```text
Day_5/
│
├── new_face.py
├── haarcascade_frontalface_default.xml
└── README.md
```

## ⚙️ Installation

**1. Clone the repository**
```bash
git clone <your-repository-url>
```

**2. Navigate to the project folder**
```bash
cd Day_5
```

**3. Install OpenCV**
```bash
pip install opencv-python
```

## ▶️ How to Run

1. Ensure your webcam is connected.
2. Make sure the Haar Cascade XML file is in the same directory as the Python script.
3. Run the following command:

```bash
python new_face.py
```

4. The webcam window will open and detect faces in real time.
5. Press the **ESC key** to close the application.

## 🧠 How It Works
1. Loads the Haar Cascade Classifier.
2. Captures live video through the webcam.
3. Converts each video frame into grayscale.
4. Detects faces using `detectMultiScale()`.
5. Draws rectangular boxes around detected faces.
6. Displays the processed video in real time.

## 🎯 Learning Outcomes
- Understanding computer vision fundamentals.
- Working with OpenCV and webcam input.
- Learning Haar Cascade-based face detection.
- Applying grayscale image processing.
- Implementing real-time object detection.

## 👩‍💻 Project Type
Python Programming | Computer Vision | Face Detection

---

**Developed as part of Day 5 Python Project Practice.**
