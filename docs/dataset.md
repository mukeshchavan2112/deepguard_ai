# Datasets

This document describes the datasets used to train DeepGuard AI, how they are organized, and the preprocessing steps performed before training.

---

# Overview

DeepGuard AI currently uses the **UADFV (University at Albany DeepFake Video)** dataset for training and evaluation.

UADFV is one of the earliest publicly available deepfake datasets and contains both genuine and manipulated facial videos.

The project trains two independent models:

- **Image Model** – trained on images extracted from the dataset.
- **Video Model** – trained on frames extracted from videos.

Both models ultimately learn to classify media into one of two categories:

- **REAL**
- **FAKE**

---

# Why UADFV?

UADFV was selected because it provides:

- High-quality real and fake videos
- Clearly labeled classes
- Public availability for research
- Suitable size for experimentation
- Realistic face-swapping manipulations

Although newer datasets are larger, UADFV is well suited for demonstrating a complete deepfake detection pipeline.

---

# Dataset Statistics

| Category | Count |
|----------|------:|
| Real Videos | 49 |
| Fake Videos | 49 |
| Total Videos | 98 |

The dataset is balanced, meaning both classes contain an equal number of samples. Balanced datasets help reduce bias during training.

---

# Image Dataset Generation

The image model is **not trained directly on videos**.

Instead, images are extracted from the videos.

```
Video

↓

Frame Extraction

↓

Individual Images

↓

REAL / FAKE Labels

↓

Image Dataset
```

Each extracted frame inherits the label of its original video.

For example:

```
Original Video

REAL

↓

Every Extracted Frame

↓

REAL
```

The same process is applied to fake videos.

---

# Video Dataset Preparation

The video model also operates on extracted frames.

During training:

1. Videos are loaded.
2. Frames are sampled at regular intervals.
3. Each frame is resized.
4. Frames inherit the video's label.
5. The model is trained using these labeled frames.

Although the model learns from individual frames, predictions are combined during inference to produce a single result for the entire video.

---

# Dataset Directory Structure

A typical dataset organization is shown below.

```
dataset/

├── train/
│   ├── real/
│   └── fake/
│
├── validation/
│   ├── real/
│   └── fake/
│
└── test/
    ├── real/
    └── fake/
```

This structure is compatible with TensorFlow's image dataset utilities.

---

# Data Preprocessing

Before training, every image or video frame undergoes several preprocessing steps.

## Image Resizing

All inputs are resized to

```
299 × 299
```

which matches the expected input size of Xception.

---

## Color Conversion

Images are converted to RGB format if necessary.

This ensures consistent input regardless of the original file format.

---

## Normalization

Pixel values are preprocessed using TensorFlow's Xception preprocessing function.

Normalization ensures that inference follows the same preprocessing pipeline used during training.

---

## Data Augmentation

The image training pipeline applies random transformations to improve generalization.

Typical augmentations include:

- Horizontal flipping
- Rotation
- Zoom
- Translation
- Brightness adjustments

These augmentations expose the model to many variations of the same image and help reduce overfitting.

---

# Why Frame Extraction?

Processing an entire video requires sequence-based neural networks such as:

- LSTM
- ConvLSTM
- 3D CNN
- Video Transformers

These architectures are computationally expensive.

Instead, DeepGuard AI converts videos into individual frames.

Advantages include:

- Simpler implementation
- Faster training
- Lower memory usage
- Easier debugging
- Compatibility with standard CNN architectures

---

# Dataset Limitations

Although UADFV is useful for research and experimentation, it has several limitations.

- Small dataset size
- Limited number of identities
- Limited manipulation techniques
- Limited diversity in lighting and backgrounds
- Older deepfake generation methods compared to modern AI-generated content

Because of these limitations, performance on real-world media may differ from performance on the evaluation dataset.

---

# Future Dataset Improvements

Future versions of DeepGuard AI may incorporate larger and more diverse datasets, including:

- FaceForensics++
- Celeb-DF
- DFDC (DeepFake Detection Challenge)
- DeepFakeTIMIT
- ForgeryNet

Training on multiple datasets can improve generalization and robustness across different manipulation techniques.

---

# Ethical Considerations

Deepfake detection systems should be used responsibly.

Predictions produced by the model should **not** be treated as definitive evidence that media is authentic or manipulated.

The system is intended to assist human decision-making rather than replace it. Any important decisions should be supported by additional forensic analysis and human review.

---

# Summary

DeepGuard AI currently uses the UADFV dataset to train separate image and video detection models. Videos are converted into labeled frames, resized to **299 × 299**, preprocessed using the Xception pipeline, and used for transfer learning. While UADFV provides a solid foundation for experimentation, future versions of the project will incorporate larger and more diverse datasets to improve real-world performance and robustness.