# Overview

The goal of this project is to create a proof-of-concept multi-node / multi-machine robotics software runtime. [ROS](https://ros.org) is a popular framework for robotics software and is useful for R&D but can be overly complex and difficult to troubleshoot and optimize for some applications.

The demo application will provide a camera streaming interface using a USB web camera, an NVIDIA Jetson Nano, and a web interface. The Jetson Nano will run two primary services: a web server and a camera streaming server.

- The web server will be responsible for serving the web app to the user and for forwarding camera commands from the user interface to the camera server. The web server and the user interface will communicate via websocket.
- The camera server will be responsible for connecting to the USB camera hardware and providing a WebRTC video stream to the user interface. The camera server will use standard Linux video technology such as UVC, v4l2, and gstreamer.
- The web server and camera servers will run as separate processes and communicate via ZeroMQ socket.
- Messages between nodes will be defined using Protobuf.

TODO(@DomenicP): add a block diagram.

The learning objective for this project is to better understand software messaging passing in multi-node/machine and soft real-time contexts. ZeroMQ is able to abstract across a variety of transports (shared memory, sockets, WebSockets, etc.) making it an interesting technology for this application.

# Target Build System

The project will be built using Yocto Kirkstone.

# Hardware Platform

The target hardware for the project is the NVIDIA Jetson Nano Developer Kit (SD Card, 1GB). The Board Support Package (BSP) and Yocto integration will be provided by [meta-tegra](https://github.com/OE4T/meta-tegra/tree/kirkstone-l4t-r32.7.x) on the `kirkstone-l4t-r32.7.x` branch.

- Yocto version: `kirkstone` ([docs](https://docs.yoctoproject.org/4.0.22/))
- NVIDIA Jetpack version: 4.6.5 ([docs](https://developer.nvidia.com/jetpack-sdk-465))
- Jetson Linux version: R32.7.5 ([docs](https://docs.nvidia.com/jetson/archives/l4t-archived/l4t-3275/index.html))

# Open Source Projects Used

Key open-source dependencies of this project include:

- [GStreamer](https://gstreamer.freedesktop.org/): open-source multimedia framework.
- [Protobuf](https://protobuf.dev/): language-neutral, platform-neutral extensible mechanisms for serializing structured data.
- [ZeroMQ](https://zeromq.org/): open-source universal messaging library.

Additional open-source projects may be highlighted on this page as the design progresses.

# Previously Discussed Content

Topics from previous courses that will be used in this project:

- Yocto build system for packaging Linux software.
- Linux daemons and system services.
- Linux hardware interfaces.
- Socket communication.

# New Content

- Systemd as the system service manager.
- Linux camera hardware interfaces.
- Abstractions over sockets (0MQ).
- Web interfaces to embedded systems.

# Shared Material

This project is standalone from prior coursework in this sequence (beyond referencing basic Yocto examples from the previous course) and does not build on other student's assignments.

# Source Code Organization

The Yocto configuration will be hosted at <https://github.com/cu-ecen-aeld/final-project-DomenicP>.

The application code will be hosted at <https://github.com/DomenicP/final-project-assignment-DomenicP>.

# Schedule Page

The project schedule can be found [here](https://github.com/users/DomenicP/projects/1/views/1).