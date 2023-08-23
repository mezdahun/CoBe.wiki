# Software/Technology Stack
Our software stack has 4 main components:
1.  The Eyes: are functional modules that detect desired objects in the arena. They consist of an nVidia Jetson Nano Board with camera modules, connected to the local network. Their software stack is as follows:
    * docker: A background object detector server is running as a docker container (from roboflow)
    * python3.6: The rest of the software is written in python3.6. Our custom CoBeEye class holds every functional method that is necessery to carry out inference on the nanos and return the detection boxes to a master node. This class is partially exposed to the local network via Pyro5. Methods of the eyes are called from the master node when necessary (e.g. get a single inference or get a claibration frame) via Pyro5.
2.  The Master Node: The master node is responsible to realize the main action loop and by that the main functionality of CoBe. That is, it has to get detections from the eye nodes, remap these to a simulation coordinate system, and pass the nodes to a central simulation engine (PModule, see below) to calculate the next agent coordinates in the simulation space. These are then passed to the projection stack (See below) via Unity to visualize the simualation space.
3.  The PModule: is the central simulation server of CoBe. Currently it is a simple executable that can consume some parameters and can return agent coordinates accordingly.
4.  The projection stack: consists of a Unity and a Resolume module to animate, render and project the simulation space on the floor via the interconnected projector.

The map of the final architecture is as follows:
![CoBe_tech_stack drawio](https://user-images.githubusercontent.com/38374698/233620419-a8863cd0-b56a-4736-9964-2fe17ce8f5a5.png)

# Hardware
1. Eyes are implemented on nVidia boards. Dependning on the desired latency it can be a jetson nano or the newer orin nano (not yet implemented). Depending on the type of the developer board, the package contains different board-specific vision submodules as roboflow server versions must also match.
2. The master node is a PC with (specs of PC) handling 2-4 projectors mapped by Resolume. The simulation runs separately on this computer in a docker container and the results (fish positions) are visualized and boosted (by overlaying moving microswarms) by a custom-written Unity module. Connection to the eyes (nVidia boards) are established via the local network through Pyro5. 
3. List of all Hardware elements are:
    * nVidia Boards, cases, cooling systems, camera modules, cables
    * physical scaffolding designed by TUBS holding all structural elements
    * master PC
    * network elements, router, LAN cables, etc.
    * projectors (2-4 pcs)

# Jetson/Orin Nanos and Roboflow
Object detection runs in dedicated docker containers provided by roboflow on either Jetson Nanos (4GB version) or the newer Orin Nanos (8GB version). Although most of the code are similar on these and they don't require many changes, there are some curcial differences.
1. Roboflow uses different containers. These are handled in CoBe via the `settings.vision.eye_version` parameter that can be either "ORIN" or "JETSON" and accordingly CoBe will pull and run the appropriate docker container on the eyes. Note that with the jetson-specific (older) container you can only carry out inference on ROBOFLOW V2.0 models while the newer one allows you to train and use ROBOFLOW V3.0 models too.
2. The docker containers use different backends. On the Orin boards they use TRT backend, which means that upon first inference the model needs to be built on the board that can take up to 12 minutes. Because of this, the container (and the mdoel inside) needs to be initialized before normal usage, otherwise it will block you for this amount of time during the demonstration.
3. On Orin boards installing the roboflow python package (`pip install roboflow`) will give you version mismatch errors first. The solution is to manually install the required versions of python packages via pip before proceeding to install roboflow.
4. OpenCV-python: installing the roboflow package installs `opencv-python` and `opencv-python-headless` from pip as prerequisites. These on the other hand do not support gstreamer pipelines and opencv comes already ready-built with the orin boards via JetPack. So we need to uninstall these newly installed versions by `pip uninstall opencv-python opencv-python-headless`.