# Real-Time Scrap Classifier & Pick-Point Simulation

## 📘 Overview
This project demonstrates a **Real-Time Scrap Classification and Robotic Pick-Point Simulation** system.  
It uses a **pre-trained YOLOv8 model** to detect scrap materials (e.g., metal, plastic, paper) in real-time from a webcam or video feed and generates **pick points** for robotic sorting.

## ⚙️ Tech Stack
- Python
- Ultralytics YOLOv8
- OpenCV
- Google Colab (for execution)

## 🧠 Model Details
- Model: `yolov8n.pt` (YOLOv8 Nano – pre-trained)
- No additional training required (for fast demo)
- Real-time detection using `Ultralytics` framework
- Pick-point = midpoint of detected bounding box

## 🧩 Features
✅ Real-time object detection using YOLOv8  
✅ Generates pick-points (center of each detected object)  
✅ Displays detection latency in milliseconds  
✅ Works with webcam or uploaded video  
✅ Lightweight and runs on CPU  

## 🚀 How to Run
### Option 1 — Google Colab (recommended)
1. Open [Google Colab](https://colab.research.google.com/)
2. Copy the provided Python script into a new notebook
3. Run all cells
4. Allow webcam access or upload a short video file (`demo.mp4`)

### Option 2 — Local System
```bash
pip install ultralytics opencv-python
python scrap_demo.py
