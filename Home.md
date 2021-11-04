Welcome to the THE-CROSS wiki!
==============================

What is THE-CROSS?
------------------------------
The THE-CROSS project is a **SMART TRAFFIC CONTROL SYSTEM** for the socially disadvantaged and emergency vehicles.

### Two main purposes of THE-CROSS

1) when there is a pedestrian on the crosswalk with little time left for the pedestrian signal,   
    Delay pedestrian signals so that pedestrians can pass safely.   

2) if the ambulance is moving in the direction of the traffic light on the road with the vehicle signal just around the corner,   
    the vehicle signal is delayed until the ambulance passes by the traffic light.

Feature List
------------------------------
<img src="https://github.com/noodles8436/THE-CROSS/blob/main/README_PHOTO/wiki_structure_photo.png" width="900"/>

  - Client
    - `Client.py` : Used to run client programs ( = main.py )
    - 'main.py' : The core of the client program.
    - `Camera.py` : used to receive real-time camera input.
    - `DetectorConnector.py` : implemented a client socket for communicating with a server.
    - `FileManager.py` : for storing and importing program setting values.
    - `ImageUtils.py` : implemented Useful tools related to images
    - `SirenDetector.py` : implemented siren sound detection.
  
  - Server
      - `Server.py` :  used to start the server.
      - `DetectorServer.py` : implemented a server for communicating with a client.
      - `ImageDetector.py` : implemented the use of two object detection models.

  - Unit Test
      - `test.py` : for the Unit Test

    ### For more information, please read the [API document.](https://noodles8436.github.io/THE-CROSS/)

Future Work
------------------------------
