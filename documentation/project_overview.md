# Project Overview

## RallyCar / Spicelook

**Domain:** Edge Computer Vision / AgriTech  
**Initial timeline:** January 2024 – June 2024

RallyCar is an Android-based cardamom grading application that uses smartphone imagery to support analysis of cardamom lots.

### Problem addressed
Traditional visual assessment can be subjective and physical grading tools may not always be available at the point of assessment. A mobile, offline workflow can make the process more accessible.

### High-level workflow
1. Capture a top-down cardamom lot image alongside a reference coin.
2. Preprocess (letterboxing and normalization) and run on-device YOLOv8 instance segmentation (TFLite) to generate binary masks for each pod and the coin.
3. Refine masks in native C++/OpenCV (morphological filtering and contour filling) and calibrate pixel-to-millimeter scale using the reference coin.
4. Compute internal pod diameter via Distance Transform (maximum inscribed circle) and pod length via second-order image moments and principal-axis contour projection.
5. Classify pods into quality grades (e.g., A, B, C, D) and display batch summary statistics (pod count, median diameter, average length).
6. Store local history in SQLite for later review.

### Research progression
Early exploratory work compared a manual OpenCV rule-based pipeline (thresholding, ellipse fitting, LAB/HSV color) with a multi-model server prototype (SAM, YOLOv8, DINOv2/EfficientNet, FastAPI, Streamlit) before consolidating into the on-device geometry-driven Version 2 pipeline. See [Research & Evolution](research_and_evolution.md) for details.

### Important accuracy note
Only publish measured performance figures, model metrics, grade thresholds or test counts if you have permission and can substantiate them. Do not treat illustrative figures in working documentation (such as initial $\pm 0.5\text{ mm}$ or $< 5\text{ s}$ planning targets) as verified benchmark results.
