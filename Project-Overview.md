# Overview

The goal of this project is to create a proof-of-concept multi-node / multi-machine robotics software runtime. [ROS](https://ros.org) is a popular framework for robotics software and is useful for R&D but can be overly complex and difficult to troubleshoot and optimize for some use cases.

To provide some more interesting embedded hardware interaction, the demo system will provide a camera streaming interface using a USB web camera and an NVIDIA Jetson Nano. The system will feature three nodes in the service graph: a web application, a web server, and a camera server. The web server and camera server will run on the Jetson Nano and the web app will be served to and run on the user's PC.

- The web server will be responsible for serving the web app to the user and for forwarding camera commands from the user interface to the camera server. The web server and the user interface will communicate via WebSocket.
- The camera server will be responsible for connecting to the USB camera hardware and providing a WebRTC video stream to the user interface. The camera server will use standard Linux video technology such as UVC, v4l2, and gstreamer.
- The web server and camera servers will run as separate processes and communicate via ZeroMQ socket. Messages will be encoded as JSON and defined in a protocol specification document.

![block-diagram](https://github.com/user-attachments/assets/3a770142-e18a-40ad-8787-1cc79e0f60bb)

The learning objective for this project is to improve understanding of messaging passing and distributed data paths in multi-node / multi-machine systems as well as soft real-time contexts. ZeroMQ is able to abstract across a variety of transports (shared memory, sockets, WebSockets, etc.) which makes it an interesting technology to study with this project.

# Target Build System

The project will be built using Yocto Kirkstone.

# Hardware Platform

The target hardware for the project is the NVIDIA Jetson Nano Developer Kit (SD Card, 1GB). The Board Support Package (BSP) and Yocto integration will be provided by [meta-tegra](https://github.com/OE4T/meta-tegra/tree/kirkstone-l4t-r32.7.x) on the `kirkstone-l4t-r32.7.x` branch.

- Yocto `kirkstone` ([docs](https://docs.yoctoproject.org/4.0.22/))
- NVIDIA Jetpack v4.6.5 ([docs](https://developer.nvidia.com/jetpack-sdk-465))
- Jetson Linux R32.7.5 ([docs](https://docs.nvidia.com/jetson/archives/l4t-archived/l4t-3275/index.html))
- [Demo distro using `meta-tegra@kirkstone-l4t-r32.7.x`](https://github.com/OE4T/tegra-demo-distro/tree/kirkstone-l4t-r32.7.x)

# Open Source Projects Used

Key open-source dependencies of this project include:

- [GStreamer](https://gstreamer.freedesktop.org/): An open-source multimedia framework.
- [ZeroMQ](https://zeromq.org/): An open-source universal messaging library.
- ~~[Actix Web](https://actix.rs/): A powerful, pragmatic, and extremely fast web framework for Rust.~~
  - This has changed to Flask to simplify and speed up development. The pinned version of the Rust compiler in Yocto for the Jetson Nano is quite old at this point.
- [Flask](https://flask.palletsprojects.com/en/stable/): Popular Python web app framework.
- [Gunicorn](https://gunicorn.org/): Python WSGI HTTP server.
- [Mender](https://mender.io/): OTA update system integrated with the Tegra demo distro.
- [MediaMTX](https://github.com/bluenviron/mediamtx): A ready-to-use media server and media proxy that can provide WebRTC streams to a browser.

Additional open-source projects may be added to this list as the project progresses.

# Previously Discussed Content

Topics from previous courses that will be used in this project:

- Yocto build system for packaging and deploying embedded Linux system images.
- Linux daemons and system services.
- Linux hardware interfaces.
- Socket communication.

# New Content

- Systemd as the system service manager.
- Linux camera hardware interfaces.
- Abstractions over sockets (0MQ).
- Web interfaces to embedded systems.
- Yocto BSPs and NVIDIA hardware integration.

# Shared Material

Other than referencing some Yocto examples from the previous course, this project is standalone and does not reuse or build on code from any prior coursework or other students' previous assignments or projects.

# Source Code Organization

The Yocto configuration will be hosted at <https://github.com/cu-ecen-aeld/final-project-DomenicP>.

The application code will be hosted at <https://github.com/DomenicP/final-project-assignment-DomenicP>.

# Team Members

[@DomenicP](https://github.com/DomenicP) (Individual Project)

# Schedule Page

The project schedule can be found [here](https://github.com/users/DomenicP/projects/1/views/1).

# Student Video Demos

[Domenic's Final Project Video](https://github.com/cu-ecen-aeld/final-project-DomenicP/wiki/Domenic's-Final-Project-Video)