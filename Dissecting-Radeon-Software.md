# Dissecting Radeon Software

This page will go over the various components of Radeon Software and attempt to explain what they do, how they work and how to remove or disable it.

## Disclaimer

Without inside knowlege from AMD, some information here is probably inaccurate (not on purpose). It makes a guess in some cases based on experimentation and shared community information.

## Installer


### Manifest Files


### Scheduled Tasks


### ccc2_install With Display Drivers


## Post Install

### Host Services

`Radeon Software: Host Service` parent process is `AMDRSServ.exe` and can spin up multiple different child processes. Can be started and controlled with `RSServCmd.exe` and various command line options. Renaming or deleting RSServCmd.exe can prevent the host services from running.

* `amdow.exe`
  * Radeon Settings: Desktop Display
  * Provides desktop and game overlay functionality?
* steam overlay
  * Overlay support when also using Steam's in-game overlay?


### Scheduled Tasks

Run `taskschd.msc` to open Task Scheduler. AMD scheduled tasks are listed in the root folder. To disable, right click and click on `Disable`. They do not have useful descriptions and it's not clear what they do based on the command it runs as the action.

* AMDInstallUEP
  * Installs AMD User Experience Program?
  * Runs `C:\Program Files\AMD\InstallUEP\AMDInstallUEP.exe`
  * At log on of user and every 1 hour after that.
* StartCN
  * Starts Radeon Software
  * Runs `"C:\Program Files\AMD\CNext\CNext\cncmd.exe" startwithdelay`
* StartCNBM?
  * Benchmark?
* StartDVR
  * Starts ReLive?
  * Runs `C:\Program Files\AMD\CNext\CNext\RSServCmd.exe`


### System Services and Drivers

System devices are listed under `System Devices` in the Device Manager (devices.msc) and in the registry under `Computer\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\`. `Start` value of `4` is disabled.


* System Devices
  * amdfendr
    * Default StartMode: Manual
  * amdlog
    * For diagnostics logging, to help AMD with troubleshooting?
    * Probably works with AMD Log Utility NT service.
  * AMDXE
    * AMD Link Xinput Emulation driver (AMDXE), which will improve compatibility with current and future games. This gets installed the first time game streaming starts with AMD Link and will appear as a new Xbox 360 controller in Device Manager.
    * Introduced in [20.5.1](https://www.amd.com/en/support/kb/release-notes/rn-rad-win-20-5-1)

* NT Services
  * AMD Crash Defender Service
    * `C:\WINDOWS\system32\amdfendrsr.exe`
    * Provides additional driver logging in system crash minidumps so that they can be more useful for AMD to troubleshoot instead of a full kernel memory dump, which can be _very_ large.
    * Introduced in 20.6.1?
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
* `AMD WVR64`
  * AMD GO OpenVR Driver
  * Hidden
  * Installes even if you don't have a VR device
  * Causes Radeonsoftware.exe to load `C:\Users\[username]\AppData\Local\AMD\OpenVR\settings\settings.json` and `C:\Users\[username]\AppData\Local\AMD\OpenVR\settings\paired_devices.json` every 1 second, even if those files don't exist. Uninstalling this makes that go away.
* `AMD Settings`
  * Radeon Settings component?
  * Hidden
* Branding64
  * Part of the main Radeon Settings component?
  * Hidden

### Logging and Temp Files

(Assuming C:\ is the system drive)

* C:\AMD
  * Where installer temp files are extracted. Use by AMD GPU and chipset drivers.
* C:\Windows\System32\AMD
  * Diagnostics logging, useful to AMD.
  * Captured by AMD Log, User Experience Program and/or Crash Defender Service?
* `C:\Users\[username]\AppData\Local\AMD`
  * `DxCache` - DirectX shader cache
  * `GLCache` - OpenGL shader cache
  * `VkCache` - Vulkan shader cache
  * `Radeonsoftware` - QT browser cache for main Radeon Software application
* `C:\Users\[username]\AppData\LocalLow\AMD
  * `DxCache` - DirectX shader cache
  * `GLCache` - OpenGL shader cache
  * `VkCache` - Vulkan shader cache