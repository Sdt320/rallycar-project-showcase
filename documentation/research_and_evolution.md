# Research Details and Project Evolution

> **Portfolio showcase only.** This document summarizes the documented research progression from initial project planning through the updated Version 2 architecture. It excludes proprietary source code, private datasets, model weights, and confidential identifiers.

RallyCar (Cardamom Quality Grading) evolved from an initial exploratory dual-pipeline concept—comparing rule-based OpenCV image processing against multi-model server-side AI—into an on-device hybrid mobile computer vision and deep learning system.

---

## 1. Starting Points: Initial Research and Planning (Phase 1 / Week 1)

### Problem Statement & Motivation
Cardamom market valuation depends heavily on pod size, color uniformity, and physical defects. Traditional manual grading is subjective, time-consuming, and inconsistent across human graders. The initial research goal was to design an automated grading workflow capable of:
- Extracting objective, reproducible pod measurements (length, diameter, color, and shape descriptors).
- Comparing an **explainable rule-based pipeline** against a **scalable AI model-based pipeline**.

### Initial Two-Approach Comparison

| Dimension | Manual / Rule-Based Pipeline | Model-Based Pipeline (Initial Concept) |
|---|---|---|
| **Segmentation** | Thresholding and contour detection (OpenCV) | Segment Anything Model (SAM) for pod masks |
| **Detection / Counting** | Contour-based counting | YOLOv8 object detection |
| **Feature Extraction / Classification** | Ellipse fitting (size/aspect ratio), LAB/HSV color, rule thresholds | DINOv2 / EfficientNet classifier |
| **Strengths** | Simple, explainable, reproducible | Higher accuracy, scalable across visual variations |
| **Limitations** | Sensitive to lighting, shadows, and background clutter | Required labeled training data and GPU resources |

### Early Team & System Planning
- **Three-Member Division (Exploratory Phase):**
  - *Member 1:* Manual rule-based OpenCV pipeline.
  - *Member 2:* Model-based AI pipeline (SAM + YOLOv8 + DINOv2).
  - *Member 3:* Backend/UI integration and database persistence.
- **Initial Exploratory Stack:** Python, OpenCV, `scikit-image`, PyTorch, TensorFlow, SAM, YOLOv8, DINOv2/EfficientNet, FastAPI (`/collect-data`, `/classify-image`), Streamlit dashboard, and SQLite/PostgreSQL.

### Exploratory 9-Step Workflow
1. **Pod Size with Reference Object:** Top-down image capture under consistent lighting; morphological noise cleanup; circular reference object (coin) detection for pixel-to-millimeter calibration.
2. **Color Extraction:** Mask each pod contour in LAB or HSV color space and compute average channel values.
3. **Shape Analysis:** Fit contours/ellipses to derive aspect ratio ($\text{length} / \text{diameter}$), roundness ($4\pi \times \text{area} / \text{perimeter}^2$), and edge irregularity cues.
4. **Per-Pod Metadata Generation:** Record length (mm), diameter (mm), aspect ratio, LAB/HSV averages, and shape descriptors in JSON/CSV.
5. **Batch Statistics:** Aggregate pod count, average size, average color, and variance across a lot.
6. **Rule-Based Grading:** Classify pods into **Extra Bold**, **Bold**, **Normal**, or **Defective** based on size, color (deep green vs. pale), and defect thresholds, plus grade/price estimation.
7. **Model-Based Comparison Phase:** Run SAM + YOLOv8 + DINOv2/EfficientNet on the same batches and benchmark against the rule-based baseline.
8. **API & Dashboard Integration:** Expose FastAPI endpoints and render annotated pods, metadata, grade, and price in Streamlit.
9. **Testing & Documentation:** Evaluate accuracy, latency, and explainability across both pipelines.

### Initial Requirements & Dataset Design
- **Functional Design Targets:** Accept batch images (e.g., 50g samples) with a coin/ruler reference on a neutral background with minimal glare/shadows, captured top-down.
- **Target Benchmarks (Design Phase):** Size measurement tolerance within $\pm 0.5\text{ mm}$ and batch processing under $5\text{ seconds}$ (illustrative design targets from initial planning).
- **Target Dataset Structure (~400–800 batch images; 100–200 per grade):**
  - Categories: `ExtraBold` (large, deep green, uniform), `Bold` (slightly smaller, minor variation), `Normal` (mixed sizes, lighter color), and `Defective` (cracked, shriveled, discolored).
  - Planned directory layout and `labels.csv` schema (`image_name`, `grade`, `weight`, `pod_count`, `notes`):

```text
cardamom_dataset/
├── ExtraBold/
│   ├── batch1.jpg
│   └── ...
├── Bold/
│   ├── batch3.jpg
│   └── ...
├── Normal/
│   ├── batch5.jpg
│   └── ...
├── Defective/
│   ├── batch7.jpg
│   └── ...
└── labels.csv
```

---

## 2. Research Update: Version 2 Hybrid Mobile & Geometry-Driven System

As the project moved beyond the initial server-prototype concept (FastAPI/Streamlit + SAM/DINOv2 + ellipse approximation), **Version 2** consolidated detection and segmentation into a single lightweight model and replaced boundary-sensitive ellipse fitting with internal geometry methods suited for offline, real-time mobile execution.

