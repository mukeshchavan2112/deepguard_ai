# Design Decisions

This document explains how DeepGuard AI performs deepfake detection and the reasoning behind the major design choices made during development.

---

# Design Goals

The primary objectives of this project were:

- Build a practical deepfake detection system for both images and videos.
- Achieve high detection accuracy while keeping inference fast.
- Design a modular architecture so that models can be replaced or upgraded easily.
- Keep deployment simple using Flask and TensorFlow.
- Create an implementation that is easy to understand and extend.

---

# Overall System Architecture

```
                 User
                  │
                  ▼
           Flask Web Server
                  │
          ┌───────┴────────┐
          │                │
          ▼                ▼
      Image Upload     Video Upload
          │                │
          ▼                ▼
 Image Preprocessing   Frame Extraction
          │                │
          ▼                ▼
 Xception Image Model  Xception Video Model
          │                │
          └───────┬────────┘
                  ▼
        Prediction Generation
                  │
                  ▼
         Web Interface / API
```

The application follows a modular pipeline where preprocessing, inference, and result generation are independent components.

---

# Why Xception?

Selecting the model architecture is one of the most important design decisions.

The project uses **Xception**, a convolutional neural network introduced by Google that is built on **depthwise separable convolutions**.

Compared to many traditional CNNs, Xception provides:

- Higher classification accuracy
- Better computational efficiency
- Fewer trainable parameters
- Strong feature extraction capability
- Excellent performance on image manipulation tasks

Deepfake detection often depends on recognizing very subtle visual artifacts. Xception has consistently demonstrated strong performance on datasets such as FaceForensics++ and is widely used as a baseline architecture in deepfake research.

---

# Why Transfer Learning?

Training a deep neural network from scratch requires:

- Large datasets
- Significant computational resources
- Long training times

Instead, the project uses **transfer learning**.

The pretrained ImageNet weights already contain useful visual knowledge such as:

- Edges
- Shapes
- Textures
- Object structures

Fine-tuning these pretrained features allows the model to adapt quickly to deepfake detection while requiring much less training data.

Benefits include:

- Faster convergence
- Reduced overfitting
- Better accuracy
- Lower computational cost

---

# Why Two Separate Models?

Instead of using a single model for both images and videos, the project trains two independent models.

```
Image
   │
   ▼
Image Model

Video
   │
   ▼
Video Model
```

Although both models share the same Xception architecture, they are trained independently.

Reasons:

- Images and video frames have different data distributions.
- Training separately simplifies experimentation.
- Each model can be updated without affecting the other.
- Different preprocessing pipelines can be used if needed.

This design also makes future upgrades easier.

---

# Why Frame-Based Video Detection?

Videos are sequences of hundreds or thousands of frames.

Processing an entire video directly would require specialized architectures such as:

- LSTM
- ConvLSTM
- 3D CNN
- Vision Transformers

These models require significantly more computational resources.

Instead, DeepGuard AI follows a frame-based approach.

```
Video

↓

Extract Frames

↓

Predict Every Frame

↓

Average Predictions

↓

Final Result
```

Advantages:

- Simpler implementation
- Lower memory usage
- Faster inference
- Easy debugging
- Independent frame analysis

Although temporal relationships between frames are ignored, this approach provides an excellent balance between performance and complexity for a first version of the project.

---

# Why Average Frame Predictions?

Each extracted frame produces its own probability.

Example:

```
Frame 1   0.91

Frame 2   0.95

Frame 3   0.89

Frame 4   0.94
```

Average probability

```
(0.91 + 0.95 + 0.89 + 0.94) / 4

= 0.9225
```

Final prediction:

```
REAL
```

Averaging reduces the influence of noisy or low-quality frames and produces a more stable prediction than relying on a single frame.

---

# Why Binary Classification?

The system predicts only two classes:

- REAL
- FAKE

This simplifies:

- Training
- Evaluation
- Deployment
- User interpretation

The output layer therefore contains a single sigmoid neuron that produces a probability between 0 and 1.

---

# Why Sigmoid Instead of Softmax?

The project uses a sigmoid activation because the task is binary classification.

```
0.00 -------------------- 1.00

FAKE                 REAL
```

Values closer to:

- **0** indicate FAKE
- **1** indicate REAL

Softmax is generally used for multiclass classification, whereas sigmoid is more appropriate for binary classification.

---

# Why Flask?

The backend is implemented using Flask because it is:

- Lightweight
- Easy to learn
- Easy to deploy
- Flexible
- Well suited for machine learning inference APIs

Flask allows the application to integrate the trained TensorFlow models with a simple web interface while exposing REST endpoints for programmatic access.

---

# Why OpenCV?

OpenCV is used for video processing because it provides efficient tools for:

- Reading videos
- Extracting frames
- Image resizing
- Color conversion
- Basic image processing

It integrates well with NumPy and TensorFlow, making it a practical choice for preprocessing media before inference.

---

# Why Keep Training and Inference Separate?

Training notebooks and the Flask application are intentionally separated.

```
Training

↓

Saved Model (.keras)

↓

Inference Application
```

Benefits include:

- Cleaner codebase
- Easier maintenance
- Faster deployment
- Models can be retrained without changing application code
- Easier experimentation with different architectures

---

# Design Trade-offs

Every engineering decision involves trade-offs.

| Decision | Advantage | Limitation |
|----------|-----------|------------|
| Xception | High accuracy | Larger than lightweight CNNs |
| Transfer Learning | Faster training | Depends on pretrained features |
| Frame Averaging | Simple and efficient | Ignores temporal information |
| Two Separate Models | Modular design | Requires maintaining two models |
| Flask | Easy deployment | Not designed for extremely high traffic |

---

# Future Design Improvements

Several architectural improvements are planned:

- Temporal sequence models (LSTM, ConvLSTM, 3D CNN)
- Vision Transformer (ViT) based classifiers
- Face detection before inference
- Automatic quality assessment
- Explainable AI techniques such as Grad-CAM
- Model quantization for edge deployment
- Docker-based deployment
- GPU inference optimization

---

# Summary

DeepGuard AI was designed to balance **accuracy, simplicity, and maintainability**. By combining transfer learning, Xception, frame-based video analysis, and a lightweight Flask backend, the project provides a practical deepfake detection system that is easy to understand, deploy, and extend for future research.