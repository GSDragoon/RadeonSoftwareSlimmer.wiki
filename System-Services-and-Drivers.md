Drivers and services are in the registry under: `Computer\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\`. `Start` value of `4` is disabled. See [ServiceStartMode](https://docs.microsoft.com/en-us/dotnet/api/system.serviceprocess.servicestartmode) for additional values.

## Drivers

System drivers are listed under in the Device Manager (devices.msc).

| Name | Description | Purpose/Additional Information |
| :--- | :-------- | :---------- |
| amdkmdag, amdwddmg | AMD Display Driver | Main display driver for GPU. Changed to amdwddmg in 21.4.1. |
| amdkmpfd | AMD PCI Root Bus Lower Filter. | Installed if Above 4G decode/Resizable Bar is enabled in BIOS. Required for Smart Access Memory. Installing/uninstalling causes flicking and devices (such as USB devices) to disconnect and reconnect. |
| AtiHDAudioService | AMD HDMI Audio Driver, AMD High Definition Audio Device | AMD High Definition Audio Device | Provides audio to devices connected to the GPU's display port and/or HDMI interfaces. |
| amdacpbus | AMD Audio CoProcessor Bus Driver | Driver for AMD Audio Coprocessor Bus |
| AMDAfdAudioService | AMD AFD Audio Function Driver | Wave or Topology Microphone |
| AMDAcpBtAudioService | AMD Audio CoProcessor Bluetooth Audio filter driver | New Bluetooth drivers in 22.3.1 (probably for AMD Link enhancements) HFP (Hands Free Profile) and A2DP (Advanced Audio Distribution Profile) speaker/headset devices |
| AMDHDAudBusService | AMD High Definition Audio Bus | |
| amdi2stdmafd | AMD I2STDMA filter driver | AMD Function Driver for I2STDM Controller |
| AMDSoundWireAudioService | AMD SOUNDWIRE Filter driver, AMD Sound Wire Audio | Stream audio from your PC to an Android device, http://georgielabs.net/ |
| AMDSAFD | AMD Streaming Audio Driver | Used with AMD Link to stream audio to another device. New with driver 21.4.1. Also used for [AMD Noise Suppression](https://www.amd.com/en/technologies/amd-noise-suppression) in [22.7.1](https://www.amd.com/en/support/kb/release-notes/rn-rad-win-22-7-1). |
| amdspi | AMD SPI Audio Driver | AMD SPI Controller on Steam Deck and embedded devices |
| amdfendr, amdlog | AMD Crash Defender Driver | Provides additional logging to minidumps (get created by default when the system crashes). This information is useful for AMD to troubleshoot issues. Crash dumps are submitted as part of the Bug Report Tool. |
| amdfendrmgr | AMD Crash Defender Manager Driver | Manages the Crash Defender services |
| AMDXE | AMD Link Xinput Emulation driver (AMDXE) | This starts with AMD Link and will appear as a new Xbox 360 controller in Device Manager. Introduced in [20.5.1](https://www.amd.com/en/support/kb/release-notes/rn-rad-win-20-5-1) |
| amducsi | AMD UCM-UCSI Device | Driver for USB-C on RDNA2/NAVI20 and professional cards. A [USB Type-C Connector System Software Interface (UCSI) driver](https://docs.microsoft.com/en-us/windows-hardware/drivers/usbcon/ucsi)
| amdusbledfd | AMD Radeon USB LED | Controls LED on reference RX 6800 XT and 6900 XT cards. Introduced with 20.11.2, first public RDNA2 drivers. |
| SSGService | Radeon Pro SSG, WDF SSG, AMD SSG Controller, SSG Service | For [Radeon Pro SSG Graphics](https://www.amd.com/en/products/professional-graphics/radeon-pro-ssg). Related to Radeon Pro Solid State Graphics (SSG) Storage, which controls multiple M.2 slots for NVMe drives. Provides additional video memory. |


## Windows Services

Windows Services are listed under in Services (services.msc).

| Name | Display Name| Process | Purpose/Additional Information |
| :--- | :-------- | :---------- | :---------- |
| AMD Crash Defender Service | AMD Crash Defender Service | amdfendrsr.exe | Provides additional logging to minidumps (get created by default when the system crashes). This information is useful for AMD to troubleshoot issues. Crash dumps are submitted as part of the Bug Report Tool. Previously called AMD Log Utility |
| AMD External Events Utility | AMD External Events Utility | atiesrxx.exe | "At least one of the things it does, is related to freesync. Freesync will not work if you end this process, I'm not sure what it's role is but there must be some sort of monitoring of the system to detect when games enter fullscreen mode for instance. Since freesync shouldn't be active on the desktop, it is repeatedly engaged and disengaged when you alt-tab, etc. It is also probably involved in engaging/disengaging other features like chill, FRTC, anti-lag, etc., but that's just speculation." [BrainMuncher](https://www.reddit.com/r/Amd/comments/ijhzz0/radeon_software_slimmer_was_updated_100beta6/g3fo3yk/) |
| AUEPLauncher | AMD User Experience Launcher |  | Service for [AMD’s User Experience Program](https://www.amd.com/en/corporate/amd-user-experience), which is used to collect information that will help them improve the products and services. |