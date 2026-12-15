# High-Level Architecture Overview

This is a conceptual portfolio-level summary, not an internal implementation diagram. For the full research progression from initial server/rule-based planning to the Version 2 mobile pipeline, see [Research & Evolution](research_and_evolution.md).

## Current Native Android Architecture

```mermaid
flowchart TD
    A[Android App - Kotlin / Jetpack Compose] --> B[CameraX Capture]
    B --> C[On-device Instance Segmentation - YOLOv8 / TFLite float16]
    B --> D[JNI / Android NDK Bridge]
    C --> D
    D --> E[C++17 / OpenCV Geometry - Mask Refinement, Distance Transform, Image Moments]
    E --> F[Scale Calibration & Grading Summary]
    F --> G[Local History - SQLite]
```

## Version 2 Hybrid Mobile Architecture (Flutter + FFI Baseline)

In the documented Version 2 research paper, the pipeline was organized into three core computational layers plus local persistence:
- **Presentation Layer (Flutter / Dart):** Camera lifecycle management, UI overlays, and background execution via Dart isolates.
- **AI Inference Layer (YOLOv8 + TensorFlow Lite):** Letterboxed $640 \times 640$ preprocessing, float16 inference producing detection and prototype tensors, NMS, and sigmoid mask reconstruction for individual cardamom pods and the reference coin.
- **Native Computer Vision Layer (C++ / OpenCV via Dart FFI):** Zero-copy pointer transfer of binary masks for morphological filtering, contour filling, coin-based mm/px calibration, distance-transform diameter estimation, and second-order image-moment length projection.
- **Data Management Layer (SQLite):** Local storage of timestamps, pod counts, dimensions, grades, and processed image references.

The subsequent native Android evolution retained the on-device YOLOv8/TFLite + C++/OpenCV + SQLite processing core while migrating the mobile application layer to Kotlin, Jetpack Compose, CameraX, and JNI/Android NDK.

Do not add internal class names, private APIs, credentials, proprietary algorithms or detailed company architecture without explicit approval.
