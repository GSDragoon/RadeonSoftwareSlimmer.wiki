This page will go over the various components of Radeon Software and attempt to explain what they do, how they work and how to remove or disable it.

## Disclaimer

Without inside knowledge from AMD, some information here is probably inaccurate (not on purpose). It makes a guess in some cases based on experimentation and shared community information.

## Installer

The installer doesn't natively allow for any customization or installing of only select components. Minimal install and customizing features are features that can be [voted for](https://www.feedback.amd.com/se/5A1E27D22A047D9F).

### Manifest Files

Inside the install folder are manifest JSON files. '\Bin64\cccmanifest_64.json' and '\Config\InstallManifest.json'. The files contain Package nodes for various components. In some situations removing these components from the file can prevent them from installing. Unfortunately this doesn't work as well as one would hope. There's also a InstallByDefault property, but that doesn't seem to do anything.

### Scheduled Tasks

XML files used to define Scheduled Tasks are in the Config folder. See [Task Scheduler Schema](https://docs.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-schema) for more information about these files. The two important values in these are Enabled and Hidden. Setting Enabled to false will still install them, but in theory prevent them from running. These don't work as well as one would hope either.

### ccc2_install With Display Drivers

In the display driver INF file (under \Packages\Drivers\Display) are references to `ccc2_install.exe`. This is it's own installer (yes, an installer in an installer) which has it's own manifest and scheduled task files (which makes the ones listed above not as useful). Modifying the driver INF file or the ccc2 installer, breaks signing. There's probably the potential to do more here when it comes to sliming down the installer.

## Post Install

### Host Services

`Radeon Software: Host Service` parent process is `AMDRSServ.exe` and can spin up multiple different child processes. Can be started and controlled with `RSServCmd.exe` and various command line options. Renaming or deleting RSServCmd.exe can prevent the host services from running.

* `amdow.exe`
  * Radeon Settings: Desktop Display
  * Provides desktop and game overlay functionality?
* AMDRSSrcExt.exr
  * Radeon Settings: Source Extension
  * Overlay support when also using Steam's in-game overlay?
  * Runs when loading Steam, even when the Steam overlay is disabled.

### Scheduled Tasks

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

### System Services and Drivers

System devices are listed under `System Devices` in the Device Manager (devices.msc) and in the registry under `Computer\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\`. `Start` value of `4` is disabled.

* System Devices
  * amdfendr
    * AMD Crash Defender Driver
    * Provides additional logging to minidumps (get created by default when the system crashes). This information is useful for AMD to troubleshoot issues. Crash dumps are submitted as part of the Bug Report Tool.
  * amdlog
    * For diagnostics logging, to help AMD with troubleshooting?
    * Probably works with AMD Log Utility NT service.
  * AMDXE
    * AMD Link Xinput Emulation driver (AMDXE), which will improve compatibility with current and future games. This gets installed the first time game streaming starts with AMD Link and will appear as a new Xbox 360 controller in Device Manager.
    * Introduced in [20.5.1](https://www.amd.com/en/support/kb/release-notes/rn-rad-win-20-5-1)

* NT Services
  * AMD Crash Defender Service
    * `C:\WINDOWS\system32\amdfendrsr.exe`
    * Provides additional logging to minidumps (get created by default when the system crashes). This information is useful for AMD to troubleshoot issues. Crash dumps are submitted as part of the Bug Report Tool.
  * AMD External Events Utility
    * `C:\WINDOWS\System32\DriverStore\FileRepository\*.inf_amd64_*\*\atiesrxx.exe`
    * Does what?
  * AMD Log Utility
    * For diagnostics logging, to help AMD with troubleshooting?
    * Probably works with amdlog system device.
  * AUEPLauncher
    * Service for [AMD’s User Experience Program](https://www.amd.com/en/corporate/amd-user-experience), which is used to collect information that will help them improve the products and services.

### Installer Entries

Registry keys under
  * `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall` - 64-bit installers
  * `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall` - 32-bit installers

Some entries are hidden from Programs and Features in the Control Panel. Uninstaller utilities can let you see these as well.

* `AMD Software`
  * Main installer entry
  * Not hidden
* `AMD Settings`
  * Radeon Settings component?
  * Hidden
* `AMD WVR64`
  * AMD GO OpenVR Driver
  * Hidden
  * Installs even if you don't have a VR device
  * Causes Radeonsoftware.exe to load `C:\Users\[username]\AppData\Local\AMD\OpenVR\settings\settings.json` and `C:\Users\[username]\AppData\Local\AMD\OpenVR\settings\paired_devices.json` every 1 second, even if those files don't exist. Uninstalling this makes that go away.
* Branding64
  * Part of the main Radeon Settings component?
  * Hidden

### Logging and Temp Files

(Assuming default paths)

* `C:\AMD`
  * Where installer temp files are extracted to by default. Use by AMD GPU and chipset drivers.
* `C:\Windows\System32\AMD`
  * Diagnostics logging, useful to AMD. Probably from AMD Log and/or Crash Defender Service.
  * Captured by AMD Log, User Experience Program and/or Crash Defender Service?
* `C:\Users\[username]\AppData\Local\AMD`
  * `DxCache` - DirectX shader cache
  * `GLCache` - OpenGL shader cache
  * `VkCache` - Vulkan shader cache
  * `Radeonsoftware\cache` - QT browser cache for main Radeon Software application
  * `RadeonInstaller\cache` - Cache files for the installer (such as image advertisements?).
* `C:\Users\[username]\AppData\LocalLow\AMD`
  * `DxCache` - DirectX shader cache
  * `GLCache` - OpenGL shader cache
  * `VkCache` - Vulkan shader cache