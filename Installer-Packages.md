Inside the install folder are manifest JSON files. '\Bin64\cccmanifest_64.json' and '\Config\InstallManifest.json'. The files contain Package nodes for various components. In some situations removing these components from the file can prevent them from installing. Unfortunately this doesn't work as well as one would hope. There's also a InstallByDefault property, but that doesn't seem to do anything.

Check out [Installer Entries](https://github.com/GSDragoon/RadeonSoftwareSlimmer/wiki/Installer-Entries) and System [Services and Drivers](https://github.com/GSDragoon/RadeonSoftwareSlimmer/wiki/System-Services-and-Drivers) for more information on what these are.

## ccc2_install With Display Drivers

In the display driver INF file (under \Packages\Drivers\Display) are references to `ccc2_install.exe`. This is it's own installer (yes, an installer in an installer) which has it's own manifest and scheduled task files (which makes the ones listed above not as useful). Modifying the driver INF file or the ccc2 installer, breaks signing. There's probably the potential to do more here when it comes to sliming down the installer.