# RallyCar / Spicelook
## AI-assisted Cardamom Grading Application

> **Portfolio showcase only.** This repository contains project-level descriptions and approved visual evidence. It does not contain company source code, private datasets, credentials, customer information, or proprietary implementation details.

RallyCar / Spicelook is an Android application concept for analysing cardamom lots from smartphone images and presenting grading information to support faster, more consistent assessment.

### Project at a glance

- **Domain:** Edge Computer Vision / AgriTech
- **Initial project timeline:** January 2024 – June 2024
- **Current status:** Ongoing maintenance and improvements, as part of a three-member team
- **Application direction:** Initial Flutter development; subsequently transitioned to native Android development using Kotlin
- **Technologies documented:** Kotlin, Jetpack Compose, CameraX, C++17, OpenCV, YOLOv8, TensorFlow Lite, SQLite

### The problem

Cardamom grading can be time-consuming and subjective. A mobile workflow can help users capture a lot, analyse visible pods, and review a structured grading result. Offline processing is especially useful where connectivity is unreliable.

### High-level solution

The documented architecture separates the Android application layer from the image-processing and measurement components:

- **Kotlin / Jetpack Compose:** Android application interface and app logic
- **CameraX:** camera preview and image capture
- **JNI / Android NDK:** bridge between Kotlin and native code
- **C++17 / OpenCV:** mask refinement, coin-based scale calibration, distance transform diameter estimation, and image-moment length measurement
- **YOLOv8 / TensorFlow Lite:** on-device instance segmentation generating masks for cardamom pods and the reference coin
- **SQLite:** local history

### Technology evolution

The project progressed through three documented stages (detailed in [Research & Evolution](documentation/research_and_evolution.md)):

1. **Initial Research & Planning (Week 1):** Evaluated a manual rule-based OpenCV pipeline (thresholding, ellipse fitting, LAB/HSV color) alongside a multi-model AI concept (SAM, YOLOv8, DINOv2/EfficientNet) backed by a FastAPI + Streamlit architecture.
2. **Version 2 Mobile Hybrid Implementation:** Consolidated detection and segmentation into a custom YOLOv8 instance segmentation model deployed via TensorFlow Lite (float16) inside a Flutter app (Dart isolates + FFI), paired with native C++/OpenCV geometric measurement (distance transform + second-order image moments) and SQLite persistence.
3. **Native Android Transition:** Migrated the mobile application layer from Flutter to native Android using Kotlin, Jetpack Compose, CameraX, and JNI/Android NDK. Explain the actual decision and migration scope in interviews; do not imply that the migration was solely your individual work unless that is accurate.

### My involvement

I began contributing to the project during its 2024 development period. I currently work with a three-member team on coordination, maintenance and improvements to later versions. My specific responsibilities should be described using concrete examples in [My Contributions](documentation/my_contributions.md).

### Screenshots

Only add screenshots that your company has explicitly approved for external portfolio use. Remove customer data, internal identifiers, private URLs, debug overlays and any other confidential information.

| Screen | Preview |
|---|---|
| Application home | Add approved image as `screenshots/app-home.png` |
| Image capture | Add approved image as `screenshots/image-capture.png` |
| Grading result | Add approved image as `screenshots/grading-result.png` |
| Lot history | Add approved image as `screenshots/lot-history.png` |

### Architecture & research overview

See [Architecture Overview](documentation/architecture_overview.md) for a high-level system diagram and [Research & Evolution](documentation/research_and_evolution.md) for the progression from Week-1 exploratory planning to the Version 2 geometry-driven pipeline.

### Demo

Add an approved demonstration link in [Demo](demo/demo-link.md). Do not upload internal builds or recordings containing confidential information.

### Confidentiality

This is an independently maintained portfolio repository, not the company’s source-code repository. No company source code or proprietary assets are included. Project names, branding, screenshots and descriptions should be published only to the extent permitted by the company.

---
*This showcase is intended to explain the project and my experience. It is not a claim of ownership of the company’s intellectual property.*
