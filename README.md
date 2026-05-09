# 🌱 Smart AgriAI — Soil Prediction & Fertilizer Recommendation

An AI-powered agricultural monitoring system that classifies soil types from images and recommends the right fertilizer using Machine Learning, deployed on Raspberry Pi.

---

## 🎯 Problem Statement

Farmers often lack access to soil testing labs, leading to wrong fertilizer usage and poor crop yield. This system provides an instant, affordable solution using AI and a camera.

---

## 💡 Solution

A ML model trained on soil images that:
- Detects and classifies soil type from images
- Recommends the most suitable fertilizer
- Runs on Raspberry Pi for real-world field deployment

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core programming |
| YOLOv5 | Object detection model |
| Jupyter Notebook | Model training & experimentation |
| Google Colab | Cloud GPU training |
| Kaggle | Dataset sourcing |
| LabelImg | Image annotation |
| Pascal VOC | Annotation format |
| Raspberry Pi | Edge deployment |
| ONNX | Model optimization |

---

## 🚀 How It Works

1. Soil image captured via Raspberry Pi camera
2. Image passed through trained YOLOv5 model
3. Soil type classified instantly
4. Fertilizer recommendation generated
5. Result displayed in real time

---

## 📁 Project Structure

├── app.py                          # Main application
├── prediction.py                   # Prediction logic
├── coco.names                      # Class labels
├── 01_extract_text_from_xml.ipynb  # Data preprocessing notebook
├── name.py                         # Utility script
└── SmartAgriAI_Presentation.pptx   # Project presentation

---

## 🏢 Internship

Built during internship at **Thejas Embedded Solutions Pvt Ltd, Mysore**
Role: Data Implementation Engineer

---

## 👩‍💻 Author

**Urfiya Libaibe** — CSE '27 @ VVCE Mysore

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/urfiya-libaibe-34624b333)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=flat&logo=gmail&logoColor=white)](mailto:urfiyalibaibe410@gmail.com)
