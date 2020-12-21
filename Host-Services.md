Radeon Software and it's Host Services processes are run in startup, despite what options are enabled or disabled. The main Radeon Software process is used to make configuration changes as well as access many features such as performance tuning, overlay and recording. These processes are not critical to the core graphics processing and may be stopped or disabled to limit background processes and overlay complications if extra features are not needed.

| Process Name | Description | Purpose |
| :----------- | :---------- | :------ |
| RadeonSoftware.exe| Radeon Software: Host Application | Main process for Radeon Software. Is used to display the main UI and tray icon. Communicates with Host Services processes. Probably does a lot more. |
| AMDRSServ.exe | Radeon Settings: Host Service | Main process that handles in-game overlays and recording functionality. |
| amdow.exe | Radeon Settings: Desktop Overlay | Provides desktop overlay and recording functionality? |
| AMDRSSrcExt.exe | Radeon Settings: Source Extension | Provides overlay support when using Steam Overlay too? |


### Radeon Software: Command Line Interface (cncmd.exe)
Process to interact with Radeon Software (and indirectly, the Host Services). Run `cncmd help` to see available commands. This is mainly used to start and stop all the Radeon Software processes.

### Radeon Settings: Command Line Interface (RSServCmd.exe)
Process to interact with Host Services. This process is run with the `restart` command when RadeonSoftware.exe is first loaded. It does not have a help command to display available commands.

Known RSServCmd commands (as of Dec 21, 2020)
* start
* restart
* exit
* show_toolbar
* hide_toolbar
* focus_toolbar
* capture_to_file_start
* capture_to_file_stop
* region_capture_to_file_start
* region_capture_to_file_stop
* region_capture_streaming_start
* region_capture_streaming_stop
* region_capture_to_file
* region_capture_streaming
* show_toolbar
* hide_toolbar
* stop_streaming
* start_streaming
* still_cap
* toggle_mic
* toggle_camera
* toggle_stream
* toggle_ir
* save_ir
* save_ig
* toggle_desktop
* toggle_in_content_rs_perf
* toggle_rs_perf_rec
* start_remote_gaming_server
* stop_remote_gaming_server
* start_remote_video_server
* stop_remote_video_server
* save_ingame_replay
* save_instant_gif
* set_file_output_path
* set_rec_resolution
* set_rec_fps
* set_rec_bitrate
* set_custom_stream
* set_streaming_resolution
* set_streaming_framerate
* set_streaming_bitrate