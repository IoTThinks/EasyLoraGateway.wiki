## 1. UART USB
This UART USB is used to link ESP32 board to USB of laptop.
* We can buy one at http://www.proe.vn/cp2102-usb-to-ttl-uart-full_p1_1-1_2-1_3-744_4-845_9-2_11-20_12-1_13-8.html OR http://hshop.vn/products/mach-chuyen-usb-uart-cp2102
* You need to install the driver (based on your operating system) at https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers.
* We need to weld the RTS pin. So do it right. Without RTS pin, you can not upload the sketch to the board.

![usb uart](https://user-images.githubusercontent.com/29994971/40470956-45d1f9b4-5f5f-11e8-822e-46fa3322e0c9.jpg)

## 2. Easy LoRa board - CloudFermi
This is the main board.
* We need those pins covered in RED.
* Pin I34 is an available input pin for optional sensor.

![20180524_135930](https://user-images.githubusercontent.com/29994971/40471286-59d7b704-5f60-11e8-9c17-034684a84c51.jpg)

## 3. Connecting Easy LoRa board to UART USB
Now, connect them right:
* UART USB TXD to Easy Lora RXD. <b>DO IT RIGHT!!!</b>
* UART USB RXD to Easy Lora TXD. <b>DO IT RIGHT!!!</b>
* UART USB GND to Easy Lora (-).
* UART USB 5V to Easy Lora 5V.
* UART USB DTR/RTS to Easy Lora DTR.
* UART USB RTS to Easy Lora RTS. You need to weld an extra pin in UART USB.
* Connect the antenna to the chip LoRRa in the Easy LoRa board.

From top
![20180524_140802](https://user-images.githubusercontent.com/29994971/40471496-138cb30c-5f61-11e8-860a-dce2ae7d0bb9.jpg)

From other side
![20180524_140843](https://user-images.githubusercontent.com/29994971/40471553-365ae6e2-5f61-11e8-88ea-1d19793c7f29.jpg)

## 4. Connect USB UART to USB port of laptop
Now, plug the UART USB to the USB port of the laptop.
You should see some "light" in both UART USB and Easy LoRa board.
![20180524_141449](https://user-images.githubusercontent.com/29994971/40471605-5a002684-5f61-11e8-8ff3-dda138d87c10.jpg)

## 5. External power adapter
For stable operation, we should use a 5V adapter with round output jack.
* LoRa, WiFi and BLE can take more than 150mA during operation (which more than what USB port can provide). It's strongly recommended to power the board by an external 5V adapter.
* You can buy one at http://hshop.vn/products/nguon-adapter-dc-5v-2a
* <b>DO NOT</b> put in the 5V of the board to UART USB and plug in the 5V adapter at the same time.
Unplug the 5V pin to UART USB and plug in the 5V adapter.
![power](https://user-images.githubusercontent.com/29994971/40477222-1513434e-5f70-11e8-889d-48beecf45b81.jpg)

