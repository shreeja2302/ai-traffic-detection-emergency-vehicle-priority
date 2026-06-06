# AI Traffic Detection & Emergency Vehicle Priority System

A dual-model YOLOv8-based computer vision system for real-time urban traffic analysis and emergency vehicle prioritization, with dynamic hospital routing and a live web deployment.

---

## Overview

Single-model approaches for traffic detection frequently fail across varied CCTV camera angles and lighting conditions due to domain-gap limitations. This project addresses that by employing a **dual-model YOLOv8 architecture** — one model for general traffic participant detection and a second dedicated to emergency vehicle identification — integrated with congestion scoring, dynamic routing, and a live interactive dashboard.

Developed as part of the Machine Learning Internship at **CDAC, Patna (May 2026 – Present)**.

---

## Key Features

- Dual-model YOLOv8 architecture resolving domain-gap failures of single-model approaches
- Weighted congestion scoring with 4-level traffic classification (Low / Moderate / High / Critical)
- OSRM-based dynamic hospital routing across 6 Patna intersections
- End-to-end pipeline deployed as a live Gradio dashboard on Hugging Face Spaces
- Folium map visualization for real-time routing output
- Trained on 2,904 annotated images

---

## Tech Stack

| Category | Tools |
|---|---|
| Object Detection | YOLOv8, PyTorch |
| Image Processing | OpenCV |
| Routing Engine | OSRM |
| Dashboard | Gradio |
| Map Visualization | Folium |
| Language | Python |

---

## Project Structure

```
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_traffic_detection_model.ipynb
│   ├── 03_emergency_vehicle_model.ipynb
│   └── 04_deployment_pipeline.ipynb
├── report/
│   └── traffic_detection_report.pdf
├── presentation/
│   └── traffic_detection_ppt.pptx
├── README.md
└── requirements.txt
```

---

## Getting Started

**1. Clone the repository**
```bash
git clone https://github.com/your-username/ai-traffic-detection-emergency-vehicle-priority.git
cd ai-traffic-detection-emergency-vehicle-priority
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Run notebooks sequentially**

Execute notebooks 01 through 04 in order from the `/notebooks` directory.

**4. Launch the dashboard**
```bash
python app.py
```

---

## Results

| Metric | Detail |
|---|---|
| Traffic Classification Levels | 4 (Low / Moderate / High / Critical) |
| Intersections Covered | 6 (Patna, India) |
| Training Dataset | 2,904 annotated images |
| Deployment | Hugging Face Spaces (Gradio) |

---

## Links

- Live Demo: [Hugging Face Spaces](#) *(add your link)*
- Report: `/report/traffic_detection_report.pdf`
- Notebooks: `/notebooks/`

---

## Author

**Shreeja Saha Roy**  
B.Tech Computer Science & Engineering, KIIT Bhubaneswar  
[LinkedIn](https://www.linkedin.com/in/shreeja-saha-roy/) · [GitHub](https://github.com/your-username)
