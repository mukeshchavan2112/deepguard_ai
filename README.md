# DeepGuard AI

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Flask](https://img.shields.io/badge/Flask-3.x-black)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.19-orange)
![Keras](https://img.shields.io/badge/Keras-Deep_Learning-red)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer_Vision-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

DeepGuard AI is a web application for detecting AI-generated and manipulated images and videos. It uses **Xception-based transfer learning** to classify uploaded media as **REAL** or **FAKE**, returning a confidence score along with frame-level analysis for videos. The backend is built with **Flask**, while the deep learning pipeline is implemented using **TensorFlow/Keras**.

---

## Features

- Detect manipulated **images** using a fine-tuned Xception model.
- Detect manipulated **videos** through frame-wise analysis.
- Display **REAL / FAKE** prediction with confidence score.
- Show per-frame predictions for uploaded videos.
- REST API for programmatic inference.
- Transfer learning using ImageNet pretrained Xception.
- Built using Flask, TensorFlow, OpenCV and Pillow.

---

## Architecture

```mermaid
flowchart TD

A[User Uploads Image / Video]

A --> B{Media Type}

B -->|Image| C[Image Preprocessing]
B -->|Video| D[Frame Extraction]

C --> E[Xception Image Model]
D --> F[Xception Video Model]

E --> G[Prediction]
F --> H[Frame Predictions]

H --> I[Average Frame Probability]

G --> J[REAL / FAKE]
I --> J

J --> K[Web UI / JSON API]
```

---

## Documentation

The repository contains additional technical documentation.

| File | Description |
|------|-------------|
| docs/training.md | Detailed explanation of both training notebooks |
| docs/design.md | Internal working, design decisions and implementation rationale |
| docs/evaluation.md | Metrics, ROC, confusion matrix and confidence scoring |
| docs/datasets.md | Dataset organization, preprocessing and limitations |

---

## Table of Contents

- Features
- Architecture
- Documentation
- How It Works
- Tech Stack
- Project Structure
- Model Details
- Application Flow
- API Reference
- Setup & Installation
- Running the Application
- Training
- Model Performance
- Known Limitations
- Roadmap
- License

---

# How It Works

At a high level:

1. The user uploads an image or video.
2. Flask validates the uploaded file and determines its media type.
3. Images are passed directly to the image model.
4. Videos are sampled into multiple frames, and each frame is analyzed independently.
5. Predictions are aggregated into a final REAL/FAKE decision.
6. The application displays the prediction, confidence score and (for videos) frame-wise results.

---

# Tech Stack

| Layer | Technology |
|--------|------------|
| Backend | Python, Flask |
| Deep Learning | TensorFlow, Keras |
| CNN Architecture | Xception |
| Image Processing | OpenCV, Pillow |
| Frontend | HTML, CSS, JavaScript |
| Training | Google Colab, Jupyter Notebook |

---

# Project Structure

```text
deepguard_ai/
│
├── app.py
├── utils.py
├── requirements.txt
│
├── train_image_model.ipynb
├── train_video_model.ipynb
│
├── templates/
│   ├── index.html
│   ├── result_image.html
│   └── result_video.html
│
├── models/
│   ├── xception_image_model.keras
│   └── xception_video_model.keras
│
├── uploads/
│
└── docs/
    ├── training.md
    ├── design.md
    ├── evaluation.md
    └── datasets.md
```

The trained model weights are not included in the repository because of GitHub's file size limitations. They can either be generated using the provided training notebooks or replaced with your own compatible `.keras` models.

# Model Details

The project uses **two separately trained deep learning models** that share the same **Xception architecture**.

- **Image Model** – Classifies uploaded images directly.
- **Video Model** – Classifies sampled video frames and combines the predictions into a single video-level result.

Both models use **transfer learning**, where Xception is initialized with ImageNet weights before being fine-tuned for deepfake detection.

### Shared Architecture

```text
Input (299 × 299 × 3)
        │
        ▼
Pretrained Xception Backbone
        │
        ▼
GlobalAveragePooling2D
        │
        ▼
Dense (512, ReLU)
        │
        ▼
Dropout (0.4)
        │
        ▼
Dense (1, Sigmoid)
        │
        ▼
Probability of REAL
```

### Image Model

- Fine-tuned Xception model
- Input size: **299 × 299**
- Transfer learning with ImageNet weights
- Binary classification (**REAL / FAKE**)
- Saved as:

```text
models/xception_image_model.keras
```

### Video Model

The video model uses the same Xception architecture but is trained separately on video frames.

Instead of processing an entire video at once, it:

1. Extracts frames from the uploaded video.
2. Resizes each frame to **299 × 299**.
3. Classifies every sampled frame.
4. Computes the mean probability across all sampled frames.
5. Returns a final REAL / FAKE prediction.

Saved as:

```text
models/xception_video_model.keras
```

For a complete explanation of the model architecture, transfer learning strategy, frame sampling pipeline, and design decisions, see **docs/design.md**.

---

# Application Flow

## Web Interface

```text
User Upload
      │
      ▼
Flask Application
      │
      ▼
Media Validation
      │
      ▼
Image or Video?
   │           │
   ▼           ▼
Image      Extract Frames
   │           │
   ▼           ▼
Prediction  Frame Predictions
   │           │
   └──────┬────┘
          ▼
Final Prediction
          │
          ▼
Display Result
```

### Image Flow

1. User uploads an image.
2. Flask validates the file.
3. The image is resized and preprocessed.
4. The image model predicts **REAL** or **FAKE**.
5. The prediction and confidence score are displayed.

### Video Flow

1. User uploads a video.
2. Flask extracts sampled frames.
3. Every frame is preprocessed.
4. The video model predicts each frame independently.
5. Frame probabilities are averaged.
6. Final prediction and frame-wise results are displayed.

---

# API Reference

## POST /

Primary endpoint used by the web interface.

Accepts multipart form data.

### Request

| Field | Description |
|-------|-------------|
| media | Uploaded image or video |

### Response

Returns an HTML page displaying

- Prediction
- Confidence
- Uploaded media
- Frame analysis (videos)

---

## POST /upload

REST endpoint used by the frontend JavaScript.

Accepts:

```text
multipart/form-data
```

Field name:

```text
image
```

(accepts both images and videos)

### Example Response

```json
{
    "prediction": "REAL",
    "confidence": 0.94,
    "frame_results": [],
    "face_count": 1,
    "suspicion_score": 0.06,
    "risk_level": "Low",
    "risk_factors": [],
    "quality_metrics": {
        "blur_score": 0.75,
        "brightness": 0.60,
        "contrast": 0.55,
        "edge_density": 0.42
    }
}
```

> **Note**
>
> The current implementation returns placeholder values for quality metrics. Automatic computation of blur, brightness, contrast, and edge density using OpenCV is planned for a future release.

### Error Codes

| Code | Description |
|------|-------------|
| 400 | Invalid or unsupported file |
| 500 | Model loading or inference error |

---

## GET /uploads/<filename>

Serves uploaded media files back to the browser so they can be displayed alongside the prediction results.

# Setup & Installation

## 1. Clone the Repository

```bash
git clone https://github.com/mukeshchavan2112/deepguard_ai.git
cd deepguard_ai
```

---

## 2. Create a Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4. Add the Trained Models

The trained model weights are not included in this repository because of GitHub's file size restrictions.

Create the following directory:

```text
models/
├── xception_image_model.keras
└── xception_video_model.keras
```

You can either:

- Train both models using the provided notebooks.
- Use your own compatible `.keras` models.

Detailed training instructions are available in **docs/training.md**.

---

## 5. Environment Configuration

For production deployments, avoid hardcoding secrets inside `app.py`.

Example:

```bash
export SECRET_KEY="your-secret-key"
```

On Windows:

```cmd
set SECRET_KEY=your-secret-key
```

---

# Running the Application

Start the Flask development server:

```bash
python app.py
```

The application runs on

```
http://localhost:5000
```

Open your browser and upload an image or video for analysis.

For production deployments, use a production WSGI server such as **Gunicorn** or **Waitress**, and disable Flask debug mode.

---

# Training

The repository includes two notebooks:

- `train_image_model.ipynb`
- `train_video_model.ipynb`

Both notebooks implement transfer learning using the Xception architecture followed by fine-tuning.

They include:

- Dataset loading
- Data preprocessing
- Data augmentation
- Model construction
- Two-stage transfer learning
- Evaluation
- Model checkpointing
- Saving trained weights

📖 A complete walkthrough of every notebook is available in **docs/training.md**.

---

# Model Performance

The video model achieved the following results on the evaluation dataset.

| Metric | Score |
|---------|------:|
| Accuracy | **95.81%** |
| Precision | **96.23%** |
| Recall | **95.38%** |
| F1 Score | **95.80%** |
| AUC | **0.9847** |

The application displays a confidence score together with every prediction.

> **Important**
>
> The confidence score displayed by the application represents the model's prediction confidence and should not be interpreted as a guarantee that the prediction is correct.

For a complete discussion of:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC Curve
- Confusion Matrix
- Confidence Scoring

see **docs/evaluation.md**.

---

# Known Limitations

- Video analysis is based on frame-wise classification followed by probability averaging. Temporal relationships between frames are not modeled.
- Quality metrics returned by the API are currently placeholder values.
- Uploaded files are not automatically deleted after inference.
- No user authentication or scan history is currently implemented.
- Performance depends heavily on the diversity and quality of the training dataset.
- Predictions should be treated as probabilistic estimates rather than definitive proof of media manipulation.

---