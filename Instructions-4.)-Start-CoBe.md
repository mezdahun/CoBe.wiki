After the initial steps (Instructions 1.-3.) you can start the whole system.

# Starting CoBe
1.  Start the docker container with the simulation by opening a terminal and using the command `cobe-pmodule-start`. If you need to change the settings of the simulation stop the pmodule, using `cobe-pmodule-stop`, apply your changes in the parameters in `cobe.settings.pmodule` and restart the docker container with `cobe-pmodule-start`.
2.  Start CoBe:
    1. Start with single eye:
        1. To start the system using only a single eye use the command `cobe-master-start --eye_id=<ID of eye to start as in settings>`
        2. This will start Unity/Resolume and prompt you if you want to use a previously found calibration file for the camera. choose "y" to proceed or "n" if you want to recalibrate the camera. (Note: The prompt can be hidden behind teh Resolume messages, if this happens the command will hang until you don't choose an option.)
        3. After start you will see a health check log providing you the framerate of the camera in every 20 frames.
        4. By default the camera will detect feet, you can switch between these by presing the UP arrow until you see the log message saying that the detection target has changed.
        5. Stop the process by pressing `ENTER` while the focus is in the terminal.
    2. Start CoBe with multiple eyes parallely:
        1. To start the system with multiple active eyes use the command `cobe-master-start-multieye`
        2. Interactive calibration and changing the detection target is not possible in this case
        3. You will see logs from both eyes simultaneously
        4. Quit by pressing `ENTER` while the focus is in the terminal.
    3. Start CoBe with multiple eyes an Kalman-filter on top:
        1. To start the system with multiple active eyes and kalman-filter use the command `cobe-master-start-multieye-kalman`
        2. Interactive calibration and changing the detection target is not possible in this case
        3. You will see logs from both eyes simultaneously
        4. Quit by pressing `ENTER` while the focus is in the terminal.



