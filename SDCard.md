Since the 1.1.19 there is the support for external content.

# Features
* GPS Map Tiles
* Splash screen
* Checklist

### Tools
* Gimp can export BMP at 16 bit 565

# Content
## GPS Map Tiles
* On the screen will be displayed the filename of the BMP to be loaded
* BMP shall be 565 360x480px
* Naming is LATILONG.bmp ex.: 43.11 12.03 will be rounded to 43001200.bmp for a Zoom=1
* Zoom can be 4300/100 4300/50 4300/20 so tiles will be a matrix based on the round
* Zoom = 1 43001200.bmp 44001200.bmp
* Zoom = 2 42501150.bmp
* Zoom = 5 42201220.bmp
* You can ask a template or public map in support chat
* In the future we will post scripts to generate automatically the files


## Splash screen
* BMP 565
* Naming: SS48016.bmp
* Resolution: 480x480


## Checklist
* Naming: check.txt
* Size: up to 4096 bytes
* Format: suggested to use UTF8 LF without CRLF (Unix style, no windows style)

