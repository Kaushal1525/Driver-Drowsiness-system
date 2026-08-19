# 🚗 Driver Drowsiness Detection System

A real-time **Driver Drowsiness Detection System** built using **Python** and **OpenCV**. This project detects the driver's face and eyes through a webcam and continuously monitors eye visibility to estimate whether the driver is alert or drowsy.

When the system detects that the driver's eyes remain closed or are not visible for a predefined duration, it classifies the driver as **Drowsy/Sleeping** and displays the corresponding status on the screen.

---

## 📌 Features

- 👤 Real-time face detection
- 👀 Eye detection using Haar Cascade Classifiers
- 📹 Live webcam monitoring
- ⚡ Instant driver status updates
- 🟢 Active state detection
- 🔴 Drowsy/Sleeping state detection
- 💻 Lightweight and easy to run

---

## 🛠 Technologies Used

- Python 3.x
- OpenCV
- NumPy

---

## 📂 Project Structure

```
Driver-Drowsiness-System/
│
├── driver_drowsiness.py
├── README.md
└── requirements.txt
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/Kaushal1525/Driver-Drowsiness-system.git
```

### 2. Navigate into the project

```bash
cd Driver-Drowsiness-system
```

### 3. Install dependencies

```bash
pip install opencv-python numpy
```

or

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Project

```bash
python driver_drowsiness.py
```

The webcam will open automatically and begin monitoring the driver's face and eyes.

Press **ESC** to exit.

---

## 🧠 Working Principle

1. Capture live video from the webcam.
2. Convert each frame to grayscale.
3. Detect the driver's face using Haar Cascade.
4. Detect eyes within the detected face.
5. If both eyes are detected:
   - Driver status = **Active**
6. If eyes remain undetected for a predefined number of consecutive frames:
   - Driver status = **Drowsy/Sleeping**
7. Display the status in real time.

---

## 📸 Sample Output

| Driver Alert | Driver Drowsy |
|--------------|---------------|
| Status: Active | Status: Drowsy/Sleeping |

---

## 📈 Future Improvements

- Deep Learning based eye-state detection
- Eye Aspect Ratio (EAR) implementation using MediaPipe or Dlib
- Alarm/Buzzer alert system
- Head pose estimation
- Yawning detection
- Mobile notification system
- Fatigue analytics dashboard
- Raspberry Pi deployment
- Integration with ADAS systems
- Vehicle CAN Bus integration

---

## 🎯 Applications

- Intelligent Transportation Systems
- Driver Monitoring Systems (DMS)
- Advanced Driver Assistance Systems (ADAS)
- Fleet Safety Monitoring
- Commercial Vehicle Safety
- Smart Transportation
- Automotive Research
- Autonomous Vehicle Safety

---

## 📋 Requirements

- Python 3.8+
- Webcam
- OpenCV
- NumPy

---

## 👨‍💻 Author

Kaushal Jammula

Graduate | Former Vice President @Aprameya | Entrepreneur | Focused - Automotive Systems Specialist | Space Tech Enthusiast | Researcher | Emerging Tech Innovator| Engineering Beyond Limits

GitHub: https://github.com/Kaushal1525

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

---

## 📜 License

This project is licensed under the MIT License.

Feel free to use, modify, and distribute this project for educational and research purposes.
