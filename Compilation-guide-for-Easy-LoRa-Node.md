## 1. Connect Easy LoRa Node to laptop
Just simply plug the micro usb of Heltec board to the usb port of your laptop.
![node-4](https://user-images.githubusercontent.com/29994971/40830453-ad5c3872-65b0-11e8-95f0-ef43f6cd3891.png)

## 2. Setup Arduino IDE and ESP32 library
Easy LoRa node uses Heltec Lora Wifi 32 which is an ESP32 board. Hence, the instruction to setup Arduino IDE and ESP32 library is the same as with Easy LoRa gateway.

If you already finished this step for Easy LoRa gateway then you could skip this step.
https://github.com/IoTThinks/EasyLoraGateway/wiki/Setup-Arduino-IDE-and-ESP32

## 3. Setup external libraries
* Include library for SSD1306. This is for the OLED of node.
![node-2](https://user-images.githubusercontent.com/29994971/40830248-1b6ff52a-65b0-11e8-916e-4b56e7a61146.png)

* Reboot Arduino IDE.

## 4. Compile source code for Easy LoRa Node
* Open file EasyLoRaNode.ino in Arduino IDE.
![node-3](https://user-images.githubusercontent.com/29994971/40830327-52583fa2-65b0-11e8-8461-dd9bf7791ad9.png)

* Change board to Heltec_WiFi_LoRA_32
![node-1](https://user-images.githubusercontent.com/29994971/40828929-326c19ec-65ac-11e8-83e7-42041a5a646c.png)