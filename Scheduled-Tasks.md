Run `taskschd.msc` to open Task Scheduler. AMD scheduled tasks are listed in the root folder. Some are hidden. You can view hidden tasks by `View -> Show Hidden Taks` on the right pane.  To disable, right click and click on `Disable`. They do not have useful descriptions and it's not clear what they do based on the command it runs as the action.

* AMDInstallUEP
  * Installs AMD User Experience Program?
  * Runs `C:\Program Files\AMD\InstallUEP\AMDInstallUEP.exe`
* AMDInstallLauncher
  * Installs AMD User Experience Program services
  * Runs `C:\Program Files\AMD\CIM\Bin64\InstallManagerApp.exe /InstallAUEP`
* AMDLinkUpdate
  * Does something related to AMD Link
  * Runs `C:\Program Files\AMD\CIM\Bin64\InstallManagerApp.exe -AMDLinkUpdate`
* ModifyLinkUpdate
  * More AMD Link stuff specific to the current user
  * Runs `C:\Program Files\AMD\CIM\Bin64\InstallManagerApp.exe -UpdateCurrentUser`
* StartCN
  * Starts Radeon Software
  * Runs `"C:\Program Files\AMD\CNext\CNext\cncmd.exe" startwithdelay`
* StartCNBM?
  * What is this benchmark?
  * Runs `"C:\Program Files\AMD\CNext\CNext\cncmd.exe" benchmark`
* StartDVR
  * Starts Host Services and/or Relive?
  * Runs `C:\Program Files\AMD\CNext\CNext\RSServCmd.exe`