# Face Detection using YOLOv8 (Streamlit App)

Real-time Face Detection application built with YOLOv8, OpenCV and Streamlit.

This project allows detecting faces from both uploaded images and live webcam feed with an easy-to-use web interface.

------

## 📝 Description

This project leverages the power of YOLOv8 (Ultralytics) for robust face detection.
It is designed to be lightweight, efficient, and user-friendly with a modern Streamlit dashboard.
This project demonstrates real-time face detection using a deep learning model (YOLOv8) integrated into an interactive web application.

### 🔍 Key Features

1.**Image Upload Detection**: Upload any image, and the app detects faces with bounding boxes.

2.**Webcam Detection**: Detect faces in real-time from your webcam.

3.**Face Count**: Shows the number of detected faces.

4.**Download Results**: Option to download annotated images with detected faces.

5.**Simple UI**: Powered by Streamlit for interactive use.


------

## 🚀 Built With

### 📌 Languages

* ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)


### 🧰 Libraries & Frameworks

* YOLOv8 (Ultralytics)
* OpenCV
* Streamlit
* NumPy
* Pillow (PIL)

-----

## 🛠️ Getting Started

### ✅ Prerequisites

- Python 3.8+
- pip for installing packages
- Git (for cloning the repo)

## 🔧 Installation

```bash
git clone https://github.com/JeevanGowdaGR/face-detection-yolov8-streamlit.git
cd face-detection-yolov8-streamlit
pip install -r requirements.txt
```

## 📊 Running the Project
1. Launch the Web App
```bash
streamlit run app.py
```

Then open http://localhost:8501
 in your browser.


 ----


 ### 🖼️ Dashboard Screenshot

![Dashboard UI](images/dashboard.jpg)


### 📁 Project Structure

```bash
face-detection-yolov8-streamlit/
│
├── app.py                           # Streamlit app
├── main.py                          # CLI interface (optional)
├── models/
│   └── yolov8n-face.pt              # YOLOv8 pre-trained face model
├── outputs/                         # Annotated images & cropped faces
├── utils/
│   ├── detect_faces_from_image.py   # Image detection
│   ├── detect_face_from_webcam.py   # Webcam detection
│   └── save_faces.py                # Save cropped faces
├── requirements.txt
└── README.md
```

### Output Images:


![Output_1](images/output_1.jpg)

![Output_2](images/output_2.jpg)
-----
![Output_3](images/output_3.jpg)


## Authors

Jeevan GR



## Acknowledgments

Special thanks to:

- Ultralytics YOLOv8 for the pre-trained model.
- Streamlit for the interactive UI framework.
- OpenCV & PIL developers for computer vision utilities. 
- The open-source community for making tools accessible.
