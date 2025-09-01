Since the 1.1.19 there is the support for external content.

# Features
* GPS Map Tiles
* Splash screen
* Checklist

### Tools
* Gimp can export BMP at 16 bit 565

# GPS Map Tiles Mercatore home made
* On the screen will be displayed the filename of the BMP to be loaded
* BMP shall be 565 360x480px
* Naming is LATILONG.bmp ex.: 43.11 12.03 will be rounded to 43001200.bmp for a Zoom=1
* Zoom can be 4300/100 4300/50 4300/20 so tiles will be a matrix based on the round
* Zoom = 1 43001200.bmp 44001200.bmp
* Zoom = 2 42501150.bmp
* Zoom = 5 42201220.bmp
* You can ask a template or public map in support chat
* In the future we will post scripts to generate automatically the files

# GPS Map MapBox MBTiles
How to recreate the sdcard maps using existing DB Tiles MapBox style (sqlite)
## Requirements MBTiles
1. You have the knoledge base to do that, otherwise ask to the community
2. You have the map in MapBox Tiles format 
3. You have a PC Windows or Linux or Mac and python knoledge
4. SDCard compatible

## Expected output MBTiles
* Folders structure and files to be copied in the SDCard
<img width="1282" height="701" alt="ExampleMBTilesFolderStructure" src="https://github.com/user-attachments/assets/fb33a1a7-0f09-42e6-adad-ea6cea93988d" />



## Tools MBTiles
1. https://github.com/mapbox/mbutil.git To extract the file
2. https://ffmpeg.org/download.html To convert the images to BMP RGB565
3. Map files
4. https://exiftool.org/install.html To verify the generated files
5. https://www.sqlite.org/download.html To inspect the mapbox file
6. Batch script to convert PNG to BMP RGB565

### MapBox Sources
Warning: not all maps are free, before dowload or use of the maps, **please verify the license model and pay the subscription to the vendor**.

RB-02 is a Mapbox raster viewer: maps licenses is in charge to the user.


Example of available sources:
- https://www.openflightmaps.org/
- https://www.geoportail.gouv.fr/donnees/carte-oaci-vfr 
- https://xcsoar.org/download/maps/
- https://github.com/stratux/stratux/blob/master/mapdata/download_mapdata.sh

### convert_png_to_rgb565.bat
```
@echo off
setlocal enabledelayedexpansion

REM Set input and output directory (can be the same)
set "INPUT_DIR=%CD%"
set "OUTPUT_DIR=%CD%\converted"

REM Create output directory if it doesn't exist
if not exist "%OUTPUT_DIR%" mkdir "%OUTPUT_DIR%"

REM Recursively find all PNG or JPG files
for /r "%INPUT_DIR%" %%F in (*.png) do (
    REM Get full path and filename
    set "FULLFILE=%%~fF"
    set "FILENAME=%%~nF"
    set "EXT=%%~xF"
    
    REM Get relative path from input dir
    set "REL_PATH=%%~dpF"
    set "REL_PATH=!REL_PATH:%INPUT_DIR%=!"
    
    REM Replace leading backslash
    if "!REL_PATH:~0,1!"=="\" set "REL_PATH=!REL_PATH:~1!"

    REM Build output subdir path
    set "OUT_SUBDIR=%OUTPUT_DIR%\!REL_PATH!"
    if not exist "!OUT_SUBDIR!" mkdir "!OUT_SUBDIR!"

    REM Convert to BMP RGB565
    echo Converting: !FULLFILE!
    ffmpeg -y -i "!FULLFILE!" -pix_fmt rgb565le -f image2 "!OUT_SUBDIR!\!FILENAME!.bmp"
)

echo Done.
pause
```

### bash_script_download_from_mapbox_server.sh
This script is only an example to download the MB Tiles from a MapBox compatible server.
This can be applied as example to the Open VFR Map for France after your have PERSONALLY registered and granted by API-Key.
```
#!/bin/bash
# France bounding box
LAT_MIN=43.0
LAT_MAX=50.5
LON_MIN=-1.5
LON_MAX=7.0
# IGN WMTS tile server
TILE_URL_TEMPLATE="HereIsThe{x}{y}{z}ServerUrlPath"

OUTPUT_DIR="tiles"
# Convert lon to tile X
lon2tileX() {
  local lon=$1
  local z=$2
  echo "
  scale=10;
  n = 2^$z;
  x = ($lon + 180.0) / 360.0 * n;
  if (x < 0) { x = 0 }
  x / 1
  " | bc -l
}

# Convert lat to tile Y (safe version)
lat2tileY() {
  local lat=$1
  local z=$2
  echo "
  scale=10;
  define pi() { 4*a(1); }
  define rad(x) { x * pi() / 180.0; }
  n = 2^$z;
  latr = rad($lat);
  c = c(latr);
  if (c == 0) { c = 0.000001 }  # prevent divide-by-zero
  y = (1 - l(s(latr) + 1 / c) / pi()) / 2 * n;
  if (y < 0) { y = 0 }
  y / 1
  " | bc -l
}

lat2tileY2() {
  local lat=$1
  local z=$2
  local rad=$(echo "$lat * 3.14159265358979323846 / 180.0" | bc -l)
  local n=$(echo "2^$z" | bc)
  echo $(echo "(1.0 - l((s($rad) / c($rad) + (1.0/c($rad))))/3.14159265358979323846)/2.0 * $n" | bc -l)
}


# Loop through zoom levels
for Z in {8..11}; do
X_MIN=$(lon2tileX $LON_MIN $Z |  awk '{printf "%d", $1}')
X_MAX=$(lon2tileX $LON_MAX $Z|  awk '{printf "%d", $1}')
Y_MIN=$(lat2tileY2 $LAT_MAX $Z|  awk '{printf "%d", $1}')
Y_MAX=$(lat2tileY2 $LAT_MIN $Z|  awk '{printf "%d", $1}')


  # Validate ranges
  if [ "$X_MIN" -gt "$X_MAX" ] || [ "$Y_MIN" -gt "$Y_MAX" ]; then
    #echo "Invalid tile range at zoom $Z, skipping..."
    continue
  fi


  

  for X in $(seq $X_MIN $X_MAX); do
    for Y in $(seq $Y_MIN $Y_MAX); do
      URL=${TILE_URL_TEMPLATE//\{z\}/$Z}
      URL=${URL//\{x\}/$X}
      URL=${URL//\{y\}/$Y}

      OUTDIR="$OUTPUT_DIR/$Z/$X"
      OUTFILE="$OUTDIR/$Y.jpg"

      mkdir -p "$OUTDIR"
      #echo "Downloading Z:$Z X:$X Y:$Y"
      #echo curl -s -f "$URL" -o "$OUTFILE" || echo "Failed to download $URL"
    done
  done
done
```

## Setup MBTiles
1. You shall have Python installed and available on the PATH
2. You shall have ffmpeg installed and available on the PATH
3. Download the MapBox files
4. Prepare the SDCard on the reader
5. You shall have the tools to understand if the BMP file is correctly RGB565

### Process MBTiles
1. Using the [1] python script decompress the SQL-Lite file into folder/images, example is zoom/x/y.png
2. Using the [6] conver the PNG files to BMP RGB565
3. Copy the folder to the SDCard, structure shall be plain without any prefix


# Splash screen
* BMP 565
* Naming: SS48016.bmp
* Resolution: 480x480


# Checklist
* Naming: check.txt
* Size: up to 4096 bytes
* Format: suggested to use UTF8 LF without CRLF (Unix style, no windows style)

