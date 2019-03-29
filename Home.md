# Welcome to x11docker wiki!
Most documentation is already given in [README.md](https://github.com/mviereck/x11docker/blob/master/README.md) and in [output of `x11docker --help`](https://github.com/mviereck/x11docker/wiki/x11docker-options-overview).

This wiki provides some additional information.

### Details of some x11docker options
 - [Dependencies](https://github.com/mviereck/x11docker/wiki/dependencies)
 - [Detailed description of X server and Wayland options.](https://github.com/mviereck/x11docker/wiki/X-server-and-Wayland-Options)
   - [Setup for option `--xorg` to run within X.](https://github.com/mviereck/x11docker/wiki/Setup-for-option---xorg)
 - [Init in container: tini, systemd, SysVinit, runit, OpenRC and elogind](https://github.com/mviereck/x11docker/wiki/Init-systems-in-docker:-tini,-systemd,-SysVinit,-runit,-OpenRC-and-elogind)

### Special setups with x11docker
 - [Installation on MS Windows](https://github.com/mviereck/x11docker/wiki/x11docker-on-MS-Windows).
 - [NVIDIA driver in docker container.](https://github.com/mviereck/x11docker/wiki/NVIDIA-driver-support-for-docker-container)
 - [Custom access to new X server.](https://github.com/mviereck/x11docker/wiki/Custom-access-to-new-X-server)
 - Remote access:
   - [SSH access to GUI containers.](https://github.com/mviereck/x11docker/wiki/Remote-access-with-SSH) Detachable setup possible with `xpra`.
   - [HTML5 web applications in browser.](https://github.com/mviereck/x11docker/wiki/Container-applications-running-in-Browser-with-HTML5)
   - [VNC access to x11docker sessions.](https://github.com/mviereck/x11docker/wiki/VNC)
 - [Wayland on MS Windows.](https://github.com/mviereck/x11docker/wiki/Wayland-on-MS-Windows)

### Howto's for custom setups without x11docker
 - [How to provide X display to docker containers.](https://github.com/mviereck/x11docker/wiki/Short-setups-to-provide-X-display-to-container)
 - [How to provide Wayland socket to docker container.](https://github.com/mviereck/x11docker/wiki/How-to-provide-Wayland-socket-to-docker-container)
 - [How to improve security of docker containers.](https://github.com/mviereck/x11docker/wiki/Improve-docker-container-security)
   - [How to bypass SELinux restrictions.](https://github.com/mviereck/x11docker/wiki/SELinux)
 - [How to set up ALSA or Pulseaudio sound for docker containers.](https://github.com/mviereck/x11docker/wiki/Container-sound:-ALSA-or-Pulseaudio)
 - [How to set up GPU hardware acceleration for docker containers.](https://github.com/mviereck/x11docker/wiki/Hardware-acceleration)
 - [How to share webcam with docker containers.](https://github.com/mviereck/x11docker/wiki/Sharing-webcam-with-container)
 - [How to access CUPS printer in docker containers.](https://github.com/mviereck/x11docker/wiki/CUPS-printer-in-container)
 - [How to connect docker container to DBus from host.](https://github.com/mviereck/x11docker/wiki/How-to-connect-container-to-DBus-from-host)

### Publications related to x11docker
 - [Desktop Docker (1/3): Linux Graphical Containers.](https://www.cbtechinc.com/desktop-docker-1-linux-graphical-containers/)
 - [Desktop Docker (2/3): Secure Linux Graphical Containers.](https://www.cbtechinc.com/desktop-docker-2-secure-linux-graphical-containers/)
 - [Desktop Docker (3/3): GPU-enabled Linux Graphical Containers.](https://www.cbtechinc.com/desktop-docker-3-gpu-enabled-linux-graphical-containers/)
 - [Dockerize desktop apps with NVIDIA GPU and audio support.](https://sandro-keil.de/blog/dockerize-desktop-apps-with-nvidia-gpu-audio-support/)