### Instructions

### Using BinaryConverter to create V3 tiles
- Open converter at Window/PointCloudTools/PointCloudToBinary(DX11)
- Assign your pointcloud file (NOTE: LAS and BREKEL are not supported)
- Enable [x] Use V3 .pcroot format
- Set cell minimum pointcount (if cell tile has less points, it will be completely removed. Good for removing stray points)
- Set cell grid size (your cloud will be split into tiles of this size)
- Click convert and give the output folder in the safe dialog
- From console output you can see the root file location
- ![image](https://user-images.githubusercontent.com/5438317/68071228-2bdca600-fd81-11e9-98da-1a544560e5ce.png)

### Viewer
- To view cloud, use that in your PointCloudViewerDX11: 
- ![image](https://user-images.githubusercontent.com/5438317/68071481-74955e80-fd83-11e9-94c3-3351f5ef9254.png)
- (if your output folder is inside StreamingAssets/ you dont need to use full path)
- Adjust these settings to get more optized view
- StartDist = Tiles that are below this distance, will be drawn with all the points
- EndDist = Tiles that are outside this distance, will be culled (hidden)
- Any tiles between those distance will be linearly optimized (so at halfway distance, it would display 50% of the points)
- LOD Steps = how smoothly the point decrease will happen (100 is usually a good value)
- ![image](https://user-images.githubusercontent.com/5438317/68071714-a8718380-fd85-11e9-8310-d4b8400f5d42.png)

### API
PointCloudViewerTilesDX11:
- GetBounds() : returns whole cloud bounds

### Converter Window
![image](https://user-images.githubusercontent.com/5438317/68071112-ca680780-fd7f-11e9-851f-028714a9dde7.png)
