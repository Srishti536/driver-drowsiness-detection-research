# Real-Time Driver Drowsiness and Fatigue Detection: A Comparative Analysis

A research paper comparing vision-based techniques for non-intrusive driver drowsiness detection, written for the **Real-Time Systems** course at Banasthali Vidyapith.

**Author:** Srishti Dixit, Department of Computer Science, Banasthali Vidyapith, Rajasthan, India
**Paper:** [Driver_Drowsiness_and_Fatigue_Detection.pdf](Driver_Drowsiness_and_Fatigue_Detection.pdf)

## Abstract

Driver fatigue and micro-sleep episodes are a leading cause of road accidents. This paper compares geometric facial-landmark methods (Eye Aspect Ratio and Mouth Aspect Ratio) with lightweight deep learning models (CNN and MobileNet variants), using published results on the NTHU-DDD and DROZY benchmark datasets. It evaluates the trade-off between frame rate, accuracy and hardware cost, and outlines a hybrid pipeline that uses fast geometric screening first and calls a deep network only when the cues are ambiguous.

## Key Points

- Compares four approach categories: geometric landmarks, lightweight deep learning, deep spatial-temporal models (CNN + LSTM/GRU) and a proposed hybrid design.
- Covers EAR, MAR, PERCLOS and head-pose cues, with a temporal decision rule and staged decision fusion.
- Discusses threats to validity: dataset bias, individual facial differences, night conditions, single-camera viewpoint and lack of real-world benchmarks.

## Comparative Summary (from the paper)

| Approach | Model | Dataset | Accuracy | Speed |
|---|---|---|---|---|
| Geometric landmark | Dlib (68 points) + EAR/MAR | NTHU-DDD | 86.5% - 89.2% | 35 - 50 FPS |
| Lightweight deep learning | MobileNetV2 / ResNet18 | NTHU-DDD | 91.4% - 93.8% | 22 - 30 FPS |
| Deep spatial-temporal | CNN + LSTM/GRU | DROZY | 94.8% - 96.2% | 12 - 18 FPS |
| Hybrid (proposed) | EAR/MAR + lightweight CNN | NTHU-DDD / DROZY | 92.5% - 94.1% | 28 - 34 FPS |

> **Note:** This is a comparative analysis based on published studies. It is a conceptual design and was not run as a live implementation.

## Topics Covered

Computer vision, facial landmarks, Eye Aspect Ratio (EAR), Mouth Aspect Ratio (MAR), PERCLOS, head pose estimation, MobileNet, CNN, real-time systems, edge computing.

## Repository Structure

```
.
├── README.md
├── CITATION.cff
├── Driver_Drowsiness_and_Fatigue_Detection.pdf
└── LICENSE
```

## How to Cite

```
S. Dixit, "Real Time Driver Drowsiness and Fatigue Detection: A Comparative
Analysis of Vision-Based Landmark Deep Learning Analysis," Banasthali Vidyapith, 2026.
```

GitHub's "Cite this repository" button also uses `CITATION.cff`.

## Contact

- GitHub: [Srishti536](https://github.com/Srishti536)
- LinkedIn: [srishti-dixit-6050022a0](https://www.linkedin.com/in/srishti-dixit-6050022a0)
