# AI Workplace Safety Monitoring System

This project implements an AI-powered workplace safety monitoring system that detects personal protective equipment (PPE) such as helmets and safety vests using computer vision. The system combines object detection with machine learning-based risk scoring to analyze workplace safety conditions and identify potential compliance violations.

The goal is to demonstrate how AI can be applied to improve industrial safety monitoring and automate risk assessment in construction sites and industrial environments.

---

## Features

- PPE detection using YOLOv8
- Person, helmet, and safety vest detection
- Workplace safety compliance monitoring
- Risk score generation based on detected violations
- Machine learning-based safety risk analysis
- Feature importance and safety analytics
- Visual detection outputs for monitoring scenarios

---

## Technologies Used

- Python
- YOLOv8 (Ultralytics)
- OpenCV
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Structure
ai-workplace-safety-monitoring-system/
│
├── ai_workplace_safety_monitoring_system.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
├── assets/
│ └── images and visualization outputs
│
├── data/
│ └── sample datasets or input images
│
└── models/
└── trained model files


---

## How It Works

1. Input workplace images are processed using a YOLOv8 object detection model.

2. The system detects persons and PPE items such as helmets and safety vests.

3. Detection results are analyzed to identify PPE compliance or safety violations.

4. Scene-level features are extracted from the detection results.

5. These features are passed to a machine learning model to calculate workplace safety risk scores.

6. The system outputs safety insights and risk categories.

---

## Example Use Cases

- Construction site safety monitoring
- PPE compliance detection
- Industrial workplace safety inspection
- Automated safety risk assessment

---

## Future Improvements

- Real-time video monitoring
- Automated alert system for safety violations
- Web dashboard for safety analytics
- Integration with IoT safety cameras
- Deployment as a cloud-based monitoring service


