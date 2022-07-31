(Assuming default paths)

* `C:\AMD`
  * Where installer temp files are extracted to by default. Use by AMD GPU and chipset drivers.
* `C:\Program Files\AMD\CIM`
  * `Log` - Log files
  * `Report` - Telemetry reports?
* `C:\Users\[username]\AppData\Local\AMD_Common`
  * Driver update information cache files. When Radeon Software checks for driver updates.
* `C:\Users\[username]\AppData\Local\AMD` and `C:\Users\[username]\AppData\LocalLow\AMD`
  * `Dx9Cache` - DirectX 9 shader cache
  * `DxCache` - DirectX 10 and 11 shader cache
  * `DxcCache` - DirectX 12 shader cache
  * `GLCache` - OpenGL shader cache. Older location for drivers before 22.7.1.
  * `OglpCache` - OpenGL sharer cache. New location after major OpenGL driver rewrite in [22.7.1](https://www.amd.com/en/support/kb/release-notes/rn-rad-win-22-7-1).
  * `VkCache` - Vulkan shader cache
  * `Radeonsoftware\cache` - QT browser cache for main Radeon Software application
  * `RadeonInstaller\cache` - Cache files for the installer (such as image advertisements?).
* `C:\Windows\System32\AMD`
  * `EeuDumps` - Diagnostics logging, useful to AMD. Captured by AMD Log/Crash Defender Service.
  * `MmdDumps` - Diagnostics logging, useful to AMD. Captured by AMD Log/Crash Defender Service.