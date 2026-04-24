 # 🧠 Brain Tumor Detection & Segmentation using Deep Learning

> An advanced Artificial Intelligence project that detects brain tumors from MRI scans and precisely highlights tumor regions using Deep Learning models.

This project combines **Computer Vision**, **Transfer Learning**, and **Medical Image Segmentation** to create a smart healthcare solution that can assist radiologists in faster diagnosis.

---

# 📌 Table of Contents

- Introduction  
- Problem Statement  
- Why This Project Matters  
- Objectives  
- Dataset Information  
- Technologies Used  
- Project Pipeline  
- Model Architectures  
- Classification Model (ResNet50)  
- Segmentation Model (ResUNet)  
- Custom Loss Function  
- Training Process  
- Evaluation Metrics  
- Results  
- Future Improvements  
- How to Run Project  
- Folder Structure  
- Author  

---

# 📖 Introduction

Brain tumors are abnormal growths of cells inside the brain. Detecting tumors at an early stage is critical because delayed diagnosis may become life-threatening.

Doctors use **MRI (Magnetic Resonance Imaging)** scans to examine the brain. However:

- Manual analysis takes time  
- Requires experienced radiologists  
- Human errors may occur  
- Large hospital workloads slow diagnosis  

To solve this problem, we use **Deep Learning models** that automatically analyze MRI images.

This system can:

✅ Detect whether tumor exists or not  
✅ Highlight exact tumor area  
✅ Reduce diagnosis time  
✅ Support medical professionals

---

# ❗ Problem Statement

Traditional tumor detection depends on manual MRI analysis.

Challenges:

- Complex MRI image patterns  
- Different tumor shapes and sizes  
- Low contrast regions  
- Need accurate localization  
- Time-consuming manual work

This project builds an AI model that automates the process.

---

# 🎯 Objectives

The main objectives are:

### 1️⃣ Tumor Classification

Determine:

- Tumor Present
- No Tumor

### 2️⃣ Tumor Segmentation

Locate tumor boundaries using mask prediction.

### 3️⃣ Smart Medical Assistance

Provide faster and reliable results.

---

# 📂 Dataset Information

Dataset used:

**LGG MRI Segmentation Dataset**  
(Source: Kaggle)

Contains:

- Brain MRI images
- Corresponding tumor masks
- Tumor labels

### Example Data:

| MRI Image | Mask |
|----------|------|
| Brain Scan | White tumor region |

### Why Masks Important?

Masks tell the model where tumor exists pixel-by-pixel.

---

# 🛠️ Technologies Used

| Technology | Use |
|----------|------|
| Python | Main programming language |
| TensorFlow / Keras | Deep learning framework |
| NumPy | Numerical operations |
| Pandas | Dataset handling |
| OpenCV | Image preprocessing |
| Matplotlib | Visualization |
| Scikit-image | MRI image reading |

---

# ⚙️ Complete Project Pipeline

```text
MRI Image Input
      ↓
Preprocessing
      ↓
Classification Model
(Tumor / No Tumor)
      ↓
If Tumor Found
      ↓
Segmentation Model
      ↓
Tumor Mask Output
      ↓
Final Result
