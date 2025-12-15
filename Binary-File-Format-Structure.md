# Formats
- [.bin (V1)](https://github.com/unitycoder/UnityPointCloudViewer/wiki/Binary-File-Format-Structure#default-custom-bin-data-aka-v1-not-brekel-format-or-cloudcompare-bin)
- [.ucpc (V2)](https://github.com/unitycoder/UnityPointCloudViewer/wiki/Binary-File-Format-Structure#custom-v2-ucpc-binary-format)
- [.pcroot (V3)](https://github.com/unitycoder/UnityPointCloudViewer/wiki/Binary-File-Format-Structure#custom-v3-tiles-pcroot-and-pct-rgb)
- [Animated Brekel Export: .bin (2)](https://github.com/unitycoder/UnityPointCloudViewer/wiki/Binary-File-Format-Structure#animated-brekel-output-bin-format-2)
- [Animated Brekel Export: .bin (3)](https://github.com/unitycoder/UnityPointCloudViewer/wiki/Binary-File-Format-Structure#animated-brekel-output-bin-format-3)

## Default custom .bin data aka V1 (not brekel format or CloudCompare .bin)

### EXAMPLE ###
    01 B5 E5 26 00 01 30 4C
    2A 40 57 5B D9 3F 7D 3F
    9D 3F 00 00 80 3F 00 00
    80 3F 00 00 80 3F AA 82
    69 40 DC 46 13 40 1E A7
    C8 3F FC FB 7B 3F F8 F7

### HEADER 5 bytes ###
- byte version (0 or 1 for normal point cloud data, 0 is the original first version, use 1 for now)
- int32 totalPoints (total amount of points in this file
- bool containsRGB (true or false, if RGB data is included

### DATA ###
- float x
- float y
- float z
- float R (optional)
- float G (optional)
- float B (optional)
- (repeat for all points)

--------------------------------------

## Custom (v2) .ucpc binary format

### EXAMPLE ###
    75 63 70 63 02 01 61 e4
    20 00 e3 53 b9 c0 78 b7
    d2 bd 67 66 14 c1 4f 58
    bd 40 7e 00 82 3e 38 be
    03 41 a7 22 b6 c0 8d 62
    13 d0 0e 3f 94 08 f1 e4

![unitycoder-binary-v2-header](https://user-images.githubusercontent.com/5438317/67618664-ec4f1080-f7fa-11e9-8a89-70259d331fbd.png)


### HEADER 34 Bytes ###
- string magic_string : 4 bytes : value = "ucpc"
- bool binary_version : 1 byte (should be set to 2)
- bool contains_rgb : 1 byte (should be set to true and must include color data)
- int pointcount : 4 bytes
- float bounds_min_x : 4 bytes
- float bounds_min_y : 4 bytes
- float bounds_min_z : 4 bytes
- float bounds_max_x : 4 bytes
- float bounds_max_y : 4 bytes
- float bounds_max_z : 4 bytes

### DATA ###
- float x
- float y
- float z
- ... (rest of the XYZ values one by one)
- float R (optional)
- float G (optional)
- float B (optional)
- ... (rest of the RGB values one by one)

--------------------------------------

## Custom (v3) tiles .pcroot (and .pct, .rgb)

**.pcroot** is ascii, |-character separated index file, containing list of point cloud tiles

### HEADER ###
`1|4|2155617|-28.617|-0.514445|-1.03455|29.9256|1.26955|86.51015|0.680891|90.6809|0|2`
<br>
1 = version (int) (1 = original, 2 = packed v3 format)<br>
4 = grid size (float)<br>
2155617 = total point count (long)<br>
-28.617 = cloud boundsMinX (float)<br>
-0.514445 = cloud boundsMinY (float)<br>
-1.03455 = cloud boundsMinZ (float)<br>
29.9256 = cloud boundsMaxX (float)<br>
1.26955 = cloud boundsMaxY (float)<br>
86.51015 = cloud boundsMaxZ (float)<br>
0.680891 = auto-offset X (float)<br>
90.6809 = auto-offset Y (float)<br>
0 = auto-offset Z (float)<br>
2 = packMagic value (float) (optional, comes from commandline tools if use packMagic value. Its used for adjusting float packing to avoid errors in large tiles. Example: If your gridsize is 500, use 2 for packmagic)<br>
<br>
### DATA ###
`sample3201.pct|13376|-3.999089|0.3418615|4.25345|3.999676|0.78206|7.97845|1|2|3|0|0`
<br>
sample3201.pct = filename<br>
13376 = tile point count<br>
-3.999089 = tile boundsMinX<br>
0.3418615 = tile boundsMinY<br>
4.25345 = tile boundsMinZ<br>
3.999676 = tile boundsMaxX<br>
0.78206 = tile boundsMaxY<br>
7.97845 = tile boundsMaxZ<br>
1 = tile cell x index (only for packed colors, otherwise 0)<br>
2 = tile cell y index (only for packed colors, otherwise 0)<br>
3 = tile cell z index (only for packed colors, otherwise 0)<br>
0 = averageTimeStamp, double (if enabled)
0 = overlapRatio, float (if enabled)
<br>

### .PCT (Point Cloud Tile) ###
- float x
- float y
- float z
- ... (rest of the XYZ values one by one)

### .PCT.RGB (Point Cloud Tile Color Data) ###
- float r
- float g
- float b
- ... (rest of the RGB values one by one)

--------------------------------------
### ANIMATED BREKEL OUTPUT .BIN FORMAT (2) ###

### HEADER ###
- byte version (2 for brekel data)
- int32 numberOfFrames (how many frames of data)
- int32 frameRate (not used)
- bool containsRGB (true or false, if RGB data is included)
- int32[] pointsPerFrame (array of how many points for each frame)
- int64[] binaryPositionForEachFrame (array of indexes to each frame data position in file)

### DATA ###
- float x
- float y
- float z
- float R (optional)
- float G (optional)
- float B (optional)
- (repeat for all points for each frame)

-------------------
### ANIMATED BREKEL OUTPUT .BIN FORMAT (3) ###

https://brekel.com/brekel-pointcloud-v3/
Format 3 supports file streaming.

### HEADER ###
- byte version (3 for new brekel data)
- int32 numberOfFrames (how many frames of data)
- int32 frameRate (not used)
- bool containsRGB (true or false, if RGB data is included)
- int32[] pointsPerFrame (array of how many points for each frame)

### DATA ###
_(frame n)_
- float x
- float y
- float z
- _(repeat for all points for this frame)_
- float R (optional)
- float G (optional)
- float B (optional)
- _(repeat for all colors for this frame)_

_(frame n+1)_<br>
- float x
- float y
- float z
- _(repeat for all points for this frame)_
- float R (optional)
- float G (optional)
- float B (optional)
- _(repeat for all colors for this frame)_

_(repeat all frames)_

-------------------

### TOOLS ###
- Free Hex Editor/Viewer : https://mh-nexus.de/en/hxd/
- Online Hex Editor/Viewer : https://hexed.it/
