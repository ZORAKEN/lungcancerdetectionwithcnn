# lungcancerdetectionwithcnn
# Lung Cancer Detection Using CNN

A deep learning project for classifying lung histopathological images into three categories using **VGG16 transfer learning** with TensorFlow/Keras.

## 📌 Overview

This project uses a convolutional neural network to classify lung histopathological images into:

* **Lung Adenocarcinomas**
* **Lung Normal**
* **Lung Squamous Cell Carcinomas**

The model uses the **VGG16 architecture pretrained on ImageNet** as a feature extractor, with custom fully connected layers added for three-class classification.

## 📂 Dataset

The project uses the **Lung and Colon Cancer Histopathological Images** dataset from Kaggle.

Dataset source:

* [Lung and Colon Cancer Histopathological Images — Kaggle](https://www.kaggle.com/datasets/andrewmvd/lung-and-colon-cancer-histopathological-images)

The notebook specifically uses the following lung categories:

```text
lung_adenocarcinomas
lung_normal
lung_squamous_cell_carcinomas
```

## 🛠️ Technologies Used

* Python
* TensorFlow
* Keras
* VGG16
* OpenCV
* NumPy
* Matplotlib
* Scikit-learn
* Seaborn
* Google Colab / GPU

## 🔄 Workflow

```text
Histopathological Images
          ↓
     Image Loading
          ↓
    Resize to 224×224
          ↓
     Train/Test Split
          ↓
   Pretrained VGG16
          ↓
 Freeze Convolutional Layers
          ↓
   Custom Classification Head
          ↓
       Prediction
          ↓
 Classification Report
   + Confusion Matrix
```

## 🧠 Model Architecture

The project uses **VGG16 pretrained with ImageNet weights** and removes its original classification head.

The convolutional layers are frozen and the following layers are added:

```text
VGG16
  ↓
GlobalAveragePooling2D
  ↓
Dense(1024, ReLU)
  ↓
Dense(512, ReLU)
  ↓
Dense(3, Softmax)
```

The model is compiled using:

* **Optimizer:** Adam
* **Loss:** Sparse Categorical Crossentropy
* **Metric:** Accuracy

## ⚙️ Data Preprocessing

Images are resized to:

```text
224 × 224 × 3
```

The dataset is split into training and testing sets using an **80/20 split** with `random_state=42`.

## 🏋️ Training

The model was trained for **5 epochs**.

Training accuracy by epoch:

| Epoch | Training Accuracy |
| ----: | ----------------: |
|     1 |            93.81% |
|     2 |            97.01% |
|     3 |            97.77% |
|     4 |            98.73% |
|     5 |            98.63% |

## 📊 Results

The trained model achieved:

**Test Accuracy: 98.5%**

The test set contained **3,000 images**.

### Classification Performance

| Class                         | Precision | Recall | F1-Score |
| ----------------------------- | --------: | -----: | -------: |
| Lung Adenocarcinomas          |      0.99 |   0.96 |     0.98 |
| Lung Normal                   |      1.00 |   1.00 |     1.00 |
| Lung Squamous Cell Carcinomas |      0.96 |   0.99 |     0.98 |
| **Overall Accuracy**          |           |        | **0.98** |

A normalized confusion matrix is also generated in the notebook to visualize class-level prediction performance.

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/lung-cancer-detection-cnn.git
cd lung-cancer-detection-cnn
```

### 2. Install dependencies

```bash
pip install tensorflow keras opencv-python numpy matplotlib scikit-learn seaborn
```

### 3. Download the dataset

Download the dataset from Kaggle and place/extract it so the notebook can access:

```text
LungCancer/
├── lung_adenocarcinomas/
├── lung_normal/
└── lung_squamous_cell_carcinomas/
```

### 4. Run the notebook

Open:

```text
Lung_Cancer_Detection_Using_CNN2.ipynb
```

The notebook was configured for Python 3 and GPU acceleration/Google Colab.

## 📁 Project Structure

```text
.
├── Lung_Cancer_Detection_Using_CNN2.ipynb
├── README.md
└── LungCancer/
    ├── lung_adenocarcinomas/
    ├── lung_normal/
    └── lung_squamous_cell_carcinomas/
```

## ⚠️ Disclaimer

This project is intended for **educational and research purposes only**. The model should not be used as a substitute for professional medical diagnosis or clinical decision-making.

## 👤 Author

**Your Name**

If you found this project useful, consider ⭐ starring the repository!
