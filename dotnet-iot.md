- [Installing the .NET Core 2.x SDK on a Raspberry Pi and Blinking an LED with System.Device.Gpio](https://www.hanselman.com/blog/InstallingTheNETCore2xSDKOnARaspberryPiAndBlinkingAnLEDWithSystemDeviceGpio.aspx)
- [Building, Running, and Testing .NET Core and ASP.NET Core 2.1 in Docker on a Raspberry Pi (ARM32)](https://www.hanselman.com/blog/BuildingRunningAndTestingNETCoreAndASPNETCore21InDockerOnARaspberryPiARM32.aspx)
- [https://dev.to/azure/net-core-iot-raspberry-pi-linux-and-azure-iot-hub-learn-how-to-build-deploy-and-debug-d1f](https://dev.to/azure/net-core-iot-raspberry-pi-linux-and-azure-iot-hub-learn-how-to-build-deploy-and-debug-d1f)

### Debugging
#### publish.sh
```
dotnet publish -r linux-arm
pushd ./bin/Debug/netcoreapp2.2/linux-arm/publish
rsync -auz ./ pi@raspberrypi.local:Documents/Development/dotnet-iot
popd
```
- Node, need to make directory on Pi (ex. `~/Document/Development/dotnet-iot`

#### Install VSDBG
```
curl -sSL https://aka.ms/getvsdbgsh | /bin/sh /dev/stdin -v latest -l ~/vsdbg
```

#### .vscode/tasks.json
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": ".NET Core Launch (ssh)",
      "type": "coreclr",
      "request": "launch",
      "preLaunchTask": "publish",
      "program": "/home/pi/dotnet/dotnet",
      "args": [
        "/home/pi/Documents/Development/dotnet-iot/dotnet-iot.dll"
      ],
      "cwd": "/home/pi/Documents/Development/dotnet-iot",
      "stopAtEntry": false,
      "console": "internalConsole",
      "pipeTransport": {
        "pipeProgram": "ssh",
        "pipeCwd": "${workspaceRoot}",
        "pipeArgs": ["pi@raspberrypi.local"],
        "debuggerPath": "~/vsdbg/vsdbg"
      }
    },
    {
      "name": ".NET Core Attach (ssh)",
      "type": "coreclr",
      "request": "attach",
      "processId": "${command:pickRemoteProcess}",
      "pipeTransport": {
        "pipeProgram": "ssh",
        "pipeArgs": ["pi@raspberrypi.local"],
        "debuggerPath": "~/vsdbg/vsdbg",
        "pipeCwd": "${workspaceRoot}",
        "quoteArgs": true
      },
      "sourceFileMap": {
        "/home/ExampleAccount/ExampleProject": "${workspaceRoot}"
      }
    }
  ]
}
```

#### .vscode/launch.json
```json

  "name": ".NET Core Launch (ssh)",
  "type": "coreclr",
  "request": "launch",
  "preLaunchTask": "publish",
  "program": "/home/pi/dotnet/dotnet",
  "args": [
    "/home/pi/Documents/Development/dotnet-iot/dotnet-iot.dll"
  ],
  "cwd": "/home/pi/Documents/Development/dotnet-iot",
  "stopAtEntry": false,
  "console": "internalConsole",
  "pipeTransport": {
    "pipeProgram": "ssh",
    "pipeCwd": "${workspaceRoot}",
    "pipeArgs": ["pi@raspberrypi.local"],
    "debuggerPath": "~/vsdbg/vsdbg"
  }
},
{
  "name": ".NET Core Attach (ssh)",
  "type": "coreclr",
  "request": "attach",
  "processId": "${command:pickRemoteProcess}",
  "pipeTransport": {
    "pipeProgram": "ssh",
    "pipeArgs": ["pi@raspberrypi.local"],
    "debuggerPath": "~/vsdbg/vsdbg",
    "pipeCwd": "${workspaceRoot}",
    "quoteArgs": true
  },
  "sourceFileMap": {
    "/home/ExampleAccount/ExampleProject": "${workspaceRoot}"
  }
}
```
- [Attaching to remote processes](https://github.com/OmniSharp/omnisharp-vscode/wiki/Attaching-to-remote-processes)
- [Remote debugging with VS Code on Windows to a Raspberry Pi using .NET Core on ARM](https://www.hanselman.com/blog/RemoteDebuggingWithVSCodeOnWindowsToARaspberryPiUsingNETCoreOnARM.aspx)

### Startup
Create `iot.service` and copy to `/etc/systemd/system/`
```
[Unit]
Description=Dotnet IoT Playground
After=network.target

[Service]
ExecStart=/home/pi/Documents/Development/dotnet-iot/playground/Iot.Playground
WorkingDirectory=/home/pi/Documents/Development/dotnet-iot/playground
StandardOutput=inherit
StandardError=inherit
Restart=always
User=pi

[Install]
WantedBy=multi-user.target
```
- Can also remove/comment out `User=pi` to run as root (need to set Gpio pins).  See [here](https://serverfault.com/questions/806617/configuring-systemd-service-to-run-with-root-access#) and [here](https://github.com/dotnet/iot/blob/master/Documentation/How-to-start-your-app-automatically-on-boot.md#security-considerations)

Copy and start
```
scp iot-playground.service pi@raspberrypi.local:
sudo cp iot-playground.service /etc/systemd/system
sudo systemctl start iot-playground
```
Check status
```
systemctl status iot-playground.service
```


- https://www.raspberrypi.org/documentation/linux/usage/systemd.md
- https://learn.adafruit.com/running-programs-automatically-on-your-tiny-computer/systemd-writing-and-enabling-a-service