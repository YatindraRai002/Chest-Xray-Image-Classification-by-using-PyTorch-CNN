# 🫁 Chest X-Ray Pneumonia Detection using Deep Learning

A PyTorch-based deep learning pipeline to classify chest X-ray images as **PNEUMONIA** or **NORMAL** using **transfer learning** (VGG16). Built for medical image analysis and suitable for production-grade deployment or academic research.

---

## 📌 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [Training & Evaluation](#training--evaluation)
- [Results](#results)
- [Visualizations](#visualizations)
- [Contributing](#contributing)
- [License](#license)
- [Disclaimer](#disclaimer)
- [Acknowledgements](#acknowledgements)

---

## 📖 Overview

Pneumonia is a serious lung infection that affects millions worldwide. Early diagnosis using chest X-rays can significantly improve treatment outcomes. This project implements a convolutional neural network using **VGG16**, trained on a large dataset of X-ray images, to automate the classification process.

---

## 📂 Dataset

- **Source:** [Kaggle - Chest X-Ray Images (Pneumonia)](https://www.kaggle.com/paultimothymooney/chest-xray-pneumonia)
- **Classes:** `NORMAL`, `PNEUMONIA`
- **Split:**
  - `train/`: 5,216 images
  - `val/`: 16 images
  - `test/`: 624 images

> ✅ Downloaded automatically using `opendatasets`.

---

## 💻 Installation

### Requirements

- Python 3.8+
- PyTorch >= 1.11
- torchvision
- opendatasets
- matplotlib
- seaborn
- plotly
- pandas
- Pillow

  

### Architecture Workflow
<img width="1064" height="627" alt="diagram-export-05-09-2025-00_10_10" src="https://github.com/user-attachments/assets/70cd0845-fe99-41cf-a653-27e2bcd2223b" />

### Install All Dependencies

```bash
# Clone the repository
git clone https://github.com/your-org/chest-xray-pneumonia.git
cd chest-xray-pneumonia

# Install dependencies
pip install -r requirements.txt


### Architecture Workflow
<img width="1064" height="627" alt="diagram-export-05-09-2025-00_10_10" src="https://github.com/user-attachments/assets/70cd0845-fe99-41cf-a653-27e2bcd2223b" />

