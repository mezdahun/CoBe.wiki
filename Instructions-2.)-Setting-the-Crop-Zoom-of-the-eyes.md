According to the placement of the eyes and the used camera modules, they "see" a much larger area than the arena. For the object detectors we have to define the area of the camera streams that contain the arena so that they can be zoomed/cropped during object detection. To set the crop/zoom of the cameras (after replacing them) follow the following steps:

# Check the current field of view and Crop/Zoom
1. Be sure that all eyes are on, reachable and have eyeservers started.
2. On the master PC open a new terminal and use the command: `cobe-master-check-crop-zoom --eye_id=<ID of eye as in network.settings>`. 
3. If the eye is not reachable you will get a message accordingly.
4. If the eye is reachable the crop/zoom checker tool will start. You can check the field of view by pressing `SPACE` and see the collected image from the eye in `cobe/data/calibration_images` or pressing the `DOWN` arrow to open the current field of view in a new window.
5. If the arena is placed correctly in the square image (the whole arena is visible) you can proceed to camera calibration. If not, follow the following guide to set the crop/zoom of the camera.

# Set the Crop/zoom of the camera
1. Go to `cobe.setting.eye_dicts.json` and find the dictionary of the eye you want to set the crop/zoom for.
2. Set the following parameters for all cameras you want to set the crop/zoom for:
```json     
"start_x": 0,
"start_y": 0,
"crop_width": 5000,
"crop_height": 5000
```
3. Go to `settings.vision.py` and set the following parameters
```python3
display_width = os.getenv("DISPLAY_WIDTH", 3264)
display_height = os.getenv("DISPLAY_HEIGHT", 2464)
```
4. Commit and push the changes of `settings.vision.py` and `cobe.setting.eye_dicts.json`
5. Restart the eyeserver on the nano (if eyeserver already running, first press enter, then choose "n" when asked to restart the nano, then from master pc use `cobe-master-start-eyeserver`). This will automatically update the camera parameters of the nano, and you will see it's whole raw field of view.
6. On master pc use `cobe-master-check-crop-zoom --eye_id=<ID of eye as in network.settings>`. When started press the `DOWN` arrow. A matplotlib window will pop up showing the field of view of the eye. Click with the left mouse button to start drwaing the field of interest, hold down the button and define the final arena. You will be prompted if you accept the drawn arena. If not, choose "n" and redrwa the arena of interest. if yes choose "y" so that the tool updates the camera parameters automatically accordingly.
7. Repeat 6. on as many cameras as you want, observe the changing settings in `cobe.setting.eye_dicts.json`.
8. Once done for each camera, go to `settings.vision.py` and set the following parameters
```python3
display_width = os.getenv("DISPLAY_WIDTH", 416)
display_height = os.getenv("DISPLAY_HEIGHT", 416)
```
9. Commit and push the changes of `settings.vision.py` and `cobe.setting.eye_dicts.json`
10. Restart eyeservers on the nanos as in 5.
11. Check the new field of views as in the previous step-by-step list on this page