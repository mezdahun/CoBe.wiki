Note that this protocol is created for the current prototype version of CoBe located in TU MAR. Some place-specific information might change over time if CoBe is relocated.

# Turning ON the Hardware stack
1. Turn on the projectors (preferably with a remote control so they don't move). Note, that moving the projectors will require a recalibration in Resolume.
2. Turn on the power cord of the nVidia boards and be sure that they turned on properly by checking the green LED lights on them. If the nVidia boards does not wake up after turning on the power cord manually unplug and replug the barrel jack of the board.
3. Turn on the master PC and log in to your workspace
4. Plug in the LAN cable to the main router (kept unplugged when unattended for safety reasons)

# Starting UP the Software stack
1. Open PyCharm or similar and open the CoBe project folder
2. Be sure that the network settings in `cobe.settings.network` is correct, i.e. the local IP address of the nvidia boards match with those from the router network map. This is crucial, as master will try to reach the nanos via these addresses. *DEBUG:* If master can not reach one or more of the eyes, that can mean, that (1) the eyes are not properly turned on, or (2) the IP addresses are not correct. To fix (1) unplug and replug the power jack of the nano manually and (2) check and change the IP adress of the nanos in your router's home page (network map). If the addresses are different, change them to the correct ones and commit/push to git.
3. On master open a terminal in which cobe is installed via `cd <install_dir_of_cobe> && pip install -e .[cobe-master]`.
4. After installing the python package (cobe-master version) with the previous command all entry-points (command line commands) will be available for you. These always start with `cobe-`. The second word is the submodule you would like to operate, i.e. `master-`, `rendering-` and `pmodule-`. The third term is the command you would like to carry out. For a list of all commmands check `entrypoints` in `setup.py`.
5. Let's start with establishing an SSH connection with the eyes and starting a Pyro5 server on them. From master type `cobe-master-start-eyeserver`. After starting the servers on all nvidia boards (that allows us to get inference data to master) this command will hang until you don't stop the servers on the nVidia boards by pressing any key. Use a different terminal for further commands.
6. Now that the eyes are reachable from master go to a different terminal and start the simulation docker container with the command `cobe-pmodule-start-docker`. You will see the docker container being created which results in json file generation in a dedicated folder given in `cobe.settings.pmodule`. **Note:** The docker container should not run alone indefinitely as nothing consumes the generated json files if the rendering/Unity module is not started.
7. Start the rendering stack by running `cobe-rendering-startup`. A Unity and separate Resolume window will pop up and you will see a swarm of fish swimming around in the former one.
8. Calibrate the nVidia boards by running `cobe-master-calibrate`. The interactive calibration process will show you how many of the ARUCO codes are recognized and how good the resulting extrapolation map is. The desired calibration score is >0.95 (but ideally 1.0). Further manual calibration steps (such as setting the zoom and crop of the cameras you will find in the Calibration page)
9. Start the interactive loop by running `cobe-master-start`. First you will be prompted if you want to calibrate the cameras, depending how long you haven't calibrated them you can skip this step by reloading previous calibration maps. The loop will start afterwards and you will start getting back inference results from the nVidia boards. Master will map these to the simulation space and generate json input files (with predator coordinates) to the pmodule. The resulting output json files are consumed by Unity and visualized then remapped to the projectors via Resolume.

# Shutting DOWN the software stack
1. You can stop the main loop by pressing `ESC` long in the terminal (Or using Ctrl+C alternatively).
2. Stop the pmodule using `cobe-pmodule-stop-docker`
3. Stop the rendering stack by using `cobe-rendering-shutdown` or by manually closing the Resolume and Unity windows
4. Shutdown Pyro5 servers on eyes by navigating to the terminal window where they were started from and pressing any key. You will be prompted at the end if you want to shutdown the nVidia boards as well. If you don't want to use the system again shortly turn them off by typing `y`and pressing enter.

# Turning OFF Hardware stack
1. Turn off the master computer
2. Turn off the projectors
3. Turn off the power cord of the nVidia boards
4. Unplug the main LAN cable of the dedicated router
5. Don't forget to close all windows and lock all doors when you leave
 
