# Model Evaluation

This document explains how the models are evaluated, what each evaluation metric means, and how prediction confidence should be interpreted.

---

# Evaluation Pipeline

After every training epoch, the model is evaluated on a validation dataset that was not used during training.

The evaluation process consists of:

```
Validation Dataset

↓

Model Prediction

↓

Compare with Ground Truth

↓

Compute Metrics

↓

Save Best Model
```

The objective is to measure how well the model generalizes to unseen data rather than how well it memorizes the training data.

---

# Classification Outcomes

Every prediction belongs to one of four categories.

| Actual | Predicted | Outcome |
|---------|-----------|---------|
| REAL | REAL | True Positive (TP) |
| REAL | FAKE | False Negative (FN) |
| FAKE | FAKE | True Negative (TN) |
| FAKE | REAL | False Positive (FP) |

These four values are used to compute all evaluation metrics.

---

# Confusion Matrix

A confusion matrix summarizes the model's predictions.

```
                    Predicted

                REAL        FAKE

Actual REAL      TP          FN

Actual FAKE      FP          TN
```

A good model produces:

- High TP
- High TN
- Low FP
- Low FN

The confusion matrix provides more information than overall accuracy because it shows the types of mistakes made by the classifier.

---

# Accuracy

Accuracy measures the percentage of correctly classified samples.

Formula

```
Accuracy

=

(TP + TN)

/

(TP + TN + FP + FN)
```

Accuracy answers the question:

> **How many predictions were correct overall?**

Although accuracy is intuitive, it can be misleading when classes are imbalanced.

---

# Precision

Precision measures how many predicted REAL samples were actually REAL.

Formula

```
Precision

=

TP

/

(TP + FP)
```

High precision means the model rarely produces false alarms.

---

# Recall

Recall measures how many actual REAL samples were correctly identified.

Formula

```
Recall

=

TP

/

(TP + FN)
```

High recall means the model misses very few genuine samples.

---

# F1 Score

The F1 Score combines precision and recall into a single metric.

Formula

```
F1

=

2 × Precision × Recall

/

Precision + Recall
```

It is particularly useful when balancing false positives and false negatives is important.

---

# ROC Curve

The Receiver Operating Characteristic (ROC) Curve illustrates how the model behaves under different classification thresholds.

```
True Positive Rate

^

|

|

|

|________________________>

False Positive Rate
```

Each point on the curve corresponds to a different decision threshold.

A curve closer to the upper-left corner indicates better classification performance.

---

# AUC Score

The Area Under the ROC Curve (AUC) summarizes the ROC curve using a single value.

```
AUC = 1.0
```

represents perfect classification.

```
AUC = 0.5
```

represents random guessing.

Higher AUC values indicate better class separability.

---

# Confidence Score

The application displays a confidence score with every prediction.

Example

```
Prediction

REAL

Confidence

96.4%
```

The confidence score represents the model's estimated probability for its prediction.

Examples:

```
0.98

Very confident
```

```
0.82

Moderately confident
```

```
0.55

Low confidence
```

A high confidence score does **not** guarantee that the prediction is correct. It only reflects how confident the model is based on the learned patterns.

---

# Video Confidence Calculation

For videos, confidence is computed after analyzing multiple frames.

```
Video

↓

Extract Frames

↓

Predict Every Frame

↓

Average Frame Probabilities

↓

Final Confidence
```

Example

| Frame | Probability (REAL) |
|------:|-------------------:|
| 1 | 0.93 |
| 2 | 0.89 |
| 3 | 0.95 |
| 4 | 0.91 |

Average probability

```
(0.93 + 0.89 + 0.95 + 0.91) / 4

=

0.92
```

Final prediction

```
REAL

Confidence

92%
```

Averaging reduces the influence of noisy or corrupted frames.

---

# Current Model Performance

| Metric | Score |
|---------|------:|
| Accuracy | **95.81%** |
| Precision | **96.23%** |
| Recall | **95.38%** |
| F1 Score | **95.80%** |
| AUC | **0.9847** |

These values summarize the overall performance of the video classification model on the evaluation dataset.

---

# Current Limitations

The current evaluation has several limitations:

- Image model metrics have not yet been reported separately.
- Cross-dataset evaluation has not been performed.
- Adversarial robustness has not been tested.
- Confidence calibration has not been evaluated.
- Performance may vary on unseen datasets and real-world media.

---

# Future Evaluation Improvements

Future work includes:

- Cross-validation
- External dataset evaluation
- Precision-Recall curves
- Calibration plots
- Confidence interval estimation
- Explainability using Grad-CAM
- Robustness testing against compressed and low-quality media
- Benchmarking against additional deepfake detection models

---

# Summary

The evaluation framework measures model performance using standard binary classification metrics, including Accuracy, Precision, Recall, F1 Score, ROC, and AUC. Video predictions are generated by averaging frame-level probabilities, producing a stable confidence score for the entire video. While the current results demonstrate strong performance, future work will focus on broader benchmarking, calibration, and robustness evaluation.