## Pre Install

XML files used to define Scheduled Tasks are in the Config folder. See [Task Scheduler Schema](https://docs.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-schema) for more information about these files. The two important values in these are Enabled and Hidden. Setting Enabled to false will still install them, but in theory prevent them from running. These don't work as well as one would hope either.

## Post Install

Run `taskschd.msc` to open Task Scheduler. AMD scheduled tasks are listed in the root folder. Some are hidden. You can view hidden tasks by `View -> Show Hidden Taks` on the right pane.  To disable, right click and click on `Disable`. They do not have useful descriptions and it's not clear what they do based on the command it runs as the action.

***

* AMD COMPUTE
  * Runs `C:\Program Files\AMD\CIM\Bin64\InstallManagerApp.exe /AUTOUPDATEIN`
* AMDDVRAnalytics
  * DVR = ReLive, So Telemetry for ReLive?
  * Runs `C:\Program Files\AMD\WU-CCC2\ccc2_install\Support64\AMDWUTD.exe`
* AMDInstallLauncher
  * Installs AMD User Experience Program services
  * Runs `C:\Program Files\AMD\CIM\Bin64\InstallManagerApp.exe /InstallAUEP`
* AMDInstallUEP
  * Installs AMD User Experience Program?
  * Runs `C:\Program Files\AMD\InstallUEP\AMDInstallUEP.exe`
* AMD UWP Launcher
  * Runs `C:\Program Files\AMD\CIM\Bin64\InstallManagerApp.exe /LaunchUWPApp`
* AMDLinkUpdate / AMD Link Driver
  * Does something related to AMD Link
  * Runs `C:\Program Files\AMD\CIM\Bin64\InstallManagerApp.exe -AMDLinkUpdate`
* AMDRelauncher / AMD IAUNCHER
  * Runs `C:\Program Files\AMD\CIM\Bin64\InstallManagerApp.exe /AUTOUPDATEIN`
* AMD Updater
  * Runs `C:\Program Files\AMD\CIM\Bin64\InstallManagerApp.exe -AMDLinkUpdate`
* ModifyLinkUpdate
  * More AMD Link stuff specific to the current user
  * Runs `C:\Program Files\AMD\CIM\Bin64\InstallManagerApp.exe -UpdateCurrentUser`
* StartCN
  * Starts Radeon Software and [Host Services](https://github.com/GSDragoon/RadeonSoftwareSlimmer/wiki/Host-Services)
  * Runs `C:\Program Files\AMD\CNext\CNext\cncmd.exe startwithdelay`
* StartCNBM?
  * What is this benchmark?
  * Runs `C:\Program Files\AMD\CNext\CNext\cncmd.exe benchmark`
* StartDVR
  * Starts [Host Services](https://github.com/GSDragoon/RadeonSoftwareSlimmer/wiki/Host-Services)
  * Runs `C:\Program Files\AMD\CNext\CNext\RSServCmd.exe`