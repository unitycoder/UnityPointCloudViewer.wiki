New:
- V1.8+ and later versions, there is example scene included to load multiple clouds : PointCloud-LoadMultipleClouds.scene


**Old instructions to manually load multiple clouds**
- Open BinaryViewerDX11.scene
- Select "@BinaryViewer" gameobject from hierarchy
- Duplicate it (ctrl+D)
- Select the duplicated gameobject "@BinaryViewer (1)"
- Set different point cloud file (filename in inspector)
- Click CloudMaterial (and select it from Project window) *For example "PointCloudColorsDX11"
- Duplicate the material file in project window (ctrl+D)
- Assign the duplicated material into the duplicated gameobject "@BinaryViewer (1)" (so each viewer uses different material)
- Hit play to test

![Multiple Point Clouds with DX11 viewer](https://cloud.githubusercontent.com/assets/5438317/16356034/1d5cd0e0-3afd-11e6-8d0e-a09ce2717b5c.jpg)