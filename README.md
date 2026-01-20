🛒 Smart Retail Surveillance System using YOLO
📌 Overview

The Smart Retail Surveillance System is a real-time computer vision application designed to enhance retail store security and analytics using YOLO-based object detection and deep learning techniques.
The system processes live CCTV footage to detect and track customers, estimate age groups, count store entries, identify suspicious activities such as theft, and send automated alerts to store administrators.

🎯 Aim

To develop a real-time AI-powered retail surveillance system capable of detecting, tracking, and analyzing customer behavior from CCTV feeds to improve store security, customer analytics, and loss prevention.

🚀 Features

Real-time person detection using YOLOv8

Customer counting based on entry-line crossing

Multi-object tracking using DeepSORT

Age group estimation for demographic analysis

Theft behavior detection (item concealment in pocket/bag)

Automated email alerts with visual evidence

Modular and scalable production-style architecture

🧠 System Architecture
CCTV Camera (RTSP)
        ↓
Frame Capture (OpenCV)
        ↓
YOLO Object Detection
        ↓
Person Tracking (DeepSORT)
        ↓
Age Estimation & Entry Counting
        ↓
Theft Detection Logic
        ↓
Email Alert System

🛠 Technologies Used

Programming Language: Python

Computer Vision: OpenCV

Object Detection: YOLOv8 (Ultralytics)

Object Tracking: DeepSORT

Deep Learning Framework: PyTorch

Image Processing: NumPy

Video Streaming: RTSP (CCTV/IP Camera)

Alert System: SMTP (Email Automation)

Tools: Git, VS Code

📂 Project Structure
smart-retail-surveillance/
│
├── data/
├── models/
├── src/
│   ├── cctv/
│   ├── detection/
│   ├── tracking/
│   ├── age_detection/
│   ├── counting/
│   ├── theft/
│   ├── alerts/
│   └── utils/
│
├── runs/
├── notebooks/
├── main.py
├── requirements.txt
└── README.md

▶️ How to Run the Project

Clone the repository

git clone https://github.com/your-username/smart-retail-surveillance.git


Install dependencies

pip install -r requirements.txt


Run the application

python main.py


📌 Replace the webcam input with your RTSP CCTV URL inside src/cctv/stream.py

⚠️ Theft Detection Logic (High-Level)

Detects items in hand using object detection

Tracks item movement toward pocket or bag

Flags suspicious behavior when an item disappears without shelf return

Sends real-time email alerts with captured frames

📊 Use Cases

Retail store security monitoring

Customer footfall analysis

Loss prevention systems

Smart store analytics

AI-based surveillance solutions

📈 Future Enhancements

Improve theft detection using action recognition models

Dashboard for real-time analytics

Cloud deployment

Face recognition for repeat customer insights

SMS / WhatsApp alert integration

👨‍💻 Author

Nitesh Arya
BE – Information Science & Engineering
Aspiring Data Scientist / Computer Vision Engineer

⭐ Note

This project is developed for academic, research, and learning purposes and demonstrates real-world application of AI-powered video analytics in retail environments.

If you want, I can now:

🔹 Optimize this README for GitHub stars

🔹 Add screenshots & demo GIF section

🔹 Rewrite it as final-year project documentation

🔹 Prepare interview explanation script

Just say the word 🚀
