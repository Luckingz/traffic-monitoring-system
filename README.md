# Intelligent Traffic Monitoring and Analysis System

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Tools-Jupyter%20Notebook-orange.svg)](https://jupyter.org/)
[![Framework](https://img.shields.io/badge/Framework-Ultralytics%20YOLO-green.svg)](https://docs.ultralytics.com/)
[![Database](https://img.shields.io/badge/Database-MySQL-blue.svg)](https://www.mysql.com/)

An end-to-end Computer Vision and Machine Learning framework designed for real-time traffic detection, vehicle tracking, analytics, and data-driven infrastructure reporting. This system leverages advanced object detection models to extract traffic metrics from video feeds and stores structured analytical data into a database for pattern discovery.

---

## 🚀 Features

* **Real-Time Vehicle Detection & Classification:** Accurately identifies and categorizes multiple road entities including cars, trucks, buses, motorcycles, and traffic infrastructure elements.
* **Traffic Density Analysis:** Measures and graphs localized traffic concentration to distinguish between fluid traffic flow and heavy congestion.
* **Persistent Analytics Database:** Integrates structured SQL pipelines to capture traffic counts, peak periods, and metrics for historical pattern analysis.
* **Optimized Pipeline:** Structured to minimize frame overhead, allowing clean processing of high-definition closed-circuit television (CCTV) or simulated transportation feeds.

---

## 🛠️ Tech Stack & Architecture

* **Core Language:** Python 3.8+
* **Environment:** Google Colab / Jupyter Notebook
* **Computer Vision & Deep Learning:** `Ultralytics YOLO` (You Only Look Once), `OpenCV` (Image & Video stream parsing)
* **Data Processing & Visualization:** `Pandas`, `NumPy`, `Matplotlib`, `Seaborn`
* **Database Management:** `MySQL` (Structured storage for historical traffic insights)

---

📂 Project Structure

```text
├── Intelligent_Traffic_Monitoring_and_Analysis_System.ipynb  # Core implementation notebook
├── datasets/                                                # Training/validation data splits
├── scripts/                                                 # Auxiliary utility scripts
├── database/                                                # SQL schemas and initialization tables
└── README.md                                                # Documentation
```
##⚙️ Prerequisites & Setup
1. Environment Setup
Clone this repository to your local machine or mount your working workspace in Google Colab:

Bash
git clone [https://github.com/Luckingz/traffic-monitoring-system.git](https://github.com/Luckingz/traffic-monitoring-system.git)
cd traffic-monitoring-system
2. Dependencies
Install the required packages. If running locally, it is recommended to use a virtual environment:

Bash
pip install ultralytics opencv-python pandas numpy matplotlib seaborn mysql-connector-python
3. Database Configuration
The system pushes analytical summaries into a relational schema. Prior to execution, initialize your database engine and establish your target tables:

Ensure your my.ini configurations point to your designated basedir and datadir.

Execute the setup scripts to initialize the database schema.

Update the connection block inside the notebook with your system credentials:

Python
db_config = {
    "host": "localhost",
    "user": "your_username",
    "password": "your_password",
    "database": "traffic_monitoring_db"
}
## 💻 How To Run
Open Intelligent_Traffic_Monitoring_and_Analysis_System.ipynb in Google Colab or a local Jupyter Notebook instance.

If using Colab, click Edit > Clear all outputs before initiating execution to maintain low overhead.

Configure your input video source path (supports .mp4, .avi, or live RTSP streaming configurations).

Run all cells sequentially. The engine will read the video stream, draw predicted bounding boxes, compile counts, and store analytical aggregations directly to your database.

## 📊 Analytics & Reporting
The system tracks and logs key metrics over custom time intervals, generating insights such as:

Hourly/Daily Vehicle Volume Counts

Peak Congestion Window Identification

Vehicle Class Distributions (e.g., Ratio of private commuter cars vs. commercial logistics vehicles)

These metrics can be visualised through the integrated visualization cells to help municipal urban developers optimize traffic lights and road capacity planning.

## 🤝 Contributing
Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are greatly appreciated.

Fork the Project

Create your Feature Branch (git checkout -b feature/AmazingFeature)

Commit your Changes (git commit -m 'Add some AmazingFeature')

Push to the Branch (git push origin feature/AmazingFeature)

Open a Pull Request

##📄 License
Distributed under the MIT License. See LICENSE for more information.
