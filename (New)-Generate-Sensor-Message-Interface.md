# Generate a proto message 
※ If you want custom proto message, follow the step from 'Install and build'.

## Download and Install Protogen

If 'dotnet' command is not work, you need to install 'dotnet' package first as a prerequisite.

### Prerequisite for Protogen installation based on Ubuntu 18.04
```
$ wget https://packages.microsoft.com/config/ubuntu/18.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
$ sudo dpkg -i packages-microsoft-prod.deb
$ sudo apt-get update; \
  sudo apt-get install -y apt-transport-https && \
  sudo apt-get update && \
  sudo apt-get install -y dotnet-sdk-3.1
```

### Download and Install

```
$ dotnet tool install --global protobuf-net.Protogen --version 3.0.29
```

#### Check
Now you can type and run command 'protogen' like below

```
yg@ros-sim:protogen$ protogen
Missing input file.
```

Please check below path if your command is not found.

**/{your home directory}/.dotnet/tools/protogen**

```
root@ros-sim:/opt# protogen
bash: protogen: command not found
```


### Generate

#### Example for CSharp

```
$ protogen *.proto --proto_path=/home/yg/Work/sim-device/driver_sim/msgs/ --csharp_out=./
```





