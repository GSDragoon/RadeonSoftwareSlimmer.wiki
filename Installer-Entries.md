Registry keys under
  * `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall` - 64-bit installers
  * `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall` - 32-bit installers

Some entries are hidden from Programs and Features in the Control Panel. Uninstaller utilities can let you see these as well.

* AMD Software
  * Main installer entry
  * Not hidden
* AMD Settings
  * Radeon Settings component?
  * Hidden
* AMD WVR64
  * AMD GO OpenVR Driver
  * Hidden
  * Installs even if you don't have a VR device
  * Causes Radeonsoftware.exe to load `C:\Users\[username]\AppData\Local\AMD\OpenVR\settings\settings.json` and `C:\Users\[username]\AppData\Local\AMD\OpenVR\settings\paired_devices.json` every 1 second, even if those files don't exist. Uninstalling this makes that go away.
* Branding64
  * Part of the main Radeon Settings component?
  * Desktop context menu item? [AMD Community link](https://community.amd.com/t5/drivers-software/amd-settings-branding/td-p/280016)
  * Hidden
* AMD Radeon USB LED Application
  * Controls LED on RDNA2/NAVI20 cards?
  * Hidden