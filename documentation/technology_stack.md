# Technology Stack

The project documentation covers technologies used across the current on-device mobile pipeline as well as the earlier exploratory research phase (see [Research & Evolution](research_and_evolution.md)).

## Documented Mobile & On-Device Pipeline (Version 2 & Native Android)

| Technology | High-level role |
|---|---|
| Flutter (Dart / Isolates / FFI) | Initial cross-platform mobile UI, background isolates, and Dart FFI bridge to C++ (Version 2) |
| Kotlin / Jetpack Compose | Native Android application layer and UI (subsequent mobile migration) |
| CameraX | Native Android camera preview and image capture |
| JNI / Android NDK | Native Android bridge between Kotlin and C++ processing core |
| C++17 / OpenCV | Mask refinement, coin scale calibration, distance transform diameter estimation, and second-order image moments for length projection |
| YOLOv8 (Instance Segmentation) | Custom-trained model generating bounding boxes, class probabilities, mask coefficients, and prototype feature maps for pods and reference coin |
| TensorFlow Lite (`.tflite`, float16) | On-device deep learning inference engine with letterboxed $640 \times 640$ input and NMS post-processing |
| SQLite | Local persistence of measurement records, grades, and image references |

## Initial Research & Exploratory Phase (Week-1 Planning)

| Technology | High-level role in starting-point phase |
|---|---|
| Python / `scikit-image` / OpenCV | Exploratory manual pipeline (thresholding, ellipse fitting, LAB/HSV color, aspect ratio/roundness) |
| PyTorch / TensorFlow | Model experimentation frameworks |
| SAM / DINOv2 / EfficientNet | Evaluated alongside YOLOv8 for multi-stage segmentation and classification prior to Version 2 consolidation |
| FastAPI / Streamlit | Initial backend API (`/collect-data`, `/classify-image`) and prototype visualization dashboard |
| PostgreSQL / SQLite | Planned batch metadata and `labels.csv` dataset experimentation |

Do not publish private source code, implementation details, internal endpoints, model weights or datasets.
