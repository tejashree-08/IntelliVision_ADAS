# IntelliVision ADAS 

### A Vision-Based Deep Learning Framework for Real-Time Driving Assistance

**Domain:** Artificial Intelligence / Advanced Driver Assistance Systems (ADAS)

**Institution:** KL University Hyderabad

**Team Members**

* 2420030430 – G. Tejashree
* 2420030423 – J. Keerthana
* 2420090145 – N. Pardheev

---

## 📌 Abstract

IntelliVision ADAS is a vision-based Advanced Driver Assistance System that uses computer vision and deep learning to analyze road scenes and provide driving assistance. The system processes road images or video and identifies important elements such as vehicles, pedestrians, traffic signs, and lane markings.

The proposed framework integrates road-scene perception, lane analysis, risk assessment, and driver alert generation into a unified software pipeline. Based on the detected road information, the system aims to identify potential safety situations such as unsafe vehicle proximity and lane departure and provide understandable warnings to the driver.

The project is designed as a software-based prototype without requiring physical vehicle hardware. Publicly available driving datasets are used to develop and evaluate the different vision-based components.

---

## 🎯 Objectives

* Develop a vision-based road-scene understanding system using deep learning.
* Detect important road objects such as vehicles, pedestrians, and traffic signs.
* Detect and analyze lane markings.
* Identify potential risks such as lane departure and unsafe proximity.
* Generate appropriate driver warnings.
* Evaluate the system using detection and real-time performance metrics.

---

## 🔄 Proposed System

```text
Road Image / Video
        ↓
Data Preprocessing
        ↓
Object & Lane Detection
        ↓
Scene Information Extraction
        ↓
Risk Analysis
        ↓
Decision Making
        ↓
Alert Generation
        ↓
Driver Assistance Dashboard
```

---

## 🧩 Project Modules

### Module 1 — Data Preparation & Vision Processing

* Dataset collection and preparation
* Image preprocessing
* Road-object processing
* Lane-related image processing

### Module 2 — Model Development & Risk Analysis

* Deep-learning model development
* Object and lane detection
* Detection-result analysis
* Lane-departure analysis
* Vehicle proximity/risk analysis

### Module 3 — Integration & Driver Assistance

* Integration of trained models
* Combined scene analysis
* Risk-based warning generation
* Driver assistance dashboard

---

## 📊 Datasets

Different datasets are considered because individual ADAS tasks require different types of annotations.

| Dataset     | Purpose                                             | Download                                                                         |
| ----------- | --------------------------------------------------- | -------------------------------------------------------------------------------- |
| **BDD100K** | Real-world driving scenes and road-object detection | [Download / Official Website](https://www.vis.xyz/bdd100k/)                      |
| **CULane**  | Lane detection and lane-marking analysis            | [Download / Official Website](https://xingangpan.github.io/projects/CULane.html) |
| **TT100K**  | Traffic-sign detection and recognition              | [Download / Official Website](https://cg.cs.tsinghua.edu.cn/traffic-sign/)       |

> **Note:** The final dataset combination will be selected based on annotation compatibility, dataset size, computational requirements, and the features implemented in the final prototype.

---

## 📚 Research Papers & References

### BDD100K

**BDD100K: A Diverse Driving Dataset for Heterogeneous Multitask Learning**

* Paper: https://arxiv.org/abs/1805.04687
* Dataset: [BDD100K](https://www.vis.xyz/bdd100k/)

### CULane

**Spatial As Deep: Spatial CNN for Traffic Scene Understanding**

* Paper: https://arxiv.org/abs/1712.06080
* Dataset: [CULane](https://xingangpan.github.io/projects/CULane.html)

### TT100K

**A Large-scale Diverse-Domain Dataset for Traffic Sign Detection and Recognition**

* Dataset / Research Reference: [TT100K](https://cg.cs.tsinghua.edu.cn/traffic-sign/)

---

## 🛠️ Technology Stack

* **Python**
* **OpenCV**
* **TensorFlow / Keras or PyTorch**
* **NumPy**
* **Pandas**
* **Jupyter Notebook / VS Code**
* **Git & GitHub**

---

## 📈 Evaluation

The system will be evaluated using metrics appropriate to the implemented components:

* Precision
* Recall
* mAP
* Lane-detection performance
* Inference time / FPS
* Correct-warning rate
* False-warning rate

---

## 🚀 Expected Outcome

The project aims to develop a software-based ADAS prototype capable of:

* Processing road images/video
* Detecting relevant road objects
* Identifying lane information
* Analyzing selected driving-risk conditions
* Generating driver safety alerts
* Demonstrating an integrated vision-based driving-assistance pipeline

---

## 🔮 Future Scope

* Traffic-light detection and understanding
* Multi-object tracking
* Night-time and adverse-weather robustness
* Temporal risk analysis
* Explainable AI for safety decisions
* Edge-device deployment
* Integration with radar/LiDAR-based sensor information

---

## 👥 Team

**G. Tejashree** · **J. Keerthana** · **N. Pardheev**

**KL University Hyderabad**

---

> **IntelliVision ADAS — Perceive. Analyze. Assist.**
