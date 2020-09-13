### Run 'CLOiSim'

Set environment path like below.

> *export CLOISIM_MODEL_PATH="/home/Unity/cloisim/sample-resources/models"*          
> *export CLOISIM_WORLD_PATH="/home/Unity/cloisim/sample-resources/worlds"*

* ***./CLOiSim.x86_64 -worldFile cloisim.world***

or you can execute '***./run.sh***' script in release [binary](https://github.com/lge-ros2/multi-robot-simulator/releases) version.

* ***./run.sh cloisim.world***


### After run 'CLOiSim'

  * *'[simdevice](https://github.com/lge-ros2/sim-device)' ros2 packages for transporting sensor data are required.*
  
  * *Run bringup node in '[simdevice](https://github.com/lge-ros2/sim-device)' ros2 packages*

  * *And have fun!!!*

### Simulation Manipulation

#### General
Ctrl + R : Reset simulation
Ctrl + Shift + R : simulation Full reset like restart

#### Object spawning 

Choose one of model on the top of screen.[Box], [Cylinder], [Sphere]

Pressing 'Left-Ctrl' Key,
- Spawning:
  - (+) Click the left mouse button on the pointer
- Remove:
  - (+) Click the right mouse button on the object already spawned

#### Object Control

After select object you want,
- T : Translation
  - (+) Shift : Snapping
- R : Rotation
  - (+) Shift : Snapping
- Y : Translation + Rotation
  - (+) Shift : Snapping
- X : Change manipulation space

#### Camera Following mode

Choose one object from the list on the bottom right corner.

if you want cancel the following mode, choose '--unfollowing--' menu from the list.

#### Camera control

Camera control is quite intuitive like a FPS game.

- W/S/A/D
  - W: Move Forward
  - S: Move Backward
  - A: Move Left(sidestep left)
  - D: Move Right(sidestep right)

- Q/Z
  - Q: Move upward
  - Z: Move downward

- Mouse pointer with pressing "center button" on the mouse 
  - Moves screen view-port 


### Simulation control service (external)

CLOiSim supports web-based simulation control service through websocket as an external interface.

websocket service path: ***ws://127.0.0.1:8080/{service-name}***

Just send a request data as a JSON format.

#### Supporting Service Name
+ **control**  => *url: ws://127.0.0.1:8080/control*
    + Reset simulation
        + `{"command": "reset"}`
    + Get device list
        + `{"command": "device_list"}`
        + options:
          + filter: `{"command": "device_list", "filter": "CLOi"}`
          + indenting JSON format: `{"command": "device_list", "indent": false}`
          + example: `{"command": "device_list", "filter": "CLOi", "indent": false}`
    + Get topic list
        + `{"command": "topic_list"}`
          + filter: `{"command": "topic_list", "filter": "CLOi"}`
          + indenting JSON format: `{"command": "topic_list", "indent": false}`
          + example: `{"command": "topic_list", "filter": "CLOi", "indent": false}`
    
+ **markers**  => *url: ws://127.0.0.1:8080/markers*
    + Markers are consist of 'group', 'id', 'type', 'color'.
        + 'id' must be unique in 'group'.
        + Check supporing color type in below
            + Red, Green, Blue, Gray, Orange, Lime, Pink, Purple, Navy, Aqua, Cyan, Magenta, Yellow, Black
        + There are four types of 'type'. Must describe _**type properties**_ for each type.
            + line
                + `"line":{"size":0.03, "point":{"x":1.1, "y":1.1, "z":3.3}, "endpoint":{"x":1.1, "y":1.1, "z":10.0}}}`
            + text
                + `"text":{"size": 5, "align": "center", "following": null, "text": "Hello!!!!\nCLOiSim!!", "point": {"x": 1.0, "y": 1.0, "z": 4.0}}`
            + sphere
                + ` "sphere":{"size":0.1, "point":{"x": 1.1, "y": 2.2, "z": 4.1}}`
            + box
                + `"box":{"size": 0.2, "point":{"x": 2.1, "y": 3.2, "z": 4.1}}`
    
    + Examples
      + Add markers
          + `{"command":"add", "markers":[{"group":"sample","id":4,"type":"line","color":"red", (_**type_properties**_ here)},]}`
          + `{"command":"add", "markers":[{"group":"sample","id":4,"type":"line","color":"red", "line":{"size":0.03, "point":{"x":1.1, "y":1.1, "z":3.3}, "endpoint":{"x":1.1, "y":1.1, "z":10.0}}},]}`
      + Modify markers
          + `{"command":"modify", "markers":[{"group":"sample", "id":4, "type":"line", "color":"blue", "line":{"size":0.05, "point":{"x":1.1, "y":1.1, "z":3.3}, "endpoint":{"x":1.1,"y":1.1,"z":5.0}}},]}`
      + Remove markers
          + `{"command": "remove", "markers":[{"group":"sample","id":5,"type":"line"},]}`
      + Get markers list
          + `{"command": "list"}`
          + `{"command": "list", "filter":{"group": "sample"}}`

    + 'Following object feature' in 'Text' marker
      + Enable following function
        + Input target object name in simulation on "following" field.
        + `"text":{"size": 5, "align": "center", "following": "CLOI_Porter_Robot", "text": "Hello, CLOiSim!!", "point": {"x": 1.0, "y": 3.0, "z": 4.0}}`
      + Disable following function 
        + `"text":{"size": 5, "align": "center", "following": "", "text": "Hello, CLOiSim", "point": {"x": 1.0, "y": 3.0, "z": 4.0}}`
        + `"text":{"size": 5, "align": "center", "following": null, "text": "Hello, CLOiSim", "point": {"x": 1.0, "y": 3.0, "z": 4.0}}`


#### Examples
##### markers
```
> {"command":"add","markers":[{"group":"sample","id":4,"type":"text","color":"red","text":{"size":5,"align":"center","following":"cloi1","text":"Hello!!!!\nCLOiSim!!","point":{"x":1.0,"y":1.0,"z":4.0}}}]}
< {
  "command": "add",
  "result": "ok",
  "lines": null,
  "texts": null,
  "boxes": null,
  "spheres": null
}
```

##### control
```
cloi2_ws$ wsdump.py ws://127.0.0.1:8080/control
> {"command": "reset"}
< {
  "command": "reset",
  "result": "ok"
}

> {"command": "device_list"}
< {
  "command": "device_list",
  "result": [
    {
      "UnityRosInit": 49152,
      "SeochoTowerSeochoTowerElevatorSystem": 49153,
      "cloi1lidar": 49154,
      "cloi1gps": 49155,
      "cloi1MICOM_SENSOR": 49156,
      "cloi1MICOM_INPUT": 49157,
      "cloi1realsensergbInfo": 49158,
      "cloi1realsensergb": 49159
    }
  ]
}
```
