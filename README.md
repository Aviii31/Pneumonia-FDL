# Pneumonia Detection via CycleGAN & XAI 🫁

**A Deep Learning framework addressing severe class imbalance in medical imaging using Generative Adversarial Networks (GANs).**

## 📌 Project Overview
Medical datasets often suffer from high imbalance (few "Pneumonia" cases vs. many "Normal" cases). This project utilizes **CycleGAN** to synthesize realistic pneumonia X-rays, balancing the dataset (1:3 ratio) and training a **YOLOv8** classifier for high-precision detection.

## 🔬 Key Methodologies
* **Data Augmentation (Generative):** Synthesized **3,100+** pneumonia images using CycleGAN to fix class imbalance.
* **Classification:** Trained **YOLOv8s-cls** on the balanced dataset.
* **Explainability (XAI):** Integrated **Grad-CAM** to validate that the model focuses on lung opacity, ensuring medical reliability.

## 📊 Results & Metrics
| Metric | Value |
| :--- | :--- |
| **F1-Score** | **91%** |
| **AUC Score** | **0.97** |
| **Dataset** | Chest X-Ray (Balanced via CycleGAN) |

## 🛠️ Tech Stack
* **Core:** Python, PyTorch
* **Models:** CycleGAN (Generative), YOLOv8 (Classification)
* **Tools:** OpenCV, Pandas, NumPy
* **Visualization:** Grad-CAM, Matplotlib
