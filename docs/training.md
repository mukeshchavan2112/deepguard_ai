# Training Guide

This document explains how the image and video detection models were trained. Both models are based on the **Xception convolutional neural network** and use **transfer learning** to adapt ImageNet features for deepfake detection.

---

# Overview

The repository contains two training notebooks.

| Notebook | Purpose |
|----------|---------|
| `train_image_model.ipynb` | Trains the image classification model |
| `train_video_model.ipynb` | Trains the video frame classification model |

Although the datasets differ, both notebooks follow the same transfer learning pipeline.

---

# Why Xception?

Xception (Extreme Inception) is a deep convolutional neural network introduced by Google.

Instead of using standard convolutions, it employs **depthwise separable convolutions**, allowing the network to learn richer visual representations while using fewer parameters than many traditional CNNs.

For deepfake detection, Xception is particularly effective because it captures subtle visual artifacts such as:

- Blending inconsistencies
- Compression artifacts
- Texture irregularities
- Facial manipulation traces

Rather than training a CNN from scratch, the project fine-tunes a pretrained Xception model.

---

# Transfer Learning

Training a deep CNN from scratch requires millions of images and significant computational resources.

Instead, transfer learning starts with a model already trained on ImageNet.

The pretrained model already understands generic visual features such as:

- Edges
- Shapes
- Textures
- Colors
- Object parts

The network is then adapted to distinguish between **REAL** and **FAKE** media.

This approach significantly reduces training time while improving performance on smaller datasets.

---

# Two-Stage Training Strategy

Both notebooks use a two-stage training process.

## Stage 1 – Feature Extraction

Initially, all convolutional layers of Xception are frozen.

Only the custom classification head is trained.

This allows the newly added layers to learn the deepfake classification task without modifying the pretrained feature extractor.

---

## Stage 2 – Fine Tuning

After the classifier stabilizes, the upper layers of Xception are unfrozen.

A very small learning rate is used so that pretrained features are adjusted gradually.

Fine tuning enables the model to specialize in detecting deepfake artifacts while preserving useful ImageNet features.

---

# Image Model Training

The image notebook performs the following steps.

## Dataset Loading

Images are loaded from the training directories.

Each image is assigned one of two labels:

- REAL
- FAKE

---

## Image Preprocessing

Before training, every image is

- resized to **299 × 299**
- converted to RGB
- normalized using Xception preprocessing

The preprocessing function ensures consistency between training and inference.

---

## Data Augmentation

To improve generalization, random transformations are applied during training.

Typical augmentations include:

- Horizontal flipping
- Rotation
- Zoom
- Translation
- Brightness variation

Data augmentation reduces overfitting by exposing the model to many visual variations.

---

## Model Architecture

The image classifier consists of

```
Input
↓

Xception (ImageNet weights)

↓

GlobalAveragePooling2D

↓

Dense (ReLU)

↓

Dropout

↓

Dense (Sigmoid)

↓

Probability of REAL
```

The final sigmoid neuron outputs a probability between 0 and 1.

---

## Loss Function

Binary Cross Entropy

Used because the task is binary classification.

---

## Optimizer

Adam optimizer

A small learning rate is used during fine tuning to avoid destroying pretrained weights.

---

## Model Saving

After training completes, the best-performing model is saved as

```
models/xception_image_model.keras
```

---

# Video Model Training

The video notebook follows a similar process but operates on extracted video frames.

---

## Frame Extraction

Videos cannot be processed directly by the CNN.

Instead,

- frames are extracted
- sampled at regular intervals
- stored as individual images

Each frame inherits the label of its original video.

---

## Frame Preprocessing

Every frame undergoes

- resizing
- normalization
- Xception preprocessing

The resulting tensors are then used for training.

---

## Model Architecture

The architecture is identical to the image model.

Only the training data differs.

---

## Video Inference Strategy

During inference

```
Video

↓

Extract Frames

↓

Predict Each Frame

↓

Average Frame Probabilities

↓

Final Prediction
```

Each frame receives its own probability.

The average probability becomes the prediction for the entire video.

This approach is computationally efficient and allows the system to identify manipulated regions across multiple frames.

---

# Evaluation

After each epoch, the model is evaluated on a validation dataset.

Common evaluation metrics include

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

The best-performing checkpoint is saved automatically.

---

# Output Models

After successful training, two independent models are produced.

```
models/

├── xception_image_model.keras
└── xception_video_model.keras
```

Although these models are trained separately, both use the same Xception architecture and binary classification pipeline.

---

# Reproducing the Training

1. Install all dependencies.

2. Prepare the datasets.

3. Open the required notebook.

4. Execute every notebook cell sequentially.

5. Wait for training to finish.

6. The trained model will be saved automatically.

---

# Future Improvements

Potential improvements include:

- Larger and more diverse datasets
- Learning rate scheduling
- Mixed precision training
- Hyperparameter optimization
- Temporal video models (LSTM, 3D CNN, Transformers)
- Model quantization for faster inference
- Cross-dataset evaluation