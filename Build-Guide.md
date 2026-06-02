1. There is menu on top-bar CLOiSim/Build/

2. Select machine as you want 

<img width="599" height="253" alt="image" src="https://github.com/user-attachments/assets/760806e2-c5fd-4769-ad45-7e5d6387772c" />



***

_**Below process is not required anymore since release version CLOiSim-5.3.1.**_


1. First, You need a Unity Editor to build a project. Download and install [Unity Editor](https://unity3d.com/get-unity/download)

1. Install prerequisite libraries and git tools

   - for windows user install [git tools](https://git-scm.com/download/win)

   - Version >= 4.0.0

     ```shell
     sudo apt-get install libgl1 libc6-dev libxcursor1 libminizip-dev
     ```

   - Version < 4.0.0

     ```shell
     sudo apt-get install libgl1 libvulkan1 libc6-dev libxcursor1 libminizip-dev
     ```
1. Open the project folder where you clone the git repository.

   There is submoulde in repository.

   * `git clone --recursive https://github.com/username/repo.git`

1. Open MainScene.unity file in `Assets/Scenes`

    * ![Screenshot from 2021-07-08 09-41-27](https://user-images.githubusercontent.com/21001946/124846990-edc36b00-dfd4-11eb-9c17-dd0737fe6040.png)

1. You will see popup window if you open it at first time.
    - ***Don't forget to import 'Import TMP Essentials'  when TMP Importer windows popuped.***
    - if you missed that, Go to **[Window]** -> **[Package Manager]**, Install the `TextMeshPro` Package following below screenshot.
    - ![textmehsPro](https://user-images.githubusercontent.com/21001946/124845838-860c2080-dfd2-11eb-80e3-fa27033a2a45.png)

1. Just press `Play` button in Editor mode if it works well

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
