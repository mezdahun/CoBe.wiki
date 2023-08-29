In order to get detections from the nVidia boards they 
1.  Need to be physically turned on (on ORIN nanos you will hear the fans from nearby)
2.  Need to be connected to the local network via LAN cable
3.  Need to be added in the `cobe-settings-eye_dicts.json` file with a unique name/id and a correct local IP address.
4.  A Pyro5 eye-server has to started on them so that they accept commands from the master PC and can send back detections

# 1.) Turning on the eyes
Turn off and on the power cord to which the nanos are connected. When the nano is turned on properly (and has a fan, e.g. for newer ORIN boards) you will hear the fan from nearby. After waiting ca. 30 seconds you will see a blinking green line around the LAN cable port. Be sure that all nVidia boards are turned on.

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