Test this feature with the example scene: PointCloud-DynamicResolution.scene

### Settings
![image](https://user-images.githubusercontent.com/5438317/66407720-6196a500-e9f6-11e9-9327-fd243dad8869.png)
- Viewer: PointCloudViewer reference (which cloud is getting adjusted)
- Adjust Speed: Visible point count gets decreased by this amount*total_points (this will change later to something more understandable)
- Decrease (key) : Hold this key to reduce points
- Increase (key) : Hold this key to add points
- [ ] Adjust point size : Adjust point sizes (when you decrease amount, points get larger)
- MinSize : Minimum point size
- MaxSize : Maximum point size
- [ ] Use initial size as min : Takes current pointsize from pointcloudviewer material
- [ ] Show Debug : Prints extra info into console