# ESP32-CAM-Smart-Security-System
ESP32-CAM Smart Security Monitoring System for Cybersecurity and IoT Surveillance

## Project Overview
This project demonstrates how to build a low-cost smart security monitoring system using the ESP32-CAM microcontroller. The system provides live video streaming over Wi-Fi and allows remote monitoring through a web browser.

The purpose of this project is to explore IoT security, wireless networking, and embedded cybersecurity monitoring technologies.

## Cybersecurity Purpose
This project focuses on:
- Intrusion awareness through live camera monitoring
- Remote surveillance over a local Wi-Fi network
- IoT device setup, troubleshooting, and documentation
- Basic security practices such as using trusted networks and avoiding public exposure of the camera stream

## Resources / Equipment Used
- ESP32-CAM module, preferably AI Thinker ESP32-CAM
- USB-to-Serial adapter or ESP32-CAM programmer
- Arduino IDE
- ESP32 board package for Arduino IDE
- CameraWebServer example sketch
- Wi-Fi network, preferably 2.4 GHz
- Computer or phone for browser testing
- USB cable and jumper wires if needed

## Step-by-Step Installation / Configuration

### 1. Prepare the hardware
1. Connect the ESP32-CAM to the USB-to-serial adapter or ESP32-CAM programmer.
2. Make sure the board is receiving stable 5V power.
3. If using jumper wires, connect the needed power, ground, TX/RX, and IO0-to-GND for upload mode.

### 2. Set up Arduino IDE
1. Open Arduino IDE.
2. Install the ESP32 board package through the Boards Manager.
3. Select **AI Thinker ESP32-CAM** as the board.
4. Select the correct COM port.

### 3. Open and configure CameraWebServer
1. Go to **File > Examples > ESP32 > Camera > CameraWebServer**.
2. Select the AI Thinker camera model in the code.
3. Enter your Wi-Fi SSID and password.
4. Save the sketch.

### 4. Upload the code
1. Put the ESP32-CAM into upload mode.
2. Click **Upload** in Arduino IDE.
3. After upload completes, disconnect IO0 from GND if needed.
4. Press the reset button on the ESP32-CAM.

### 5. Test the live stream
1. Open Serial Monitor.
2. Set the baud rate to **115200**.
3. Press reset on the ESP32-CAM.
4. Wait for the message showing **Camera Ready** and the IP address.
5. Open a browser on a device connected to the same Wi-Fi network.
6. Enter the ESP32-CAM IP address.
7. Click **Start Stream** to view the live camera feed.


## Final Report
The ESP32-CAM Smart Security Monitoring System successfully demonstrates a low-cost IoT camera that streams live video through a browser over Wi-Fi. This project shows how embedded devices can support security monitoring and intrusion awareness. It also helped strengthen skills in Arduino IDE configuration, wireless networking, IoT troubleshooting, and technical documentation.

## Security Note
This project should only be used on networks and locations where monitoring is authorized. The camera stream should remain on a trusted local network and should not be exposed directly to the public internet.

