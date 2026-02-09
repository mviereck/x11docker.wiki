# Welcome to x11docker wiki!
Most documentation is already given in [README.md](https://github.com/mviereck/x11docker/blob/master/README.md) and in [output of `x11docker --help`](https://github.com/mviereck/x11docker/wiki/x11docker-options-overview).
This wiki provides some additional information.

### Details of some x11docker options
 - [Dependencies](https://github.com/mviereck/x11docker/wiki/dependencies)
 - [X server and Wayland options.](https://github.com/mviereck/x11docker/wiki/X-server-and-Wayland-Options)
   - [Setup for option `--xorg` to run within X.](https://github.com/mviereck/x11docker/wiki/Setup-for-option---xorg)
 - [Option `--init`: Init system in container.](https://github.com/mviereck/x11docker/wiki/Init-systems) (tini, systemd, SysVinit, runit, OpenRC, s6-overlay and elogind)

### Special setups with x11docker
 - [Packaging x11docker](https://github.com/mviereck/x11docker/wiki/Packaging-x11docker).
 - [Installation on MS Windows.](https://github.com/mviereck/x11docker/wiki/x11docker-on-MS-Windows)
 - [NVIDIA driver in docker container.](https://github.com/mviereck/x11docker/wiki/NVIDIA-driver-support-for-docker-container)
 - [Howto get JACK audio working with a docker container #544](https://github.com/mviereck/x11docker/issues/544)
 - [`docker build` with interactive GUI.](https://github.com/mviereck/x11docker/wiki/docker-build-with-interactive-GUI)
 - [Display manager entry for x11docker.](https://github.com/mviereck/x11docker/wiki/Display-manager-entry-for-x11docker)
 - [Custom access to new X server.](https://github.com/mviereck/x11docker/wiki/Custom-access-to-new-X-server)
 - [Multiarch setups with QEMU.](https://github.com/mviereck/x11docker/wiki/Multiarch-setups-with-QEMU)
 - Remote access:
   - [SSH access to GUI containers.](https://github.com/mviereck/x11docker/wiki/Remote-access-with-SSH) Detachable setup possible with `xpra`.
   - [HTML5 web applications in browser.](https://github.com/mviereck/x11docker/wiki/Container-applications-running-in-Browser-with-HTML5)
   - [VNC access to x11docker sessions.](https://github.com/mviereck/x11docker/wiki/VNC)

### Howto's for custom setups without x11docker
 - [How to provide X display to docker containers.](https://github.com/mviereck/x11docker/wiki/Short-setups-to-provide-X-display-to-container)
   - [X authentication with cookies and `xhost`](https://github.com/mviereck/x11docker/wiki/X-authentication-with-cookies-and-xhost-(%22No-protocol-specified%22-error))
 - [How to provide Wayland socket to docker container.](https://github.com/mviereck/x11docker/wiki/How-to-provide-Wayland-socket-to-docker-container)
 - [How to improve security of docker containers.](https://github.com/mviereck/x11docker/wiki/Improve-docker-container-security)
   - [How to bypass SELinux restrictions.](https://github.com/mviereck/x11docker/wiki/SELinux)
 - [How to setup sound in docker container: PipeWire, Pulseaudio, Jack and ALSA.](https://github.com/mviereck/x11docker/wiki/Container-sound:-ALSA-or-Pulseaudio)
 - [How to set up GPU hardware acceleration for docker containers.](https://github.com/mviereck/x11docker/wiki/Hardware-acceleration)
 - [How to share webcam with docker containers.](https://github.com/mviereck/x11docker/wiki/Sharing-webcam-with-container)
 - [How to access CUPS printer in docker containers.](https://github.com/mviereck/x11docker/wiki/CUPS-printer-in-container)
 - [How to access X over TCP/IP network](https://github.com/mviereck/x11docker/wiki/How-to-access-X-over-TCP-IP-network)
 - [How to connect docker container to DBus from host.](https://github.com/mviereck/x11docker/wiki/How-to-connect-container-to-DBus-from-host)

### Publications related to x11docker
#### Citeable paper at JOSS
[![DOI](http://joss.theoj.org/papers/10.21105/joss.01349/status.svg)](https://doi.org/10.21105/joss.01349)
#### Blog posts
 - recluzegeek:
   - [Full Linux Desktop with x11docker](https://blog.recluzegeek.com/posts/full-linux-desktop-x11docker/)
 - Joel Kitching:
   - [GNOME development with x11docker containers](https://joelkitching.com/writing/x11docker-gnome-containers/)
 - Steve Jordahl: 
   - [Desktop Docker (1/3): Linux Graphical Containers.](https://www.cbtechinc.com/desktop-docker-1-linux-graphical-containers/)
   - [Desktop Docker (2/3): Secure Linux Graphical Containers.](https://www.cbtechinc.com/desktop-docker-2-secure-linux-graphical-containers/)
   - [Desktop Docker (3/3): GPU-enabled Linux Graphical Containers.](https://www.cbtechinc.com/desktop-docker-3-gpu-enabled-linux-graphical-containers/)
   - [Headless VirtualBox in a Docker Container.](https://www.cbtechinc.com/headless-virtualbox-docker/)
 - Sandro Keil:
   - [Dockerize desktop apps with NVIDIA GPU and audio support.](https://sandro-keil.de/blog/dockerize-desktop-apps-with-nvidia-gpu-audio-support/)
   - [Dockerized desktop apps - Development with GIT, PhpStorm and Postman](https://sandro-keil.de/blog/dockerized-desktop-apps-phpstorm-git-postman-xdebug-remote-debugging/)
 - Denise Ratasich:
   - [ROS with Docker](https://tuw-cpsg.github.io/tutorials/docker-ros/)
 - TechUpBusiness: 
   - [Running GUI apps securely in docker.](https://medium.com/@techupbusiness/running-gui-apps-securely-in-docker-sandbox-5d945288929b)
#### Presentations
 - Diego Rondini:
   - [Challenges of using Containers to Run Graphical Embedded Systems](https://elinux.org/images/6/6c/ELC_2019_-_Graphical_Containers_on_Embedded_Presentation.pdf)

#### [xkcd](https://xkcd.com) comics
##### [Sandboxing cycle](https://xkcd.com/2044/)
![All I want is a secure system where it's easy to do anything I want. Is that so much to ask?](https://imgs.xkcd.com/comics/sandboxing_cycle.png)
