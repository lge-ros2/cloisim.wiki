### On Ubuntu 24.04/22.04/21.04

#### When you got this message in editor's console or Player.log file.

```
No usable version of libssl was found
Aborted (core dumped)
```

Install these.
```shell
wget -q http://security.ubuntu.com/ubuntu/pool/main/o/openssl1.0/libssl1.0.0_1.0.2n-1ubuntu5.10_amd64.deb
sudo dpkg -i libssl1.0.0_1.0.2n-1ubuntu5.10_amd64.deb 
```

#### When you got this message in editor's console or Player.log file.

```
DllNotFoundException: libdl.so assembly:<unknown assembly> type:<unknown type> member:(null)
```

Do this.
```shell
sudo apt install --reinstall libc6
sudo ln -s /usr/lib/x86_64-linux-gnu/libdl.so.2 /usr/lib/x86_64-linux-gnu/libdl.so
```


#### When you got this error message in unity debugging log

debugging log
```
tail -f ~/.config/unity3d/LGE.CTO.AdvancedRoboticsLab/CLOiSim/Player.log
```

error message
```
Failed to load image: The type initializer for 'System.Drawing.GDIPlus' threw an exception.
Fallback handler could not load library /home/nav/cloisim/CLOiSim-linux-4.3.0/CLOiSim_Data/MonoBleedingEdge/x86_64/libgdiplus.so.0
Fallback handler could not load library /home/nav/cloisim/CLOiSim-linux-4.3.0/CLOiSim_Data/MonoBleedingEdge/x86_64/libgdiplus.so.0.so
```

Please check if below library is installed in advance.
```shell
sudo apt install libgdiplus
```
