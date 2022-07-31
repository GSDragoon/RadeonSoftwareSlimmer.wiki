Installer entries, usually found in Programs and Features in the Control Panel or Apps & Features in the Settings app. Some installer entries are hidden from those views. Uninstaller utilities can let you see them.

Registry keys under
  * `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall` - 64-bit installers
  * `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall` - 32-bit installers

| Name | Visibility| Purpose |
| :--- | :-------- | :------ |
| AMD Software | Visible | Main installer entry |
| AMD Settings | Hidden | Radeon Settings |
| AMD DVR64 | Hidden | Overlay, Streaming and other Host Services functionality. Required for bug reports to be successful (despite the tool saying it was successful). |
| AMD WVR64 | Hidden | AMD GO OpenVR Driver |
| Branding64 | Hidden | Desktop context menu item? [AMD Community link](https://community.amd.com/t5/drivers-software/amd-settings-branding/td-p/280016) |
| AMD Radeon USB LED Application | Hidden | Controls LED on reference 6800 XT and 6900 XT cards |

* AMD WVR64
  * Installs even if you don't have a VR device
  * Causes Radeonsoftware.exe to load `C:\Users\[username]\AppData\Local\AMD\OpenVR\settings\settings.json` and `C:\Users\[username]\AppData\Local\AMD\OpenVR\settings\paired_devices.json` every 1 second, even if those files don't exist. Uninstalling this makes that go away.