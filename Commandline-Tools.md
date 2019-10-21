### Commandline Tools

[PlyConverter](https://www.dropbox.com/s/ntuytt9o3y6as35/PlyConverter11.zip?dl=0): Converts PLY files (ascii/binary) into *.ucpc format (v2)

    > plyconverter -input=yourfile.ply
converts file to v2 and saves into same folder as input file (with *.ucpc extension)

    > plyconverter -input=yourfile.ply -output=c:/data/myfolder/
converts, and outputs into that folder (with same filename.ucpc extension)

    > plyconverter -input=yourfile.ply -scale=0.1 -limit=10000
converts, scales, and reads only first 10000 points (good for testing if scale is correct)

    > plyconverter -input=yourfile.ply -flip=yz
converts, flips y & z values

    > plyconverter -input=yourfile.ply -flip=yz -offset=auto
converts, flips y & z values, and autooffsets near 0,0,0 (same way like the binary converter does)

![image](https://user-images.githubusercontent.com/5438317/67150908-714f9c80-f2c6-11e9-9621-2f27b7ffd339.png)





---
This Application uses 3rd party libraries:

> VTK
>  Program:   Visualization Toolkit
>   Module:    Copyright.txt

> Copyright (c) 1993-2015 Ken Martin, Will Schroeder, Bill Lorensen
> All rights reserved.

> Redistribution and use in source and binary forms, with or without
> modification, are permitted provided that the following conditions are met:

>  * Redistributions of source code must retain the above copyright notice,
>    this list of conditions and the following disclaimer.

>  * Redistributions in binary form must reproduce the above copyright notice,
>    this list of conditions and the following disclaimer in the documentation
>    and/or other materials provided with the distribution.

>  * Neither name of Ken Martin, Will Schroeder, or Bill Lorensen nor the names
>    of any contributors may be used to endorse or promote products derived
>    from this software without specific prior written permission.

> THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS ``AS IS''
> AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
> IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
> ARE DISCLAIMED. IN NO EVENT SHALL THE AUTHORS OR CONTRIBUTORS BE LIABLE FOR
> ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
> DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
> SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
> CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
> OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
> OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.