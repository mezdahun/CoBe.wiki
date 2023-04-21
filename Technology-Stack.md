# Hardware

# Software
Our software stack has 4 main components:
1.  **The Eyes:** are functional modules that detect desired objects in the arena. They consist of an nVidia Jetson Nano Board with camera modules, connected to the local network. Their software stack is as follows:
  a.  **docker**: A background object detector server is running as a docker container (from roboflow)
  b.  **python3.6**: The rest of the software is written in python3.6. Our custom CoBeEye class holds every functional method that is necessery to carry out inference on the nanos and return the detection boxes to a master node. This class is partially exposed to the local network via Pyro5. Methods of the eyes are called from the master node when necessary (e.g. get a single inference or get a claibration frame) via Pyro5.
2.  **The Master Node:** The master node is responsible to realize the main action loop and by that the main functionality of CoBe. That is, it has to get detections from the eye nodes, remap these to a simulation coordinate system, and pass the nodes to a central simulation engine (PModule, see below) to calculate the next agent coordinates in the simulation space. These are then passed to the projection stack (See below) via Unity to visualize the simualation space.
3.  **The PModule:** is the central simulation server of CoBe. Currently it is a simple executable that can consume some parameters and can return agent coordinates accordingly.
4.  **The projection stack:** consists of a Unity and a Resolume module to animate, render and project the simulation space on the floor via the interconnected projector.

The map of the final architecture is as follows:
![CoBe_tech_stack drawio](https://user-images.githubusercontent.com/38374698/233620419-a8863cd0-b56a-4736-9964-2fe17ce8f5a5.png)