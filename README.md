# MidTBot ESP32

![](https://github.com/bdring/midTbot_esp32/blob/master/Docs/images/20190721_092227.jpg)

The MidTBot is a small and simple little pen plotter. All of the custom parts are 3D printed. The rest of the parts are low cost and easy to get.

The controller uses an ESP32 running Grbl_ESP32 firmware. It can be controlled via USB, Bluetooth or Wifi. You can simply upload gcode files to the unboard SD card and print.


The machine is controlled by a unique H-bot configuration, that uses a single belt. Two small stepper motors drive that belt in a special way to move in the X/Y plane. The pen is lifted by a hobby servo using a very simple and accurate mechanism.

[Here is a link to a video of the plotter in action.](https://www.youtube.com/watch?v=jiwWCrCfXrY)

The project is open source (Creative commons 4.0 Attribution - Share Alike) and all the files are in this Githob repo. Assembly instructions [are here](https://github.com/bdring/midTbot_esp32/wiki/Assembly-Instructions). If you have questions, please ask them by opening an issue in this repo.

### Hardware Upgrades

- **0.96" I2C OLED Display + FluidNC Config:** See [Docs/hardware_upgrade_oled.md](Docs/hardware_upgrade_oled.md), printable cover [STL/midt_esp32_cover_V2_oled.stl](STL/midt_esp32_cover_V2_oled.stl), and [Firmware/midtbot_esp32_v2_oled.yaml](Firmware/midtbot_esp32_v2_oled.yaml).

### Check it out on GrabCad

Click on image for interactive viewer in browser.

[![GrabCAD](https://github.com/bdring/midTbot_esp32/blob/master/Docs/images/grabcad_model.png)](https://workbench.grabcad.com/workbench/projects/gcj3zJAQexD3ve_8KkwymatyKXhCWnRs8TB5U1ojGxl3s4#/space/gcP-lh4vchvUQ6FbfQFYGKVWLmIdnV8aq2IyxzoECw8woR/link/1918044)

### Kits

There currently are no full kits for sale. [Controller kits are available on Tindie](https://www.tindie.com/products/33366583/midtbot-esp32-v1-controller-kit/).

### Donation

This project represents a lot of work. Please consider a safe, secure and highly appreciated donation via the PayPal link below.

[![](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=TKNJ9Z775VXB2)
