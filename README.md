# 🚦 Traffic Sign Detection and Classification using OpenCV, HOG & SVM

## 📌 Overview

This project presents a complete computer vision pipeline for automatic traffic sign detection and classification using traditional machine learning techniques.

The system performs image preprocessing, traffic sign localization, ROI extraction, feature extraction using Histogram of Oriented Gradients (HOG), classification using Support Vector Machine (SVM), and evaluation using standard detection and classification metrics.

---

## ✨ Features

- Image preprocessing using OpenCV
- HSV color segmentation
- Morphological filtering
- Traffic sign detection
- ROI extraction
- Shape analysis
- HOG feature extraction
- Traffic sign classification using SVM
- Visualization of detections
- IoU-based evaluation
- Precision, Recall and F1-Score evaluation

---

## 📂 Dataset

This project uses:

- GTSRB (German Traffic Sign Recognition Benchmark)
- GTSDB (German Traffic Sign Detection Benchmark)

---

## 🛠 Technologies

- Python
- OpenCV
- NumPy
- Matplotlib
- Scikit-image
- Scikit-learn
- Joblib

---

## 🔄 Project Pipeline

1. Load Dataset
2. Visualize Ground Truth Bounding Boxes
3. Image Preprocessing
4. Generate Binary Masks
5. Detect Traffic Signs
6. Extract ROIs
7. Extract HOG Features
8. Train SVM Classifier
9. Classify Detected Signs
10. Evaluate Detection and Classification Performance

---

## 📊 Results

### Classification Accuracy

**89.85%**

### Detection Results

| Metric | Value |
|---------|--------|
| Detection Accuracy (IoU ≥ 0.5) | 13.2% |
| Classification Accuracy | 36.0% |
| Precision | 51.0% |
| Recall | 36.0% |
| F1-Score | 38.5% |
| Processing Speed | 1069 detections/sec |

---

## 📷 Sample Results

### Detection Example

![Detection](images/detection_example.png)

---

### HOG Features

![HOG](images/hog_features.png)

---

### Evaluation

![Evaluation](images/evaluation_results.png)

---

## 📁 Project Structure

```text
Traffic-Sign-Detection-and-Classification/
│
├── README.md
├── requirements.txt
│
└── notebook/
    └── Traffic_Sign_Detection_and_Classification.ipynb
```

---

## 🚀 Future Improvements

- Replace SVM with CNN
- Improve detection accuracy using YOLO
- Deploy as a real-time traffic sign recognition system

---

## 👩‍💻 Author

Shahd Saied 