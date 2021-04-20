## Pre Install

XML files used to define Scheduled Tasks are in the Config folder. See [Task Scheduler Schema](https://docs.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-schema) for more information about these files. The two important values in these are Enabled and Hidden. Setting Enabled to false will still install them, but in theory prevent them from running. These don't work as well as one would hope either.

## Post Install

Run `taskschd.msc` to open Task Scheduler. AMD scheduled tasks are listed in the root folder. Some are hidden. You can view hidden tasks by `View -> Show Hidden Taks` on the right pane.  To disable, right click and click on `Disable`. They do not have useful descriptions and it's not clear what they do based on the command it runs as the action.

***

| Name | Command | Purpose |
| :--- | :------ | :------ |
| AMD COMPUTE | `C:\Program Files\AMD\CIM\Bin64\InstallManagerApp.exe /AUTOUPDATEIN` | |
| AMDDVRAnalytics | `C:\Program Files\AMD\WU-CCC2\ccc2_install\Support64\AMDWUTD.exe` | Telemetry for ReLive? |
| AMDInstallLauncher | `C:\Program Files\AMD\CIM\Bin64\InstallManagerApp.exe /InstallAUEP`| Installs AMD User Experience Program services |
| AMDInstallUEP | `C:\Program Files\AMD\InstallUEP\AMDInstallUEP.exe` | Installs AMD User Experience Program? |
| AMD UWP Launcher | `C:\Program Files\AMD\CIM\Bin64\InstallManagerApp.exe /LaunchUWPApp` | |
| AMD Link Driver | `C:\Program Files\AMD\CIM\Bin64\InstallManagerApp.exe -AMDLinkUpdate` | Does something related to AMD Link |
| AMDRelauncher | `C:\Program Files\AMD\CIM\Bin64\InstallManagerApp.exe /AUTOUPDATEIN` | Relaunches installer after a clean install reboot? |
| AMDRyzenMasterSDKTask | `C:\Program Files\AMD\CNext\CNext\cpumetricsserver.exe` | Provides data for Ryzen CPUs with monitoring functionality |
| AMD Updater | `C:\Program Files\AMD\CIM\Bin64\InstallManagerApp.exe -AMDLinkUpdate` | |
| ModifyLinkUpdate | `C:\Program Files\AMD\CIM\Bin64\InstallManagerApp.exe -UpdateCurrentUser` | More AMD Link stuff specific to the current user |
| StartCN | `C:\Program Files\AMD\CNext\CNext\cncmd.exe startwithdelay` | Starts Radeon Software and [Host Services](https://github.com/GSDragoon/RadeonSoftwareSlimmer/wiki/Host-Services) |
| StartCNBM | `C:\Program Files\AMD\CNext\CNext\cncmd.exe benchmark` | |
| StartDVR | `C:\Program Files\AMD\CNext\CNext\RSServCmd.exe` | Starts [Host Services](https://github.com/GSDragoon/RadeonSoftwareSlimmer/wiki/Host-Services) |