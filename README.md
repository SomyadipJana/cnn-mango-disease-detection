# Mango Leaf Disease Detection Using CNN

A deep learning project for automatic classification of mango leaf diseases using image-based Convolutional Neural Networks (CNNs).

## Project Overview

Mango plants are affected by several diseases that can reduce crop health, yield, and quality. Traditional disease identification commonly relies on visual inspection by farmers or agricultural experts, which can be time-consuming and dependent on experience.

This project explores an automated computer-vision approach in which a CNN learns visual patterns from mango leaf images and predicts the disease category of a new leaf image.

The project is being developed as a machine learning mini project using **Python, Google Colab, TensorFlow, and Keras**.

## Objectives

- Develop an image classification model for mango leaf disease detection.
- Automatically learn disease-related visual features from leaf images.
- Classify mango leaf images into healthy and disease categories.
- Evaluate the model using training and validation performance.
- Investigate techniques such as data augmentation and transfer learning to improve generalization and reduce overfitting.

## Disease Classes

The planned dataset contains **8 classes**, with approximately **500 images per class**:

1. Healthy
2. Anthracnose
3. Bacterial Canker
4. Cutting Weevil
5. Die Back
6. Gall Midge
7. Powdery Mildew
8. Sooty Mould

**Dataset size:** approximately 4,000 images.

## Methodology

The overall workflow of the project is:

```text
Mango Leaf Image Dataset
          |
          v
   Data Organization
          |
          v
 Image Preprocessing
          |
          v
    Data Augmentation
          |
          v
     CNN Training
          |
          v
 Validation & Evaluation
          |
          v
 Disease Classification
```

### 1. Dataset Preparation

The mango leaf dataset is organized according to disease classes. Each image has a corresponding class label.

The current dataset is approximately balanced, with around 500 images available for each of the eight intended classes.

### 2. Image Preprocessing

Before training, images are prepared for the neural network. Typical preprocessing includes:

- Resizing images to a consistent input dimension.
- Normalizing pixel values.
- Preparing class labels.
- Separating training and validation data.

### 3. Data Augmentation

Data augmentation can be used to increase the diversity of training examples and improve model generalization.

Possible augmentation operations include:

- Rotation
- Horizontal/vertical flipping where appropriate
- Zooming
- Translation
- Small changes in image appearance

Augmentation is particularly useful for reducing overfitting when the available dataset is limited.

### 4. CNN Architecture

The current model is a custom CNN implemented with TensorFlow/Keras.

The architecture shown in the current experiment contains:

- 3 convolutional layers
- 3 max-pooling layers
- Flatten layer
- Dense layer with 256 neurons
- Dropout layer
- Final classification layer

The convolutional layers learn spatial features from leaf images, while pooling reduces the spatial dimensions of extracted feature maps. The dense layers use these learned features for classification.

### 5. Model Training

The current experiment was trained for **10 epochs**.

The training output shows:

- Training accuracy reached approximately **99%**.
- Best validation accuracy reached approximately **91.37%** at Epoch 9.
- Validation performance fluctuated across epochs.
- The difference between training and validation accuracy indicates that the model is experiencing overfitting.

The current results demonstrate that the CNN is learning useful visual features, while further optimization is required to improve generalization.

## Current Model Performance

| Metric | Current Result |
|---|---:|
| Training accuracy | ~99.27% |
| Best validation accuracy | **91.37%** |
| Training loss at final epoch | ~0.0215 |
| Best validation loss observed | ~0.4896 |
| Training epochs | 10 |
| Current model parameters | ~22.25 million |

### Performance Interpretation

The high training accuracy indicates that the CNN has learned the training samples effectively. The validation accuracy reaching above 90% is a promising result for the current stage of the project.

However, the training-validation gap and fluctuating validation loss indicate overfitting. Future experiments will focus on improving generalization rather than simply increasing training accuracy.

## Planned Improvements

The next stages of development may include:

