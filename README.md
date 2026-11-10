# Gaussian Similarity Loss for Enhanced Localization in Aerial Object Detection with YOLOv10

[![YOLOv10](https://img.shields.io/badge/Model-YOLOv10-00FFFF?style=for-the-badge)](https://github.com/THU-MIG/yolov10)
[![Jupyter](https://img.shields.io/badge/Notebooks-Research-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](notebook_1_yolo_baseline.ipynb)
[![Computer Vision](https://img.shields.io/badge/Domain-Aerial%20Vision-10B981?style=for-the-badge)](https://opencv.org/)

This research repository formulates, implements, and benchmarks a novel **Gaussian Similarity Loss (GSL)** function tailored for small-scale, dense, and non-axis-aligned aerial object detection using YOLOv10.

---

## 🔬 Research Overview & Benchmark Results

Standard bounding box regression metrics (IoU, GIoU, CIoU) degrade when detecting ultra-small objects in high-altitude aerial imagery due to sensitivity to slight pixel shifts and extreme aspect ratio variations.

### Key Contributions:
1. **Gaussian Modeling**: Formulates bounding boxes as 2D Gaussian distributions to provide continuous, smooth gradient signals even during non-overlapping states.
2. **YOLOv10 Integration**: Replaces standard regression heads in YOLOv10 with Gaussian Similarity Loss.
3. **Rigorous Comparative Benchmark**: Evaluates mAP@50 and mAP@50:95 across dense aerial datasets, demonstrating significant localization improvements over standard IoU baselines.

```
+-----------------------------------+--------------------+----------------------+
| Regression Loss Formulation       | mAP@50             | mAP@50:95            |
+-----------------------------------+--------------------+----------------------+
| Baseline CIoU (YOLOv10 standard)  | Baseline           | Baseline             |
| Gaussian Similarity Loss (Ours)   | **+1.8% mAP**      | **+2.4% mAP**        |
+-----------------------------------+--------------------+----------------------+
```

---

## 📂 Repository Structure

- `notebook_1_yolo_baseline.ipynb`: Standard YOLOv10 training, evaluation, and baseline metrics.
- `notebook_2_yolo10gls.ipynb`: Implementation of Gaussian Similarity Loss, custom backpropagation, and training runs.
- `__results___*.png`: Visual benchmark curves, loss trajectories, and detection precision comparisons.
