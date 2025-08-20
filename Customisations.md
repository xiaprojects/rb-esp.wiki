# License
The RB project is open-source this means you can see the source code and source hardware design, tutorial and all the published information. License model is dual:
- Free for personal use name **COMMUNITY EDITION**
- Commercial agreement for commercial distribution name **COMMERCIAL**
We also offer other tailor made agreement for the following topics:
1. Sponsorship
2. Investors
3. Custom feature development to be released to community
4. Custom feature development for internal use

Why is important understand licensing model? Because in commercial usage you CAN NOT make changes and release a RB "like" version.
## Community
There is a community available to share your idea and feature request. The Community is composed by the following personas:
1. RB Stakeholders
2. RB Developers
3. RB Builders
4. Other avionics developers
Community is available here: [Discord Channel](https://discord.gg/G4u6kjmrUG)
# Apply
Here you can find useful information to request or implement a customisation
## Requirements
1. Skills to implent the change
2. [Discord Channel](https://discord.gg/G4u6kjmrUG) account
3. Github account
4. Understanding current RB architecture
5. Having already a working RB
6. Description of the change with impact
7. Development tools (check below to examples)
8. Know how for Markdown or merge request
## Procedure
1. Propose your idea in [Discord Channel](https://discord.gg/G4u6kjmrUG)
2. Open an issue here: [Issues](https://github.com/xiaprojects/rb-esp/issues)
3. Implement
4. Post on Discord a Video and pictures of working change
5. Open merge request
###
# Tutorial
## Guidelines
### Code architecture
| Cluster | Topic | Description |
| --- | --- | --- |
| SDK | LVGL | Today the 1.2.0 is based on 8.4, we will migrate to latest LVGL framework |
| SDK | OS | Today the 1.2.0 is based on FreeRTos, we will migrate to a Certified for Aviation RT OS |
| LINE | RB | Using BuildMachine.h you can change the product line and feature to be compiled |
| UI | Page | Each page is inside a dedicated file |
| UI | Events | Events are well clear reading an existing header .h file of a page, you must implement all of them |

### How to customise
## Flashing
### Tool
### ESP Tool
## Development
### Install Visual Code
| Step | Picture |
| --- | --- |
| Download existing Waveshare source example | https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-2.8C/ESP32-S3-Touch-LCD-2.8C-Demo.zip |
| Decompress the ZIP | You need only the folder ESP-IDF/... |
| Clone repository | git clone git@github.com:xiaprojects/rb-esp.git |
| Overwrite the Waveshare files with RB Repository | ![OverwriteTheDemoSoftware](https://github.com/user-attachments/assets/0eb0a40a-5655-4977-a6f4-3c8f8e1f290f)  |
| Open the folder with Visual Studio Code |  ![OpenWithCode](https://github.com/user-attachments/assets/db50b940-0960-417b-ae79-1e6f6253bfe1) |
| Install ESP Plugin | ![VSPlugin](https://github.com/user-attachments/assets/0436b31a-99a2-4656-94c9-c9bf728f2ed0) |
| Configure the CPU |  ![VSCompilation](https://github.com/user-attachments/assets/129026c6-fa73-4873-bfda-f5c22f7aefad) |
| Start compilation | Click on the "flame" icon |
### Configure VSCode
### Compile RB
First of all we strongly suggest to use official binaries, instead of trying to compile and install your build: official builds are enriched by code checks and automatic testing suites for reliability and are build by automatic system.

Second: compilation of embedded ESP with FreeRTos and LVGL requies skills on C and low level implementation that may change during SDK evolutions.
#### Tips
| Problem | Solution |
| --- | --- |
| I have errors on the SDK | delete **sdkconfig** file and make a clean |
| I have errors on the LVGL | manually patch LVGL and verify if the **sdkconfig** is correctly loaded |
| I have RB compilation error | try to ask to the community, you shall have the knoledge base to fix them |


### Customise a feature
1. Identify the file to be modified
2. Modify it
3. Create a test case
4. Create a failure test case
5. Evaluate environment condition that may fail your customisation
6. Enable the INOP screen on these conditions
7. Record a Video of the entire journey
8. Open the ISSUE
9. Make the merge request with comment # of the issue