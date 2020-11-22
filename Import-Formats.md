### DX11 Converter
-  XYZ, XYZRGB, CGO, ASC, CATIA ASC, PLY (ASCII), LAS (BINARY, pointDataRecordFormat: 2 & 3, v1.2-1.4), PTS, PCD (ASCII)
- *Raw point cloud is converted into custom binary, then can use viewer script to load it faster

### Mesh Converter
-  XYZ, XYZRGB, CGO, ASC, CATIA ASC, PLY (ASCII), LAS (BINARY, pointDataRecordFormat: 2 & 3, v1.2-1.4), PTS, PCD (ASCII)
- *Raw point cloud is split into multiple unity mesh assets

### Runtime Viewer (PC only)
- XYZ, XYZRGB, CGO, ASC, CATIA ASC, PLY (ASCII), PTS, PCD (ASCII)
- NOTE: LAS is not yet supported in runtime parser, i can add it if needed
<br><br><br>
## (WIP New Converter Supported Formats Table)

### Binary DX11 Converter
_Window/PointCloudTools/ConvertPointCloudToBinary(DX11)_
|Format|Version(s)|Extension(s)|Notes|Sample|Link|
|---|---|---|---|---|---|
|XYZ (Ascii)|-|XYZ|space separated values||[Link](https://abaqus-docs.mit.edu/2017/English/SIMACAECAERefMap/simacae-c-fldusingmappointxyz.htm)|
|XYZRGB (Ascii)|-|XYZRGB|space separated values||[Link](https://abaqus-docs.mit.edu/2017/English/SIMACAECAERefMap/simacae-c-fldusingmappointxyz.htm)|
|CGO (Ascii)|-|CGO|From Catia, space separated values, similar to PTS||[Link](http://paulbourke.net/dataformats/pts/)|
|ASC (Ascii)|-|ASC|From Catia, space separated values, similar to PTS||[Link](http://paulbourke.net/dataformats/pts/)|
|PLY (Ascii)|-|PLY|Has many variations||[Link](http://paulbourke.net/dataformats/ply/)|
|PTS (Ascii)|-|PTS|space separated values||[Link](http://paulbourke.net/dataformats/pts/)|
|PCD (Ascii)|-|PTS|space separated values||[Link](https://pointclouds.org/documentation/tutorials/pcd_file_format.html)|
|LAS (Binary)|v1.2 to 1.4|LAS|pointDataRecordFormats:2&3||[Link](https://en.wikipedia.org/wiki/LAS_file_format)|

### Mesh Converter
_Window/PointCloudTools/PointCloudToUnityMeshes_
|Format|Version(s)|Extension(s)|Notes|Sample|Link|
|---|---|---|---|---|---|
|XYZ (Ascii)|-|XYZ|space separated values||[Link](https://abaqus-docs.mit.edu/2017/English/SIMACAECAERefMap/simacae-c-fldusingmappointxyz.htm)|
|XYZRGB (Ascii)|-|XYZRGB|space separated values||[Link](https://abaqus-docs.mit.edu/2017/English/SIMACAECAERefMap/simacae-c-fldusingmappointxyz.htm)|
|CGO (Ascii)|-|CGO|From Catia, space separated values, similar to PTS||[Link](http://paulbourke.net/dataformats/pts/)|
|ASC (Ascii)|-|ASC|From Catia, space separated values, similar to PTS||[Link](http://paulbourke.net/dataformats/pts/)|
|PLY (Ascii)|-|PLY|Has many variations||[Link](http://paulbourke.net/dataformats/ply/)|
|PTS (Ascii)|-|PTS|space separated values||[Link](http://paulbourke.net/dataformats/pts/)|
|PCD (Ascii)|-|PTS|space separated values||[Link](https://pointclouds.org/documentation/tutorials/pcd_file_format.html)|
|LAS (Binary)|v1.2 to 1.4|LAS|pointDataRecordFormats:2&3||[Link](https://en.wikipedia.org/wiki/LAS_file_format)|

### Runtime Importer
|Format|Version(s)|Extension(s)|Notes|Sample|Link|
|---|---|---|---|---|---|
|XYZ (Ascii)|-|XYZ|space separated values||[Link](https://abaqus-docs.mit.edu/2017/English/SIMACAECAERefMap/simacae-c-fldusingmappointxyz.htm)|
|XYZRGB (Ascii)|-|XYZRGB|space separated values||[Link](https://abaqus-docs.mit.edu/2017/English/SIMACAECAERefMap/simacae-c-fldusingmappointxyz.htm)|
|CGO (Ascii)|-|CGO|From Catia, space separated values, similar to PTS||[Link](http://paulbourke.net/dataformats/pts/)|
|ASC (Ascii)|-|ASC|From Catia, space separated values, similar to PTS||[Link](http://paulbourke.net/dataformats/pts/)|
|PLY (Ascii)|-|PLY|Has many variations||[Link](http://paulbourke.net/dataformats/ply/)|
|PTS (Ascii)|-|PTS|space separated values||[Link](http://paulbourke.net/dataformats/pts/)|
|PCD (Ascii)|-|PTS|space separated values||[Link](https://pointclouds.org/documentation/tutorials/pcd_file_format.html)|
