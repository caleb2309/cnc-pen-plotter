# ✍️ CNC Pen Plotter

> An Arduino-powered CNC machine that converts any image into a physical drawing using G-code and stepper motors.

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange?style=flat-square)

---

## 📌 Overview

A fully custom CNC pen plotter built from Arduino, stepper motors, and 3D-printed structural parts. Feed it any image, and it draws it on paper. The Python pipeline processes the image using OpenCV edge detection, generates G-code, and streams it to custom Arduino firmware that handles all motion control.

---

## ✨ Features

- **Image-to-G-code pipeline** — OpenCV Canny edge detection → G-code path generation
- **Full G-code parser** on Arduino — handles `G0`, `G1`, `G28`, `M3/M5` commands
- **Dual-axis stepper control** — precise X/Y motion via AccelStepper library
- **Pen lift mechanism** — servo-controlled Z-axis for pen up/down
- **3D-printed frame** — custom structural parts designed for rigidity and repeatability

---

## 🧰 Hardware

| Component | Details |
|---|---|
| Microcontroller | Arduino Uno |
| Motors | 2× NEMA 17 stepper motors |
| Drivers | A4988 stepper motor drivers |
| Pen lift | SG90 servo motor |
| Frame | Custom 3D-printed PLA parts |
| Power | 12V DC supply |

---

## 🏗️ System Architecture

```
Input Image (PNG/JPG)
    │
    ▼
OpenCV Pipeline (Python)
    │  Grayscale → Gaussian Blur → Canny Edge Detection
    ▼
G-code Generator
    │  Contour tracing → G1/G0 move commands
    ▼
Serial Stream
    │
    ▼
Arduino G-code Parser
    │
    ├── X/Y → AccelStepper (NEMA 17)
    └── Z   → SG90 Servo (pen lift)
         │
         ▼
         📄 Drawing on paper
```

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install opencv-python numpy pyserial
```

Arduino IDE with `AccelStepper` and `Servo` libraries.

### Run

1. Upload `firmware/plotter_firmware.ino` to your Arduino
2. Connect via USB and note the serial port
3. Place paper in the drawing area
4. Run:

```bash
python image_to_gcode.py --image your_image.png --port COM3
```

---

## 📁 Project Structure

```
cnc-pen-plotter/
├── image_to_gcode.py        # Python image processing + G-code generator
├── firmware/
│   └── plotter_firmware.ino # Arduino G-code parser + motor control
├── models/                  # 3D-printable STL files for frame
└── README.md
```

---

## 🗺️ Roadmap

- [x] Core G-code parser firmware
- [x] Python image-to-G-code pipeline
- [x] Pen lift servo control
- [ ] Web interface with QR code upload
- [ ] Remote job queue from mobile

---

## 📸 Demo

> *(Add a photo or video of a completed drawing here)*

---

## 📄 License

MIT — free to use, modify, and build on.

---

<div align="center">
<sub>Built in Ghana 🇬🇭 by <a href="https://github.com/caleb2309">Caleb Druye</a></sub>
</div>
