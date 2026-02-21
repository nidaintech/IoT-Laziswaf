# IoT Donation Box – Laziswaf

An ESP32-based IoT donation box system designed to automatically detect banknotes using a color sensor and send real-time donation updates via Telegram and Firebase Realtime Database.

This project implements a three-layer IoT architecture: Perception Layer, Network Layer, and Application Layer.

---

## 📌 Project Overview

This smart donation box system detects inserted banknotes using a TCS3200 color sensor.  
The ESP32 processes RGB frequency data to determine the nominal value of the banknote.

Once detected, the system:

- Displays a thank-you message on an OLED screen
- Updates the total donation balance
- Sends a real-time notification to Telegram
- Logs the transaction to Firebase

---

## 🏗 IoT Architecture

### 1️⃣ Perception Layer
Responsible for sensing and collecting physical data.

- TCS3200 Color Sensor (detects RGB frequency)
- ESP32 Microcontroller
- OLED Display (SSD1306)

### 2️⃣ Network Layer
Responsible for transmitting data to external services.

- WiFi connectivity (ESP32 → Internet)
- NTP time synchronization
- HTTPS communication
- Telegram Bot API
- Firebase Realtime Database

### 3️⃣ Application Layer
Responsible for data monitoring and visualization.

- Telegram Chat (real-time notifications)
- Firebase Realtime Database (cloud logging)

---

## 🔄 System Workflow

1. A banknote is inserted into the donation box.
2. The TCS3200 sensor reads RGB frequency values.
3. ESP32 processes the color data and determines the nominal value.
4. The total balance is updated.
5. A thank-you message is displayed on the OLED screen.
6. A Telegram notification is sent.
7. Transaction data is stored in Firebase with a timestamp.

---

## ⚙️ Hardware Components

- ESP32 Development Board
- TCS3200 Color Sensor
- 0.96” OLED Display (SSD1306)
- Internet connection (WiFi)

---

## 🛠 Software & Libraries

- Arduino Framework
- WiFi.h
- WiFiClientSecure.h
- UniversalTelegramBot.h
- FirebaseESP32.h
- Adafruit_SSD1306
- ArduinoJson

---

## 🔐 Security Notice

For security reasons, WiFi credentials, Telegram bot tokens, and Firebase authentication tokens are not included in this repository.

Please configure your own credentials before running the project.

---

## 🚀 Installation & Setup

1. Install Arduino IDE or PlatformIO.
2. Install ESP32 board support.
3. Install required libraries:
   - UniversalTelegramBot
   - FirebaseESP32
   - Adafruit SSD1306
   - ArduinoJson
4. Configure your WiFi and API credentials in the code.
5. Upload the program to ESP32.
6. Connect hardware components properly.
7. Monitor Serial Output for debugging.

---

## 📊 Features

- Automatic banknote detection
- Real-time Telegram notification
- Cloud-based donation logging
- Timestamped transaction record
- OLED thank-you display
- Continuous balance tracking

---

## 🎯 Purpose

This project aims to modernize traditional donation boxes by integrating IoT technology, enabling transparent, real-time, and remotely monitored donation management.

---

## 👨‍💻 Author

Developed as part of an IoT system project for Laziswaf smart donation implementation.

---

## 📄 License

This project is developed for academic and research purposes.
