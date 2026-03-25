# 🍎 Fruit Image Classification with Deep Learning

## 📌 Overview

This project builds an end-to-end **computer vision classification system** capable of recognizing fruit images across **36 distinct categories** using a custom Convolutional Neural Network (CNN).

The model learns visual patterns such as shape, texture, and color distribution to accurately distinguish between visually similar objects.

Designed as a full deep learning pipeline, the system covers data loading, preprocessing, model training, evaluation, visualization, and real-world predictions on unseen images.

---

## 🗂 Dataset

The model is trained on the **Fruit and Vegetable Image Recognition dataset**, a large multi-class image dataset available on **Kaggle**.

### Dataset Characteristics

• 36 fruit categories <br>
• Thousands of labeled images <br>
• High-quality images with consistent background<br>
• Pre-split into training, validation, and testing sets <br>
• Ideal for multi-class image classification tasks <br>


### 📥 Download Dataset

You can download the dataset here:
https://www.kaggle.com/datasets/kritikseth/fruit-and-vegetable-image-recognition

After downloading, extract the folders into your project directory:

```
train/
validation/
test/
```

---

## 🌍 Real-World Problems This Model Solves

Automated object recognition is essential in environments where fast and accurate visual identification replaces manual inspection.

This system helps solve:

### • Retail Automation

Self-checkout systems identify products instantly without barcode scanning.

### • Smart Agriculture

Automated fruit sorting systems classify produce by type for packaging and distribution.

### • Food Quality Control

Factories detect product categories before grading quality and detecting defects.

### • Warehouse Inventory Systems

Camera-based monitoring tracks stored goods without manual counting.

### • Assistive AI Systems

Visual recognition tools assist individuals in identifying everyday objects.

---

## ⭐ Why This Is Important

Manual classification of visual items is:

• Slow
• Costly
• Error-prone
• Difficult to scale

Computer vision automation enables:

• Real-time recognition
• Reduced operational costs
• High consistency
• Scalable intelligent systems
• Faster industrial workflows

Image classification is a foundational technology behind modern AI-powered automation.

---

## ⚙️ Technical Approach

### 1️⃣ Image Preprocessing

• Image resizing to uniform dimensions (64×64)

• Pixel normalization (0–255 → 0–1 range)

• RGB color conversion

• Structured dataset loading from folders

### 2️⃣ Label Encoding

• Class names converted to numeric labels

• One-hot encoding for multi-class learning

### 3️⃣ CNN Architecture

The custom CNN consists of:

• Multiple Convolutional layers for feature extraction

• Batch Normalization for training stability

• MaxPooling for spatial reduction

• Dropout layers for overfitting prevention

• Dense layers for classification

• Softmax output layer for multi-class probability prediction

### 4️⃣ Training Strategy

• Optimizer: Adam

• Loss Function: Categorical Crossentropy

• EarlyStopping to prevent overfitting

• ModelCheckpoint to save best model

• ReduceLROnPlateau for adaptive learning rate

### 5️⃣ Evaluation & Visualization

• Accuracy and Loss curves

• Confusion Matrix

• Classification Report

• Test set performance evaluation

### 6️⃣ Real-World Prediction

• Model saved and reloaded for inference

• Predicts unseen fruit images

• Displays predicted label with confidence score

---

## 📊 Model Performance

• Test Accuracy: **96%**

• Test Loss: **0.12**

• Successfully classified new unseen fruit images

The model demonstrates strong generalization and reliable multi-class recognition performance.

---

## 🚀 Applications

✔ Retail Product Recognition <br>
✔ Agricultural Automation <br>
✔ Food Industry Sorting Systems <br>
✔ Warehouse Monitoring <br>
✔ Computer Vision Research <br>

---

## 🧠 Possible Extensions

• Transfer learning with ResNet or EfficientNet <br>
• Real-time detection using YOLO <br>
• Mobile app for live fruit recognition <br>
• Calorie estimation assistant <br>
• Ripeness detection system <br>
• Mixed object detection scenarios

---

## 🛠 Tech Stack

Python • TensorFlow / Keras • OpenCV • NumPy • Matplotlib • Seaborn • Scikit-learn

---
