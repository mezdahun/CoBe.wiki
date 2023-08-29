# Introduction
The main goal during calibration is to "tell" the master PC for each eye and each pixel of an image collected from the cameras, where this pixel belongs to in the simulation space. For this purpose we first project ARCO codes on the arena encoding the x and y coordinates of their centroids in the the simulation space. Then we take a picture of these codes with each camera. On the master PC then we collect these images and try to read out the ARUCO codes to see where they are located on the images. Then we extrapolate an x-y grid so that when we have a detection in the camera space (n the camera image) we know where in the simulation space this should be mapped.

# Camera calibration
I assume you have followed the previous instructions, all eyes are on and recahable, their crop and zoom are set properly.
1. Turn on the projectors if not yet turned on and make the room as dark as possible
2. On the master pc open a terminal and use the command `cobe-master-calibrate`. This will go through all the eyes and interactively calibrate them.
3. If previous calibration maps are found for an eye you can reload them after the prompt by choosing "y". Continue the calibration process by selecting "n".
4. If not yet open, Unity and Resolume will open now and a calibration image with ARUCO ocdes will be pushed to the rendering stack. At this point you have to see the codes projected correctly on the floor.
5. The calibrator will take an image from the camera, detect aruco codes, extrapolate the x-y grid and show the results in a new window. It will also report a clibration score, i.e. what proportion of expected codes have been found. 0.5 means, half of the codes could be found on the image. The larger the number the better the calibration result is. Choose "r" until the calibration is sufficient, then choose "ENTER" to proceed.
6. This will be repeated for all eyes. and the final calibration maps will be saved.
7. If you want to only calibrate a single camera you can pass the ID of the eye to the calibrator when started such as `cobe-master-calibrate --eye_id=0`