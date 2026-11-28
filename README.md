# Positive–Unlabeled Learning for Marine Object Detection

## 📌 Project Overview

Marine object detection plays an important role in underwater ecosystem monitoring, marine biodiversity research, and ocean exploration. However, underwater datasets often contain incomplete annotations, where some marine organisms are visible but not labeled.

Traditional object detection models may incorrectly treat these unlabeled organisms as background, resulting in missed detections and reduced accuracy.

This project focuses on developing a deep learning-based marine object detection system using **Positive–Unlabeled (PU) Learning**, **Teacher–Student Semi-Supervised Learning**, and **Pseudo-Label Generation** to improve detection performance by utilizing both labeled and unlabeled underwater images.

## 🎯 Objectives

- Detect and classify marine organisms in underwater images.
- Address incomplete annotations in marine image datasets.
- Utilize labeled and unlabeled data effectively.
- Improve object detection performance using semi-supervised learning.
- Generate pseudo-labels to support model training.

## ⚙️ Proposed Methodology

The proposed system combines multiple deep learning techniques to improve marine object detection.

### 1. Image Preprocessing
- Image resizing and normalization.
- Noise filtering and image enhancement.
- Data augmentation and class imbalance handling.

### 2. Feature Extraction
- Uses **ResNet-50** to extract meaningful visual features from underwater images.

### 3. Positive–Unlabeled Learning
- Utilizes available labeled positive samples and unlabeled images.
- Reduces the impact of treating unlabeled marine organisms as background.

### 4. Teacher–Student Semi-Supervised Learning
- The Teacher model generates predictions for unlabeled images.
- High-confidence predictions are selected as pseudo-labels.
- Pseudo-labeled images are combined with labeled data.
- The Student model is trained using the combined data.

### 5. YOLO-Based Object Detection
- Detects marine organisms.
- Predicts object classes and bounding boxes.
- Generates confidence scores for predictions.

## 🔄 System Workflow

```text
Underwater Images
       |
       v
 Image Preprocessing
       |
       v
 Feature Extraction
    (ResNet-50)
       |
       v
 Positive–Unlabeled Learning
       |
       v
 Teacher–Student Framework
       |
       v
 Pseudo-Label Generation
       |
       v
 YOLO Object Detection
       |
       v
 Marine Object Detection Results
```

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning Framework | PyTorch |
| Object Detection | YOLO |
| Feature Extraction | ResNet-50 |
| Image Processing | OpenCV |
| Data Handling | NumPy, Pandas |
| Domain | Computer Vision, Deep Learning |

## 📊 Experimental Results

The proposed approach demonstrated improvements in marine object detection performance.

| Evaluation Metric | Stage 1 | Stage 2 |
|---|---:|---:|
| mAP50 | 42.79% | 59.43% |
| Recall | 45.65% | 70.47% |

### Performance Improvement

- **mAP50:** Improved by 16.64 percentage points.
- **Recall:** Improved by 24.82 percentage points.

These results demonstrate improved detection performance after the second training stage.

## 🏆 Competition Achievement

Participated in the **FathomNetCLEF2026 @ LifeCLEF & CVPR-FGVC Kaggle Competition**.

- **Competition Rank:** 50
- **Participating Teams:** 102
- **Competition Score:** 0.0420

## 📁 Dataset

The project uses the **FathomNet 2026 Kaggle Competition dataset**, consisting of underwater marine images for object detection.

The dataset includes labeled and unlabeled image data used for model training and evaluation.

*Note: Dataset access and usage should follow the competition's terms and conditions.*

## 🚀 Applications

- Marine biodiversity monitoring.
- Underwater ecosystem analysis.
- Marine species identification.
- Ocean exploration and research.
- Automated underwater image analysis.

## 🔬 Research Work

This project is supported by research on Positive–Unlabeled Learning and Semi-Supervised Object Detection for marine images.

**Research Status:** Research paper written; not yet published.

## 👨‍💻 Project Team

- Praveen Angadi – Team Leader
- Basavant Mahalingapur
- Vishal Naik
- Adarsh Kadam
- Pramod Bhat

## 📌 Conclusion

This project explores the use of Positive–Unlabeled Learning and Teacher–Student Semi-Supervised Learning to address incomplete annotations in underwater marine datasets. By combining pseudo-label generation, ResNet-50 feature extraction, and YOLO-based object detection, the system aims to improve the identification and classification of marine organisms.

---

**Keywords:** Marine Object Detection, Positive–Unlabeled Learning, PU Learning, Teacher–Student Learning, Semi-Supervised Learning, Pseudo-Labeling, YOLO, ResNet-50, Deep Learning, Computer Vision.
