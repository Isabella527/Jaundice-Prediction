# TinyML Neonatal Jaundice Detection
<img width="1536" height="1024" alt="tinymlimage" src="https://github.com/user-attachments/assets/46bec339-5788-4749-87a2-14a59265b543" />

A TinyML-based system for **early prediction of neonatal jaundice** using deep learning and embedded systems.

This project demonstrates how machine learning models can be deployed on **low-power edge devices** to enable **accessible, real-time, and non-invasive healthcare diagnostics**.

---

##  Overview

Neonatal jaundice is a common condition in newborns that, if not detected early, can lead to severe complications such as brain damage or death.

Traditional diagnosis methods:
- Require **blood tests (invasive)**
- Depend on **costly medical equipment**
- Are often **inaccessible in low-resource settings**

### 💡 This project proposes:
A **TinyML-powered solution** that:
- Uses **image-based classification** to detect jaundice
- Runs on a **microcontroller (edge device)**
- Works **offline with minimal power consumption**

---

## ⚙️ System Capabilities

-  Classifies newborn images as **Jaundiced** or **Normal**
-  Uses **Convolutional Neural Networks (CNNs)** for feature extraction
-  Deploys models on **Arduino Nano 33 BLE Sense**
- Enables **real-time inference on-device**
-  Designed for **low-resource and remote environments**

---

## 🧠 Models

###  Model 1 — CNN (Cloud-Based)

- Built using **TensorFlow/Keras**
- Custom Convolutional Neural Network architecture
- Trained on normalized image data
- Achieved:
  - **~97–100% training accuracy**
  - Strong validation performance
- Deployed as:
  -  **Web application using :contentReference[oaicite:1]{index=1}**

---

###  Model 2 — TinyML (Edge Deployment)

- Developed using **:contentReference[oaicite:2]{index=2}**
- Based on **MobileNet (transfer learning)**
- Optimized using:
  - Quantization (int8)
  - Memory-efficient architecture
- Successfully deployed on microcontroller
- Achieved:
  - ~70–75% real-world inference accuracy
  - Real-time classification (~600–800ms)

---

## 🛠️ Tech Stack

| Category            | Tools Used |
|--------------------|-----------|
| Machine Learning   | TensorFlow, Keras |
| Image Processing   | OpenCV, NumPy |
| Embedded ML        | Edge Impulse |
| Hardware           | Arduino Nano 33 BLE Sense |
| Deployment         | Streamlit |
| Programming        | Python, C++ (Arduino) |

---

## 📊 Dataset

- Total Images: **760 newborn samples**
- Classes:
  - 🟡 Jaundice
  - ⚪ Normal
- Image Resolution: **1000 × 1000 (resized during training)**
- Source: **NJN Dataset**


---

##  Methodology

### 1. Data Preprocessing
- Image cleaning and filtering
- Normalization (pixel scaling 0–1)
- Dataset splitting:
  - 70% Training
  - 20% Validation
  - 10% Testing

### 2. Model Development
- CNN architecture with:
  - Convolution layers
  - Max pooling
  - Dense layers
- Binary classification (Sigmoid output)

### 3. Model Training
- Optimizer: Adam
- Loss: Binary Crossentropy
- Epochs: 50

### 4. Model Optimization
- Conversion to **TensorFlow Lite (.tflite)**
- Quantization for embedded deployment

### 5. Deployment

####  Web Application
- Built using Streamlit
- Allows image upload + prediction

#### 🔌 Embedded System
- Model deployed to Arduino
- Image captured via camera
- On-device inference performed

---

## 🔌 Hardware Setup

-  Arduino Nano 33 BLE Sense  
-  OV7675 Camera Module  
-  TinyML Shield  
-  Battery-powered system  

---

### 📈 Results

### Model Performance

| Model        | Accuracy | Deployment |
|--------------|---------|------------|
| CNN Model    | ~97–100% | Streamlit Web App |
| TinyML Model | ~70–75%  | Microcontroller |

### Key Achievements

- ✅ Real-time inference on embedded device  
- ✅ Low-power operation  
- ✅ Non-invasive diagnostic approach  
- ✅ Successful TinyML deployment  

---

###  Limitations

- Dataset lacks **diversity (skin tones, environments)**
- Model is **not clinically validated**
- Hardware constraints:
  - Limited RAM (256KB)
  - Limited Flash memory
- Some models exceeded microcontroller capacity

---

### Future Work

-  Expand dataset with **diverse populations**
-  Improve model generalization and accuracy
-  Optimize model size further for embedded systems
-  Develop a **mobile application**
-  Collaborate with healthcare providers for validation

---

## 🎯 Impact

This project demonstrates how **TinyML + AI** can:

- Improve **early disease detection**
- Reduce reliance on expensive medical infrastructure
- Enable **accessible healthcare solutions globally**

---

## 👤 Author

**Isabella Opoku-Ware**  
