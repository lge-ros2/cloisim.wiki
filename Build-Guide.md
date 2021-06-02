
1. First, You need a Unity Editor to build a project. Download and install [Unity Editor](https://unity3d.com/get-unity/download)

1. Install prerequisite libraries
    - $ **sudo apt-get install libvulkan1 libminizip-dev**

1. Open the project folder where you clone the git repository.

1. You will see popup window if you open it at first time.
    - ***Don't forget to import 'Import TMP Essentials'  when TMP Importer windows popuped.***

1. Select menu, **[File]** -> **[Build Settings]**

1. Choose *'PC, Mac & Linux Standalone'* in Platform list
    - Target Platform: Linux
    - Architeture: x86_64
    - Uncheck all options below
    - (Optional) Compression Method: LZ4HC
    
1. Press the **'Build'** button.


***

_**Below process is not required anymore since release version CLOiSim-1.6.0.**_

~~1. **Last important things!** Due to 'protobuf-net' plugin issue after build, we need a copy plugin into build output. (We are investigating the issue)~~
   * ~~Change directory to root project path~~
      * ~~cd multi-robot-simulator;~~
      
   * ~~Copy 'protobuf-net' library to output directory. Assume '/cloisim_release'.~~
      * ~~cp Assets/Plugins/protobuf-net.2.4.6/lib/net40/protobuf-net.dll /cloisim_release/CLOiSim_Data/Managed***~~