- Improving data augmentation.
- Adding appropriate regularization.
- Tuning the learning rate and optimizer.
- Using early stopping and model checkpointing.
- Fine-tuning the CNN architecture.
- Exploring transfer learning with established architectures such as EfficientNet or ResNet.
- Evaluating the final model using a separate test set.
- Generating a confusion matrix.
- Calculating precision, recall, and F1-score for each disease class.
- Testing the trained model on previously unseen mango leaf images.

## Evaluation Metrics

Model performance will not be judged using accuracy alone. The final evaluation will consider:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- Training vs. validation accuracy
- Training vs. validation loss

These metrics provide a more complete view of how well the model distinguishes between visually similar disease categories.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development and model-training environment |
| TensorFlow | Deep learning framework |
| Keras | Neural network development API |
| NumPy | Numerical computation |
| Matplotlib | Visualization and training-curve analysis |
| OpenCV / PIL | Image processing |
| Scikit-learn | Model evaluation |

## Project Structure

The repository can be organized as follows:

```text
cnn-mango-disease-detection/
│
├── README.md
├── notebooks/
│   └── mango_leaf_disease_detection.ipynb
│
├── dataset/
│   └── README.md
│
├── models/
│   └── trained_model/
│
├── results/
│   ├── accuracy_loss.png
│   └── confusion_matrix.png
│
└── requirements.txt
```

> The actual repository structure may differ depending on how the project is exported from Google Colab.

## Literature Background

Deep learning and computer vision have become important approaches for automated plant disease recognition. CNNs are particularly suitable for this problem because they can learn hierarchical image features such as edges, textures, shapes, color variations, and disease-related patterns directly from leaf images.

Previous plant-disease research has demonstrated the effectiveness of CNN-based image classification, including approaches based on preprocessing, augmentation, CNN training, and model fine-tuning. The literature reviewed for this project also reports strong classification performance for plant disease recognition using deep convolutional networks.

This project applies the same general deep-learning principle specifically to the classification of mango leaf diseases.

## Research and Development Status

### Completed

- [x] Mango leaf disease problem identified
- [x] Eight target disease/health classes defined
- [x] Dataset collected
- [x] CNN architecture implemented
- [x] Initial model training completed
- [x] Training and validation accuracy analyzed
- [x] Training and validation loss analyzed

### In Progress / Planned

- [ ] Finalize dataset preprocessing pipeline
- [ ] Resolve and verify the final output-class configuration
- [ ] Improve validation performance
- [ ] Reduce overfitting
- [ ] Compare custom CNN with transfer-learning models
- [ ] Evaluate using a separate test dataset
- [ ] Generate confusion matrix and classification report
- [ ] Select and save the final model
- [ ] Test real-world/unseen mango leaf images

## Important Implementation Note

The project is intended to contain **8 output classes**. The model summary from the current experiment shows a final dense layer with **10 outputs**. This configuration should be verified and corrected before the final model is reported, so that the output layer exactly matches the eight dataset classes.

This repository documents the project as an ongoing research and development effort; reported performance may change as the preprocessing pipeline, architecture, and evaluation methodology are improved.

## References

The project literature review is based on prior research in plant disease detection, image processing, neural networks, and CNN-based classification. The reference material used during the initial study includes work on:

- Leaf disease detection and grading using computer vision.
- Image processing and neural-network-based plant disease classification.
- Detection of unhealthy regions of plant leaves using texture features.
- Agricultural plant leaf disease detection using image processing.
- Classification of diseased plant leaves using neural-network algorithms.
- Automatic disease detection and classification of plant leaves.

## Author

**Soumyadip Jana**

B.Tech Computer Science and Engineering  
Adamas University, West Bengal

---

### Project Status

**Current stage:** CNN implementation and performance optimization

**Best validation accuracy in the current experiment:** **91.37%**

The goal of the next development stage is to improve generalization and establish a reliable final model for mango leaf disease classification.
