# cifar10-image-classification-cnn
Image Classification using Convolutional Neural Networks trained on CIFAR-10 in Google Colab.

# 🧠 Image Classification using CNN (CIFAR-10 Dataset)

This project demonstrates image classification using a **Convolutional Neural Network (CNN)** trained on the **CIFAR-10 dataset**.  
The CNN is implemented and trained in **Google Colab** using **TensorFlow & Keras**.

---

## 📂 Dataset Description

The **CIFAR-10 dataset** contains **60,000** color images of size **32x32** in **10 categories**:

| Class Name     | Example Object  |
|----------------|----------------|
| Airplane       | ✈️ |
| Automobile     | 🚗 |
| Bird           | 🐦 |
| Cat            | 🐱 |
| Deer           | 🦌 |
| Dog            | 🐶 |
| Frog           | 🐸 |
| Horse          | 🐴 |
| Ship           | 🚢 |
| Truck          | 🚚 |

- **Training images:** 50,000  
- **Testing images:** 10,000

---

## 🧱 Technologies Used

| Tool / Library | Purpose |
|----------------|---------|
| Python         | Programming Language |
| TensorFlow / Keras | Build & Train CNN |
| NumPy          | Data Handling |
| Matplotlib     | Plot Training Graphs |
| Google Colab   | GPU Training Environment |

---

## 🚀 How to Run This Project in Google Colab

1. Open Colab → https://colab.research.google.com  
2. Upload the `.ipynb` notebook  
3. Enable GPU:  
4. Run the notebook cells in order.

---

## 🧠 Model Architecture

Conv2D(32, kernel 3x3, ReLU)
MaxPooling2D(2x2)

Conv2D(64, kernel 3x3, ReLU)
MaxPooling2D(2x2)

Conv2D(128, kernel 3x3, ReLU)

Flatten
Dense(128, ReLU)
Dropout(0.5)
Dense(10, Softmax)

---

## 📈 Results

| Metric | Value |
|--------|-------|
| Test Accuracy | ~70% – 75% (varies by training run) |

Training and validation accuracy/loss curves are plotted to visualize learning performance.

---

## 💾 Model Saving

The trained model is saved as:
cifar10_cnn_model.h5

You can reuse it for prediction or deployment.

---

## 📊 Sample Predictions

The notebook also displays predicted labels vs true labels for test images with color-coded correctness.

- ✅ Green → Correct prediction  
- ❌ Red → Incorrect prediction  

---
