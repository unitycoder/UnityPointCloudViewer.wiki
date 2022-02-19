### Binary DX11 Converter
Used inside Unity Editor, from menu _Window/PointCloudTools/ConvertPointCloudToBinary(DX11)_
|Format|Version(s)|Extension(s)|Notes|Sample|Specs|
|---|---|---|---|---|---|
|XYZ (Ascii)|-|XYZ|space separated values||[Link](https://abaqus-docs.mit.edu/2017/English/SIMACAECAERefMap/simacae-c-fldusingmappointxyz.htm)|
|XYZRGB (Ascii)|-|XYZRGB|space separated values||[Link](https://abaqus-docs.mit.edu/2017/English/SIMACAECAERefMap/simacae-c-fldusingmappointxyz.htm)|
|CGO (Ascii)|-|CGO|From Catia, space separated values, similar to PTS||[Link](http://paulbourke.net/dataformats/pts/)|
|ASC (Ascii)|-|ASC|From Catia, space separated values, similar to PTS||[Link](http://paulbourke.net/dataformats/pts/)|
|PLY (Ascii)|-|PLY|Has many variations||[Link](http://paulbourke.net/dataformats/ply/)|
|PTS (Ascii)|-|PTS|space separated values||[Link](http://paulbourke.net/dataformats/pts/)|
|PCD (Ascii)|v0.7|PCD|space separated values||[Link](https://pointclouds.org/documentation/tutorials/pcd_file_format.html)|
|LAS (Binary)|v1.2 to 1.4|LAS|pointDataRecordFormats:2&3||[Link](https://en.wikipedia.org/wiki/LAS_file_format)|

### Mesh Converter
Used inside Unity Editor to create point meshes (no mesh reconstruction) from menu _Window/PointCloudTools/PointCloudToUnityMeshes_
|Format|Version(s)|Extension(s)|Notes|Sample|Specs|
|---|---|---|---|---|---|
|XYZ (Ascii)|-|XYZ|space separated values||[Link](https://abaqus-docs.mit.edu/2017/English/SIMACAECAERefMap/simacae-c-fldusingmappointxyz.htm)|
|XYZRGB (Ascii)|-|XYZRGB|space separated values||[Link](https://abaqus-docs.mit.edu/2017/English/SIMACAECAERefMap/simacae-c-fldusingmappointxyz.htm)|
|CGO (Ascii)|-|CGO|From Catia, space separated values, similar to PTS||[Link](http://paulbourke.net/dataformats/pts/)|
|ASC (Ascii)|-|ASC|From Catia, space separated values, similar to PTS||[Link](http://paulbourke.net/dataformats/pts/)|
|PLY (Ascii)|-|PLY|Has many variations||[Link](http://paulbourke.net/dataformats/ply/)|
|PTS (Ascii)|-|PTS|space separated values||[Link](http://paulbourke.net/dataformats/pts/)|
|PCD (Ascii)|-|PCD|space separated values||[Link](https://pointclouds.org/documentation/tutorials/pcd_file_format.html)|
|LAS|v1.2 to 1.4|LAS|pointDataRecordFormats:2&3||[Link](https://en.wikipedia.org/wiki/LAS_file_format)|

### Runtime Importer
For importing raw point clouds at runtime (note: Parsing is slower than converting them inside editor first)
|Format|Version(s)|Extension(s)|Notes|Sample|Specs|
|---|---|---|---|---|---|
|XYZ (Ascii)|-|XYZ|space separated values||[Link](https://abaqus-docs.mit.edu/2017/English/SIMACAECAERefMap/simacae-c-fldusingmappointxyz.htm)|
|XYZRGB (Ascii)|-|XYZRGB|space separated values||[Link](https://abaqus-docs.mit.edu/2017/English/SIMACAECAERefMap/simacae-c-fldusingmappointxyz.htm)|
|CGO (Ascii)|-|CGO|From Catia, space separated values, similar to PTS||[Link](http://paulbourke.net/dataformats/pts/)|
|ASC (Ascii)|-|ASC|From Catia, space separated values, similar to PTS||[Link](http://paulbourke.net/dataformats/pts/)|
|PLY (Ascii)|-|PLY|Has many variations||[Link](http://paulbourke.net/dataformats/ply/)|
|PTS (Ascii)|-|PTS|space separated values||[Link](http://paulbourke.net/dataformats/pts/)|
|PCD (Ascii)|-|PCD|space separated values||[Link](https://pointclouds.org/documentation/tutorials/pcd_file_format.html)|
|LAS/LAZ|?|LAS/LAZ|Works only using this script to run standalone converter in the background [Link](https://github.com/unitycoder/UnityPointCloudViewer/blob/master/Extras/Scripts/RuntimeLASConvert.cs)||[Link](https://pointclouds.org/documentation/tutorials/pcd_file_format.html)|

### Standalone Converter
External tool ([download page](https://github.com/unitycoder/UnityPointCloudViewer/wiki/Commandline-Tools)) ([sources](https://github.com/unitycoder/PointCloudConverter))<br>
Outputs .UCPC (V2) and .PCROOT (V3) formats for the PointCloudViewer
|Format|Version(s)|Extension(s)|Notes|Sample|Specs|
|---|---|---|---|---|---|
|LAS/LAZ|?|LAS/LAZ|||[Link](https://en.wikipedia.org/wiki/LAS_file_format)|