### Why the Approach Changed
1. **Single-Stage On-Device Segmentation:** Replacing separate SAM + YOLOv8 + DINOv2 stages with a **custom-trained YOLOv8 instance segmentation model** exported to TensorFlow Lite (`.tflite`, float16 precision) enabled mobile deployment without GPU servers.
2. **Geometry-Driven Measurement vs. Boundary Approximations:** Bounding boxes overestimate dimensions due to orientation and background inclusion, while contour distance extremes and ellipse fitting are sensitive to irregular curvature, noise, and imperfect boundaries. Version 2 adopted **Distance Transform** (for thickness/diameter) and **Second-Order Image Moments** (for principal-axis length).

### Version 2 Layered Architecture
1. **Presentation & Hardware Interface Layer (Flutter / Dart):**
   - Manages camera initialization, auto-focus, exposure control, image capture, result overlays, and historical trend views.
   - Executes heavy inference in background **Dart isolates** to keep the UI responsive.
2. **AI Inference Layer (YOLOv8 Instance Segmentation via TensorFlow Lite):**
   - Preprocesses input images using aspect-ratio-preserving **letterboxing** (e.g., $640 \times 640$) and floating-point normalization.
   - Outputs a **detection tensor** (bounding boxes, class probabilities, mask coefficients) and a **prototype tensor** (spatial feature maps).
   - Applies **Non-Maximum Suppression (NMS)**, combines mask coefficients with prototype tensors, applies sigmoid activation, and rescales binary masks back to the original image dimensions for both **cardamom pods** and the **reference coin**.
3. **Native Computer Vision Layer (C++ / OpenCV via Dart FFI):**
   - Receives binary masks as memory pointers over **Dart Foreign Function Interface (FFI)** to avoid serialization overhead.
   - Runs mask refinement, coin scale calibration, distance transform diameter computation, and moment-based length projection.
4. **Data Management Layer (SQLite):**
   - Persists local measurement records (timestamp, pod count, median diameter, average length, grading output, and processed image reference).

*(Note: As documented in the main [README](../README.md), the mobile application layer subsequently transitioned from Flutter to native Android using Kotlin, Jetpack Compose, CameraX, and JNI/Android NDK while maintaining the on-device TFLite/YOLOv8 + C++/OpenCV + SQLite architecture.)*

### Version 2 Measurement Methodology & Mathematical Formulation

1. **Mask Refinement:** Morphological opening/closing removes small artifacts and gaps, followed by contour filling to produce solid object masks.
2. **Scale Calibration (Reference Coin):** Fits geometry to the segmented coin mask to obtain its pixel diameter and compute a pixel-to-millimeter conversion factor:

$$\text{Scale}_{mm/px} = \frac{\text{Actual Coin Diameter (mm)}}{\text{Measured Coin Diameter (pixels)}}$$

3. **Diameter Estimation (Distance Transform):** Computes the Euclidean distance from each interior mask pixel to the nearest boundary. The maximum distance corresponds to the radius of the largest inscribed circle, giving a boundary-noise-resistant measure of maximum internal thickness:

$$\text{Diameter}_{px} = 2 \times \max(\text{Distance Transform})$$

$$\text{Diameter}_{mm} = \text{Diameter}_{px} \times \text{Scale}_{mm/px}$$

4. **Length Estimation (Second-Order Image Moments & Principal Axis Projection):** Computes the pod's orientation angle $\theta$ from central moments ($\mu_{11}, \mu_{20}, \mu_{02}$), projects all contour points onto the principal axis, and measures the span:

$$\theta = \frac{1}{2} \tan^{-1}\left(\frac{2\mu_{11}}{\mu_{20} - \mu_{02}}\right)$$

$$\text{Length}_{px} = \max(\text{Projection}) - \min(\text{Projection})$$

$$\text{Length}_{mm} = \text{Length}_{px} \times \text{Scale}_{mm/px}$$

5. **Grading & Statistical Output:** Maps computed diameters to threshold-based quality grades (**A, B, C, D**), reports batch summary metrics (pod count, median diameter, average length), and overlays visual measurements onto the captured image.

### Comparative Evaluation (Qualitative Findings from Version 2)

| Method | Accuracy | Stability | Sensitivity to Noise | Notes |
|---|---|---|---|---|
| **Bounding Box** | Low | Low | High | Sensitive to rotation; includes background padding |
| **Shape Approximation (e.g., Ellipse Fitting)** | Moderate | Moderate | Moderate | Assumes smooth regular geometry; unstable on curved pods |
| **Proposed Method (YOLOv8 Seg + Distance Transform + Image Moments)** | High | High | Low | Rotation-invariant; relies on internal region properties |

**Observed Strengths & Known Limitations:**
- Robust to arbitrary pod orientation, non-uniform curvature, moderate boundary noise, and real-world lighting variations.
- Known limitation: severe pod overlap where individual instances cannot be cleanly separated can still degrade segmentation and downstream measurement quality.

---

## 3. Research Reference
- Distance Transform background cited in Version 2 research notes: [The Distance Transform and its Computation - An Introduction (ResearchGate)](https://www.researchgate.net/publication/353143155_The_Distance_Transform_and_its_Computation_-_An_Introduction_-)
