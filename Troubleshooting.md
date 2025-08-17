## How to ask Support
1. Read all the Wiki documents
2. Verity in open and closed isses if the problem is already mentioned
3. Check in table below if there some workaround
4. Ask to the community --> Donate a coffee


### Community support
Community support is free and is in [Discord Channel](https://discord.gg/G4u6kjmrUG)


### Common problems
| Id | Topic | Fix | Link |
|---|---|---|---|
| [52](https://github.com/xiaprojects/rb-esp/issues/52) | Black screen on boot | The community reported the black screen during boot or after an update. After long analysis we discovered that this is a POWER problem.| [Startup behavior](https://github.com/xiaprojects/rb-esp/wiki/Troubleshooting) |
| [52](https://github.com/xiaprojects/rb-esp/issues/52) | Black screen on boot | SD Card Slot may have dust, plug an sd card and remove it| |
| [52](https://github.com/xiaprojects/rb-esp/issues/52) | Black screen on boot | Boot Loader may not be compatible: flash without bootloader| ![FlashParameters](https://github.com/user-attachments/assets/6ec8a2a7-251a-4861-8966-0094dd6739e7) |
| [52](https://github.com/xiaprojects/rb-esp/issues/52) | Black screen on boot | Reinstall the software with Clear checkbox | https://youtu.be/GbYNz0SvVLU |
| [52](https://github.com/xiaprojects/rb-esp/issues/52) | Black screen on boot | SD Card not recognized, wrong file system | [Installation](https://github.com/xiaprojects/rb-esp/wiki/Installation)  |
| [52](https://github.com/xiaprojects/rb-esp/issues/52) | Black screen on boot | SD Card not supported, wrong size | [Installation](https://github.com/xiaprojects/rb-esp/wiki/Installation)|
| [52](https://github.com/xiaprojects/rb-esp/issues/52) | Black screen on boot | SD Card not recognized, dirty pin: clean the pin ||
|[18](https://github.com/xiaprojects/rb-esp/issues/18) | GPS not recognized ad any speed| GPS is 5V|[Wiring-Diagram](https://github.com/xiaprojects/rb-esp/wiki/Wiring-Diagram)|
|[67](https://github.com/xiaprojects/rb-esp/issues/67) | Gyroscope instable | Install the specific calibration software|Calibrate and verify|

### Startup behavior
The RB startup is updated to facilitate the discovery of any problem on the display:
1. Boot
2. Backlight OFF
3. Buzz On
4. Progress bar shall appear on the display
5. Backlight 10%
6. SD Card initialisation
7. Backlight 100%


So if you can ear the Buzzer and see the backlight going on you have a POWER problem on the +5V, to validate the power problem disconnect EVERYTHING (GPS, BMP, 12V adapter, anything) and power the display on USB port, it shall work.

Another check that you can do is to press the reset button and check if the device works: if yes it has too low power on cold boot.