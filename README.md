# Dogs vs Cats Classification using CNN Transfer Learning

A deep learning project that classifies images of dogs and cats using transfer learning with MobileNetV2 architecture. This project demonstrates how to leverage pre-trained models for image classification tasks.

## 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Features](#features)
- [Model Architecture](#model-architecture)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [Project Structure](#project-structure)

## 🎯 Overview

This project implements a binary image classifier that can distinguish between dogs and cats using Convolutional Neural Networks (CNN) with transfer learning. The model uses MobileNetV2 as the base architecture, which is a lightweight and efficient deep learning model pre-trained on ImageNet.

## 📊 Dataset

The dataset used in this project is from the Kaggle Dogs vs Cats competition:

**Dataset Link:** https://www.kaggle.com/competitions/dogs-vs-cats/data

### Dataset Details:
- **Training Set:** 25,000 images (12,500 dogs + 12,500 cats)
- **Test Set:** 12,500 unlabeled images
- **Image Format:** JPEG
- **Image Size:** Variable (resized to 128x128 for training)

### Download Instructions:
1. Visit the Kaggle competition page using the link above
2. Sign in to your Kaggle account
3. Download the dataset files:
   - `train.zip` - Contains training images
   - `test1.zip` - Contains test images
4. Extract the zip files to your project directory

## ✨ Features

- **Transfer Learning:** Uses MobileNetV2 pre-trained on ImageNet
- **Data Augmentation:** Includes rotation, zoom, shear, and horizontal flip
- **Model Evaluation:** Comprehensive evaluation with confusion matrix, ROC curve, and classification report
- **Visualization:** 
  - Training history plots
  - Sample predictions
  - Confusion matrix
  - ROC curve with AUC score
  - Grad-CAM heatmaps for model interpretability
- **Early Stopping:** Prevents overfitting with early stopping callback
- **Learning Rate Reduction:** Adaptive learning rate reduction on plateau

## 🏗️ Model Architecture

The model architecture consists of:

1. **Base Model:** MobileNetV2 (pre-trained on ImageNet, frozen weights)
   - Input shape: (128, 128, 3)
   - Excludes top classification layers

2. **Custom Top Layers:**
   - Global Average Pooling 2D
   - Dense layer (128 units, ReLU activation)
   - Dropout layer (0.5 rate)
   - Output layer (1 unit, sigmoid activation for binary classification)

3. **Training Configuration:**
   - Optimizer: Adam (learning rate: 0.0001)
   - Loss function: Binary crossentropy
   - Metrics: Accuracy
   - Batch size: 32
   - Validation split: 20%

## 🚀 Installation

### Prerequisites

- Python 3.7 or higher
- pip package manager

### Steps

1. Clone this repository:
```bash
git clone <repository-url>
cd Dogs-vs-Cats-CNN-TransferLearning
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

3. Download the dataset from Kaggle (see [Dataset](#dataset) section)

4. Extract the dataset files to your project directory

## 💻 Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook cats-vs-dogs-deeplearning-model.ipynb
```

2. Update the dataset paths in the notebook:
   - Modify the paths in the "UNZIP DATASETS" section to match your local directory structure
   - Update `train_path` and `test_path` variables accordingly

3. Run all cells in the notebook sequentially

### Notebook Sections:

1. **Suppress Warnings & Logs** - Configure TensorFlow logging
2. **Import Libraries** - Load required Python packages
3. **Unzip Datasets** - Extract training and test images
4. **Create DataFrame** - Organize training data with labels
5. **Image Data Generators** - Set up data augmentation and generators
6. **Model: Transfer Learning** - Build MobileNetV2-based model
7. **Callbacks** - Configure early stopping and learning rate reduction
8. **Model Training** - Train the model on the dataset
9. **Plots: Training History** - Visualize training progress
10. **Sample Predictions** - Test model on sample images
11. **Confusion Matrix** - Evaluate model performance
12. **Prediction Probability Distribution** - Analyze prediction confidence
13. **Top 10 Misclassified Images** - Review model errors
14. **Sample Images from Each Class** - Visualize dataset samples
15. **ROC Curve & AUC** - Evaluate classification performance
16. **Grad-CAM Heatmap** - Visualize model attention areas

## 📈 Results

The model achieves the following performance metrics:

- **Training Accuracy:** ~97%
- **Validation Accuracy:** ~96%
- **Model Architecture:** MobileNetV2 with custom classification head
- **Training Time:** ~40 minutes per epoch (on CPU)

*Note: Results may vary based on hardware and training configuration.*

## 📁 Project Structure

```
Dogs-vs-Cats-CNN-TransferLearning/
│
├── cats-vs-dogs-deeplearning-model.ipynb  # Main Jupyter notebook
├── requirements.txt                        # Python dependencies
├── README.md                              # Project documentation
│
├── train/                                 # Training images (after extraction)
│   └── train/
│       ├── cat.0.jpg
│       ├── dog.0.jpg
│       └── ...
│
└── test1/                                 # Test images (after extraction)
    └── test1/
        ├── 1.jpg
        ├── 2.jpg
        └── ...
```

## 🔧 Dependencies

See `requirements.txt` for the complete list of dependencies. Key libraries include:

- TensorFlow/Keras - Deep learning framework
- NumPy - Numerical computing
- Pandas - Data manipulation
- Matplotlib - Plotting and visualization
- Seaborn - Statistical visualization
- OpenCV - Image processing
- Scikit-learn - Machine learning utilities

## 📝 Notes

- The model uses transfer learning, which significantly reduces training time and improves performance
- Data augmentation helps improve model generalization
- The notebook is configured for Kaggle environment by default; adjust paths for local execution
- GPU acceleration is recommended for faster training but not required

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 📄 License

This project is open source and available for educational purposes.

## 🙏 Acknowledgments

- Kaggle for providing the Dogs vs Cats dataset
- TensorFlow team for the MobileNetV2 architecture
- The deep learning community for valuable resources and tutorials

