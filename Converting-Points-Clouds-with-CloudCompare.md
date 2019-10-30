- Open your point cloud file with CloudCompare
- Select it from the DB Tree list (list of loaded point clouds)
- Click Save icon (or from menu File/Save)
- Select one of the Unity PointCloud plugin supported formats https://github.com/unitycoder/UnityPointCloudViewer/wiki/Import-Formats

### Export Settings for Ascii
- You can adjust coordinates precision
- Scalar precision: not used by the plugin
- Separator: Space
- Order: [ASC] point, color, SF(s), normal
- Don't enable the rest: [ ] Columns title, [ ] Number of points, [ ]  Save colors as float values
- ![image](https://user-images.githubusercontent.com/5438317/37086269-1d6c9a16-2232-11e8-8677-e27e39317d4d.png)
- Optionally you can save as filename.cgo and enable [x] Number of points, to make conversion faster (no need to calculate points first)

### Export Settings for .PTS
- For .pts files need to enable that: [x] number of points (separate line)
- ![image](https://user-images.githubusercontent.com/5438317/67884775-0f592780-fb4f-11e9-94e0-bc2bf8b7bb35.png)


### Export Settings for .LAS
- Can use original resolution (haven't tested other options)
- ![image](https://user-images.githubusercontent.com/5438317/37086934-d547d014-2233-11e8-9a9e-b9cb241846b5.png)

### Export Settings for PLY Mesh
- Select ASCII format
- ![image](https://user-images.githubusercontent.com/5438317/37087010-04e73562-2234-11e8-9fb5-965710ec6c6a.png)
