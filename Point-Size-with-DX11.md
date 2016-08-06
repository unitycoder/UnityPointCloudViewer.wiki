To use pointsize with DX11 mode, you need to use DX11 billboard shader:

Here is image with default point mesh shader (only works in DX9 mode)
![pointcloudmesh1](https://cloud.githubusercontent.com/assets/5438317/15447556/a2318950-1f78-11e6-8477-c0e51ffb5740.jpg)

And here with DX11 shader (supports "size" by billboarding each point)
![pointclouddx11](https://cloud.githubusercontent.com/assets/5438317/15447555/a1e0a27e-1f78-11e6-96e4-c65c39b02a08.jpg)

### Where to get those DX11 Quad/Tri shaders?
DX11 point size shaders can be currently accessed through PointCloudTools/Materials/Shaders/Extras/<br>
Clicking the link inside that folders open page where you can download the shaders (save them to your project and assign into DX11 viewer material)
