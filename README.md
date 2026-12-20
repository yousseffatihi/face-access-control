# Face Access Control

A door that opens when it recognizes your face or your RFID card. Built with two Raspberry Pi 4 boards, an ESP8266 and a servo motor.

![The prototype: an RC522 card reader, an ESP8266 on a breadboard and an SG90 servo](docs/images/prototype.jpg)

**[Marouan Baaziz](https://github.com/MarouanZiz)** and **[Youssef Fatihi](https://github.com/yousseffatihi)** built this in 2023 for the Master 2IA (Computer Science and Artificial Intelligence) at Université Ibn Tofaïl, supervised by **Abdesslam Ait Madi**.

## Demo

[![Nine moments from the demo video: the door controller, the Raspberry Pi 4, the Pi camera, a known face recognized, the servo moving, an RFID card at the reader, the owner adding a person in the app, an unknown face refused, and the email sent to the owner](docs/images/demo-grid.jpg)](https://drive.google.com/file/d/1ybhKiYbbFaUCrv4r4WYznYII8UweThZn/view?usp=sharing)

**[Watch the full demo video](https://drive.google.com/file/d/1ybhKiYbbFaUCrv4r4WYznYII8UweThZn/view?usp=sharing)** (3 min 24 s, in French). Faces and private details are hidden.

## What it does

- **Recognizes faces** with a Raspberry Pi 4 and Pi Camera V2, then opens the door for known people.
- **Reads RFID cards** as a second way in.
- **Emails the owner** a picture when an unknown face shows up.
- **Logs every attempt**, accepted or refused, in a MySQL database.
- **Gives the owner a desktop app** to add people and search the logs.

## How it works

![Network diagram: the camera node, server, door controller, laptop and router with their IP addresses, and what they send each other for known faces, unknown faces and RFID cards](docs/images/network.svg)

*Redrawn from [our original 2023 diagram](docs/images/architecture-2023.jpg).*

1. The camera Raspberry Pi captures a face and compares it with the known ones.
2. **Known face** (green): it tells the ESP8266 to move the servo, and the entry is saved in the database.
3. **Unknown face** (red): the door stays closed, the attempt is saved, and the owner gets an email with the picture.
4. **RFID card**: the ESP8266 asks the server whether the card is valid before opening.
5. **Laptop** (yellow): the owner's app reads the logs from the server and sends new faces to the camera over FTP.

## The owner's app

![The administration window, with buttons to check or add a person and a table of access logs](docs/images/interface.svg)

*Redrawn from a 2023 screenshot, with sample names and times.*

## Hardware

| Part | Role |
|---|---|
| Raspberry Pi 4 + Pi Camera V2 | Captures and recognizes faces |
| Raspberry Pi 4 | Hosts the API and the database |
| ESP8266 (NodeMCU) | Controls the door over Wi-Fi |
| RC522 reader | Reads RFID cards |
| SG90 servo | Moves the door |

### Wiring

![Wiring of the ESP8266 door controller. RC522 reader: 3.3V to 3V3, RST to D1, GND to GND, MISO to D6, MOSI to D7, SCK to D5, SDA to D2, IRQ not connected. SG90 servo: signal to D4, power to 3V3, ground to GND](docs/images/wiring.svg)

*Redrawn from [our original 2023 wiring diagram](docs/images/wiring-2023.jpg).*

This is the wiring as we drew it in 2023. An SG90 servo is made for about 5 V, so for a new build, power it from a 5 V supply that shares its ground with the ESP8266.

## Code

| Folder | Content | Built with |
|---|---|---|
| [`camera/`](camera) | Face recognition on the Raspberry Pi | Python, OpenCV, face_recognition, picamera |
| [`interface/`](interface) | Desktop app, and the script that sends new faces to the Pi | Python, Tkinter, ftputil |
| [`server/`](server) | REST API for users and access logs | PHP 8.1, Lumen 10, MySQL |

In `camera/`, the main program is `check_face.py`. `program rasp camera.py` is another version kept for reference. Do not use it on a door: it also calls `/open` for unknown faces.

## About this repository

This is our original 2023 code. For publication, we replaced a password with `change-me` and left out the server's `.env`, logs and `vendor/` folder, and the face photos. In the original 2023 diagram, we covered two sample webcam pictures with silhouettes. This README and the redrawn images were made later.

- The ESP8266 sketch and the `send_mail.py` script are not included yet.
- The IP addresses are those of our test network.
- This is a student prototype. The API and the door's `/open` address have no authentication, so do not use it to protect a real door.
