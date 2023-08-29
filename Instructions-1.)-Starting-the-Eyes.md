In order to get detections from the nVidia boards they 
1.  Need to be physically turned on (on ORIN nanos you will hear the fans from nearby)
2.  Need to be connected to the local network via LAN cable
3.  Need to be added in the `cobe-settings-eye_dicts.json` file with a unique name/id and a correct local IP address.
4.  A Pyro5 eye-server has to started on them so that they accept commands from the master PC and can send back detections

# 1.) Turning on the eyes
Turn off and on the power cord to which the nanos are connected. The power cord should be turned off long enough so that the power supply the nanos are connected with to the power cord turns off as well (green light goes off slowly). Otherwise the nano will not recognize the reset and will not turn on automatically when replugged. When the nano is turned on properly (and has a fan, e.g. for newer ORIN boards) you will hear the fan from nearby. After waiting ca. 30 seconds you will see a blinking green line around the LAN cable port. Be sure that all nVidia boards are turned on.

# 2.) nVidia boards on the network
nVidia boards should be connected with a LAN cable to the same local router as the master PC is connected. The nVidia boards need access to the internet when they download the object detection model weights from roboflow.

# 3.) Adding eyes to cobe.settings
The master node will automatically search for eyeservers added to `cobe-settings-eye_dicts.json`.
An example node is as follows:

```json
    "eye_1": {
        "expected_id": 1,
        "host": "192.168.0.101",
        "port": "1234",
        "uri": "PYRO:",
        "name": "cobe.eye",
        "fisheye_calibration_map": "map_eye_1.npz",
        "start_x": 942,
        "start_y": 587,
        "crop_width": 1171,
        "crop_height": 1171
    }
```

It is important that the `host` of the eye matches the local IP of the nVidia board. You can check this by e.g. going to your router's homepage (in the current setup that is http://tplinkwifi.net or http://192.168.0.1/ or http://192.168.1.1/) and check the connected client hosts under "Clients". You will also need to have a unique ID for the eye (in the example this is 1) and the name of the eye should be `eye_` followed by the ID of the eye. Other parameters shall be left as is. Calibration parameters such as `start_x`, `start_y`, `crop_width` and `crop_height` will be set during camera calibration later.

# 4.) Starting the Pyro5 servers on the eyes
Once you are sure steps 1.-3. are all done for each connected eye, you can move to the master pc and open a terminal. (I recommend opening pycharm, open the project CoBe and open a terminal there. Here CoBe is already installed). In the terminal type `cobe-master-start-eyeserver`. Provide the master password for the nanos and proceed. If any of the nanos are turned off or not reachable, the command will hang for a while and give you a log message about the nano not being available. Then it will ask you if you still want to proceed and try to startup the eyeserver on other eyes. If all eyes are reachable, the server is started on each of them, and the code will be updated on them. The terminal will then hang indefinitely while the servers are up and will wait you to stop them by pressing any button. After stopping the servers (after end of session or during calibration process) you will be also prompted if you want to turn off the nanos. Only turn them off if you finished for the day. You can also start the server on only a single selected eye by providing the ID of the eye for the command, e.g. `cobe-master-start-eyeserver --eye_id=0`. If the eye-server is already running on the eye when starting up, cobe will ask you if you want to restart the eyeserver on the eye.
