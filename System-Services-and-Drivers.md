System devices are listed under in the Device Manager (devices.msc) and in the registry under `Computer\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\`. `Start` value of `4` is disabled.

* System Devices
  * Critical Device Drivers
    * amdkmdag & amdwddmg
      * AMD Display Driver
      * Main display driver
      * Changed to amdwddmg with driver 21.4.1
      * Not shown in Radeon Software Slimmer to remove.
    * amdkmpfd
      * AMD PCI Root Bus Lower Filter
      * Not shown in Radeon Software Slimmer to remove.
  * AMDRadeonsettings
    * UWPPair.inf
    * AMD-UWP Version Control
    * Version Pairing for UWP Applets
    * Future use for [UWP](https://docs.microsoft.com/en-us/windows/uwp/get-started/universal-application-platform-guide) Radeon Settings App?
    * Found in driver 27.20.1028.6 from Windows Insider Dev Channel. Dated as July 17, 2020 and first available on July 31st.
  * Audio
    * AtiHDAudioService
      * AMD HDMI Audio Driver
      * AMD High Definition Audio Device
      * Provides audio to devices connected to the GPU's display port and/or HDMI interfaces.
    * amdacpbus
      * AMD Audio CoProcessor Bus Driver
      * Driver for AMD Audio Coprocessor Bus
      * AMD Audio CoProcessor DSP
    * AMDAfdAudioService
      * AMD AFD Audio Function Driver
      * Wave or Topology Microphone
    * AMDHDAudBusService
      * AMD High Definition Audio Bus
    * amdi2stdmafd
      * AMD I2STDMA filter driver
      * AMD Function Driver for I2STDM Controller
    * AMDSoundWireAudioService
      * AMD SOUNDWIRE Filter driver
      * AMD Sound Wire Audio
      * Stream audio from your PC to an Android device
      * http://georgielabs.net/
    * AMDSAFD
      * AMD Streaming Audio Driver
      * Used with AMD Link to stream audio to another device
      * New with driver 21.4.1
  * Logging and Diagnostics
    * amdfendr
      * AMD Crash Defender Driver
      * Provides additional logging to minidumps (get created by default when the system crashes). This information is useful for AMD to troubleshoot issues. Crash dumps are submitted as part of the Bug Report Tool.
    * amdlog
      * Previous name for amdfendr (Crash Defender Driver)
      * Probably works with AMD Log Utility NT service.
    * AMDXE
      * AMD Link Xinput Emulation driver (AMDXE), which will improve compatibility with current and future games. This gets installed the first time game streaming starts with AMD Link and will appear as a new Xbox 360 controller in Device Manager.
      * Introduced in [20.5.1](https://www.amd.com/en/support/kb/release-notes/rn-rad-win-20-5-1)
  * Other
    * amducsi
      * AMD UCM-UCSI Device
      * Driver for USB-C on RDNA2/NAVI20 and professional cards
      * A [USB Type-C Connector System Software Interface (UCSI) driver](https://docs.microsoft.com/en-us/windows-hardware/drivers/usbcon/ucsi)
  * RDNA2/NAVI20
    * amdusbledfd
      * AMD Radeon USB LED
      * Controls LED on RX 6800 XT?
      * Introduced with 20.11.2, first public RDNA2 drivers
  * Radeon Pro Software only
    * SSGService
      * Radeon Pro SSG, WDF SSG, AMD SSG Controller, SSG Service
      * For [Radeon Pro SSG Graphics](https://www.amd.com/en/products/professional-graphics/radeon-pro-ssg)?
      * Related to Radeon Pro Solid State Graphics (SSG) Storage, which controls multiple M.2 slots for NVMe drives. Provides additional video memory.
* NT Services
  * AMD Crash Defender Service
    * `C:\WINDOWS\system32\amdfendrsr.exe`
    * Provides additional logging to minidumps (get created by default when the system crashes). This information is useful for AMD to troubleshoot issues. Crash dumps are submitted as part of the Bug Report Tool.
  * AMD External Events Utility
    * amdgpuv
    * `C:\WINDOWS\System32\DriverStore\FileRepository\*.inf_amd64_*\*\atiesrxx.exe`
    * > At least one of the things it does, is related to freesync. Freesync will not work if you end this process, I'm not sure what it's role is but there must be some sort of monitoring of the system to detect when games enter fullscreen mode for instance. Since freesync shouldn't be active on the desktop, it is repeatedly engaged and disengaged when you alt-tab, etc. It is also probably involved in engaging/disengaging other features like chill, FRTC, anti-lag, etc., but that's just speculation. [BrainMuncher
](https://www.reddit.com/r/Amd/comments/ijhzz0/radeon_software_slimmer_was_updated_100beta6/g3fo3yk/)
  * AMD Log Utility
    * Previous name for the Crash Defender Service.
    * Probably works with amdlog system device.
  * AUEPLauncher
    * Service for [AMD’s User Experience Program](https://www.amd.com/en/corporate/amd-user-experience), which is used to collect information that will help them improve the products and services.