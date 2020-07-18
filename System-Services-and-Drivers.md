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