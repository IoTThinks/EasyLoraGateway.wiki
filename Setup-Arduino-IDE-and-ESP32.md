## 1. Install USB UART driver
Go to https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers
* Download the driver based on your operating system. My operating system is Windows 7 (64-bit).
![uart-driver](https://user-images.githubusercontent.com/29994971/40474206-a0879bda-5f68-11e8-91af-fbbc86f7d433.png)

* Unzip the file and run CP210x..._v64.exe (if your Windows is 64 bit). Run CP210x...v32.exe (if your Windows is 32 bit).
Don't know what is 64 bit? Then use the 64 bit version. 
![uart-driver-2](https://user-images.githubusercontent.com/29994971/40474591-a51463f8-5f69-11e8-9312-e5aa3a55b01e.png)

* After finishing installing the driver, put in your UART USB to your USB port of your laptop, check the Computer management > Device Manager > Ports, you should see "Silicon Labs CP210x USB to UART Bridge". Your COM number may be different. So remmember your COM number for later section.
![uart-driver-3](https://user-images.githubusercontent.com/29994971/40474592-a6693f6c-5f69-11e8-86ca-b942445c30c1.png)
Done.

## 2. Install Arduino IDE
* Go to https://www.arduino.cc and download the latest Arduino IDE. Click "Just download" to get the installation file.
![ide1](https://user-images.githubusercontent.com/29994971/40475647-4885dcd6-5f6c-11e8-8c3c-ed1637936b00.png)

* Let everything default and finish installing the Arduino IDE
![ide2](https://user-images.githubusercontent.com/29994971/40477845-ae8f5f20-5f71-11e8-9163-45e91629df93.png)

Ok, click Install to install COM driver for Arduino IDE. Total is 4-5 times for many kinds of drivers.
![ide3](https://user-images.githubusercontent.com/29994971/40478176-922812ea-5f72-11e8-8a76-5abb32ec99a8.png)

Done.

## 3. Install library for ESP32
We need to install ESP32 library for Easy LoRa gateway as it uses ESP32 as the core processor.
ESP32 controlls GPIO, WiFi, BLE and even SPI for LoRa.
We can use git to download the ESP32 library. However, let do it the simplest way.

* Go to https://github.com/espressif/arduino-esp32, Click on "Clone and download" > Download ZIP.
![esp32-1](https://user-images.githubusercontent.com/29994971/40570635-fa760718-60b6-11e8-9bb9-0e38ad95077b.png)

* Go to C:\Program Files (x86)\Arduino\hardware\, create a folder espressif and create a subfolder esp32 inside espressif 
![esp32-2](https://user-images.githubusercontent.com/29994971/40570742-1b71422e-60b8-11e8-9275-c7a511ed125a.png)

* Unzip the espressif file above and copy the content INSIDE the zip file to C:\Program Files (x86)\Arduino\hardware\espressif\esp32
![esp32-3](https://user-images.githubusercontent.com/29994971/40570791-ad5c27b2-60b8-11e8-87dc-aab7f9e91e4e.png)

* After copying the files, it should be like the below.
![esp32-4](https://user-images.githubusercontent.com/29994971/40570816-00657c42-60b9-11e8-8324-a59629af9058.png)

* Now open Arduino IDE, click Tools > Board > (scroll down) ESP32 Dev Module. If you see a lot of ESP32 boards, you've DONE successfully.
![esp32-5](https://user-images.githubusercontent.com/29994971/40570851-6a6b202e-60b9-11e8-8a55-7bdb41fbbd13.png)

* Go to C:\Program Files (x86)\Arduino\hardware\espressif\esp32\tools, click on <b>get.exe</b> and <b>Run as Administrator</b>
![ide4](https://user-images.githubusercontent.com/29994971/40697534-d7d078e2-63f4-11e8-8ef9-59f07a88c335.png)

* After finishing download, you should see xtensa-esp32-elf folder.
![ide5](https://user-images.githubusercontent.com/29994971/40697033-ac575b60-63f2-11e8-8a73-1172de6d8da9.png)

* Reboot Arduino IDE.

Done.

## 4. Troubleshooting:
* IF you have some warnings about "Invalid library found ... BLE or AzureIoT", the clone in step 3 doesn't get all sourcecode about BLT or AzueIoT. You can simply ignore them if you're not using BLE or AzueIoT. OR you can instead [here](https://git-scm.com/download/win) and get all the source code as bellow INSTEAD of Step 3.
`git clone --recursive -j8 https://github.com/espressif/arduino-esp32.git`
![git-esp32](https://user-images.githubusercontent.com/29994971/41085518-79814f64-6a61-11e8-884c-a5c5d5473766.jpg)

<b>References</b>:
* We would like to thanks IoTMaker.vn for their clear documents at https://esp32.vn/arduino/install.html#chuan-bi. We have used it for our very first use of ESP32 some time back.