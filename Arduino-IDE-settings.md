# Installing Arduino software, FED4 board, and FED4 library.


### [Download and install the Arduino IDE](https://docs.arduino.cc/software/ide-v2/tutorials/getting-started/ide-v2-downloading-and-installing/)
    

### Launch the Arduino IDE and click on File > Preferences. Add the following URL to the field "Additional Board Manager URLs":

    https://espressif.github.io/arduino-esp32/package_esp32_index.json

<img width="600" alt="image" src="https://github.com/user-attachments/assets/fac33fb1-4e0c-4404-9bb3-68c839e576eb" />


### Click Tools > Board > Boards Manager and search for "Espressif". Find "esp32 by Espressif Systems" in the results and click "Install". The installation process will take a few minutes, go get a coffee.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/0db422ec-3772-415d-9872-d2f86d39cc09" />


### Download the [FED4 library](https://github.com/KravitzLabDevices/FED4/archive/refs/heads/main.zip) and extract it to your Arduino/libraries folder:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/617aefd4-6aa3-4481-8bd3-8b2cfc532a2d" />

---


# Flashing FED4

### Restart the Arduino IDE and click on File>Examples>FED4>Programs to select a FED4 program to flash.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/dd4134ad-b02e-408e-9ce3-ce2499b9d170" />


### Plug FED4 into your computer via the USB-C connection.  You should hear the USB connection jingle.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/8c353b81-5aa3-488b-b109-328902e41a62" />


### Click Select Board>Select other board and port. Search for "fed4" and click on FED4 and the connected USB port. Click OK.  

<img width="600" alt="image" src="https://github.com/user-attachments/assets/25ea969f-365b-4d4a-bd53-908e17e3543e" />


### Click the arrow to flash FED4.  This may take ~5 minutes the first time you flash, it will get faster on subsequent flashes.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/1a8aa80a-0277-4a20-b1d0-14a3b8e4d502" />

### When it is done, the Output window will show this:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/f5898652-b870-45d5-a971-e0898621e8da" />


### Board settings
<img width="600" alt="image" src="https://github.com/user-attachments/assets/5fb0511a-322b-4edf-b31b-0155b73b3eff" />