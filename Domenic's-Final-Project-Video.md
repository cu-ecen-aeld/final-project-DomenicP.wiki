# Overview

This page provides an overview of [@DomenicP](https://github.com/DomenicP)'s contribution to the AESD Final Project.

# Video Outline

Video link: https://drive.google.com/file/d/1SrNBVJR9QUhzULsfHlH6JdNZwWH-wtV2/view?usp=drive_link

The video demonstrates:

- Loading the user interface web app served by the target device
- Starting the camera stream
- Stopping the camera stream
- Viewing the web server and camera server logs to trace the distributed data path
- Viewing the service set running on the Jetson using systemctl

## Challenges

### Integrating camera hardware, GStreamer, and WebRTC

The most difficult part of this project was the camera integration. There are many links in the chain from the camera hardware to viewing the stream in browser and each link requires its own attention to detail and methods of testing and troubleshooting.

After initially installing `v4l2-ctl` the USB camera was not showing up and there was no `/dev/video0` on the system. Digging into the kernel config revealed that the UVC video module was enabled but it was not loaded and the `.ko` file could not be found on the system. Running menuconfig through Yocto confirmed that the UVC video driver should be enabled as a module and it was even present in the build folder. Investigating the build manifest, the package files, and reading through the BitBake files finally revealed that Yocto splits kernel modules into their own packages that need to be included in the image.

The next step required was to install GStreamer and all necessary plugins in the image. For the Jetson Nano, `meta-tegra` provides GStreamer recipes for the outdated v1.14 to match the version used in Nvidia Docker containers. Investigation showed that I could instead use the more modern v1.20 with better plugin support. Similar to kernel modules, GStreamer plugins are also split into multiple packages and it took a few rounds to get the correct plugins installed.

Testing that the camera was working was difficult until the end-to-end system was up and running. Attempts to view preview streams in VLC using RTSP or RTP were not successful. MediaMTX ended up being enormously helpful for providing a turnkey WebRTC solution with browser client.

### NVIDIA Integration with the outdated Jetson Nano

Because of the complexity of hardware and mixed quality of documentation, integrating with NVIDIA embedded systems can be tricky. Since the Jetson Nano is several years old now there were additional challenges with outdated software tools and and documentation.

Initial flashing and provisioning of the system was a challenge to understand how the partition layouts work between QSPI and SD Card. It took a few tries to find the correct Yocto variables to set to specify the correct system partition sizes and total SD card size for Yocto and Mender.

## Lessons Learned

### Don't be afraid to dive into the details

Embedded Linux development is a very detail-oriented activity. There is a lot of esoteric knowledge and general lack of documentation, so to understand why something is not working as intended you often have to go directly to the source.

One example was trying to use tegraflash to flash the SD card. The flashing scripts were failing silently and the only way to troubleshoot was to dive into the Bash scripts, add `-x` flags to trace the execution to the failure point, and remove code that was hiding subcommand output. No documentation was available for tegraflash other than reading the sources. There's also a takeaway when building your own tooling to ensure that you have proper logging and error handling to avoid wasting time chasing errors.

Tools such as [fd](https://github.com/sharkdp/fd) and [ripgrep](https://github.com/BurntSushi/ripgrep) can be quite helpful for searching source and build trees for Yocto variables or other details.

### Budget plenty of time for testing and integration

Without proper investment in your tooling and infrastructure, the development cycle for embedded Linux can be quite slow. It's extremely helpful to shorten your build and deploy time using tools such as Mender to install new system images. Enabling a package manager in the image and installing single packages while iterating could also speed up development.

It is also very helpful to be able to test on your development machine and not be reliant on the target hardware. The software architecture should provide a hardware abstraction layer to isolate the logic from hardware details where appropriate. Some hardware interfaces such as USB cameras can also be tested on a development PC in addition to the target hardware, bypassing the system deployment step for testing.

---

[Project Overview](https://github.com/cu-ecen-aeld/final-project-DomenicP/wiki/Project-Overview)