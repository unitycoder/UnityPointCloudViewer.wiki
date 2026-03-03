In **version 3.00** and later, URP and HDRP rendering is included with the plugin.
Check **PointCloudTools/SRP/** folder for the SRP assets.

For earlier versions, use these:
- URP https://github.com/unitycoder/UnityPointCloudViewer/issues/126
- HDRP https://github.com/unitycoder/UnityPointCloudViewer/issues/105

In some sample scenes, standard materials are used for boxes/spheres, you need to convert them into URP/HDRP materials.
You can use Unitys own  **Windows > Rendering > Material Converter**
or my custom script to only convert standard materials inside PointCloudConverter/ folder:
**Window/PointCloudTools/Convert Materials to HDRP** and **Window/PointCloudTools/Convert Materials to URP**

## Setup for URP and TilesViewerV3
- Install URP
- Enable URP in Project Settings/Graphics/, assign "URP Asset" to SRP pipeline setting field *Or you can use your own URP rendering asset too..
- You only need to do next steps, IF you want to use VR or you have WorldSpaceCanvas in the scene (or other rendering issue with URP)
- Open V3 sample scene: Assets\PointCloudTools\Demos\PointCloudViewer\Scenes\PointCloud-TilesViewerV3.unity
- From inspector Enable SRP: [x] Use URP Custom Pass
- Select **PointCloudTools/SRP/URP Asset_Renderer** (or assign to your own urp rendering asset)
- Click Add Renderer Feature
- Select PointCloudCustomPassURP from the dropdown
- Disable Compatibility Mode from Project/Graphics settings (for URP)
- Press Play!
- *If you want to use older V2 viewer, need to modify PointCloudCustomPassURP.cs (if currently finds PointCloudViewerTilesDX11.RegisteredViewers)
<br>*tested on 2021.3.19f1 (regular URP) & 6000.0.32f1 (uses RenderGraph)

### URP Images
- ![image](https://github.com/user-attachments/assets/821cddc6-ff3d-4b5a-a143-3121af9f9c00)


## Setup for HDRP
- Install HDRP
- Enable HDRP in Project Settings/Graphics/, assign "HDRenderPipelineAsset" to SRP pipeline setting field
- Open V3 sample scene: Assets\PointCloudTools\Demos\PointCloudViewer\Scenes\PointCloud-TilesViewerV3.unity
- From inspector Enable SRP: [x] Use HDRP Custom Pass
- Select MainCamera
- Add "CustomPassVolume" component
- In custom volume, Press + and add "PointCloudCustomPassHDRPV3" (this is for V3 viewer)
- Press + to Add Viewers and assign "@TilesViewer V3" to that field (you can assign multiple viewers here)
- Press Play!

### HDRP Images
- ![image](https://github.com/user-attachments/assets/2a664070-69e7-449a-8213-01cf6d32b0b4)


### Troubleshooting SRP's
- Cannot see Measuring line?
- Toggle Use LineRenderer in GLDebug (in MainCamera)
- ![image](https://github.com/user-attachments/assets/b862d19e-f078-41de-afa6-d5ad51854bf6)

- Error spam like:
```Script attached to 'DefaultLookDevProfile' in scene '' is missing or no valid script is attached. UnityEngine.GUIUtility:ProcessEvent (int,intptr,bool&)```
- Delete those HDRP resource files if you dont use HDRP
