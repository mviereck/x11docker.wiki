# Dependency package names
## Dependencies on host
### Recommended base
Desired commands: `xpra Xephyr xauth xclip xrandr xdpyinfo`

|System|Package names|
|---|---|
|Debian|`xpra xserver-xephyr xauth xclip x11-xserver-utils xdpyinfo`|
|Arch|`xpra xorg-server-xephyr xorg-xauth xclip xorg-xrandr xorg-xdpyinfo`|
|Fedora|`xpra xorg-x11-server-xephyr xorg-x11-xauth xclip xorg-x11-server-utils xorg-x11-utils`|
|Alpine|`xpra xorg-server-xephyr xauth xclip xrandr xdpyinfo`|

#### Recommended additional base for `--gpu`
Desired commands: `weston Xwayland xdotool`

|System|Package names|
|---|---|
|Debian|`weston xwayland xdotool`|
|Arch|`weston xorg-server-xwayland xdotool`|
|Fedora|`weston xorg-x11-server-xwayland xdotool`|
|Alpine|`weston xorg-server-xwayland xdotool`|

Note: Not useful with [proprietary NVIDIA driver](https://github.com/mviereck/x11docker/wiki/NVIDIA-driver-support-for-docker-container) on host.

## Table of all possible dependencies on host and their package names
Dependencies listet in `README.md`, description of [X server and Wayland Options](https://github.com/mviereck/x11docker/wiki/X-server-and-Wayland-Options) or in `x11docker` terminal messages are just given by their command.

Note that most listed dependencies are optional and not mandatory.

|Dependencies on host (alphabetic order)||Debian<br>Ubuntu<br>Mint|Arch<br>Manjaro|Fedora|Alpine<br>NixOS|
|---|---|---|---|---|---|
|`cups`||cups|cups|cups|cups|
|`docker`|*|docker.io or docker.ce|docker|docker|docker|
|`kwin_wayland`||kwin-wayland|kwin|kwin-wayland|-|
|`nxagent`||nxagent|nxagent|nxagent|nxagent|
|`pulseaudio`||pulseaudio|pulseaudio|pulseaudio|pulseaudio|
|`unzip`||unzip|unzip|unzip|unzip|
|`weston`|**|weston|weston|weston|weston|
|`wget`||wget|wget|wget|wget|
|`xauth`|*|xauth|xorg-xauth|xorg-x11-xauth|xauth|
|`xclip`||xclip|xclip|xclip|xclip|
|`xdotool`|**|xdotool|xdotool|xdotool|xdotool|
|`xdpyinfo`|*|xdpyinfo|xorg-xdpyinfo|xorg-x11-utils|xdpyinfo|
|`Xephyr`|*|xserver-xephyr|xorg-server-xephyr|xorg-x11-server-Xephyr|xorg-server-xephyr|
|`xfishtank`||xfishtank|-|-|-|
|`Xorg`||xorg|xorg-server|xorg-x11-server|xorg-server|
|`xpra`|*|xpra|xpra|xpra|xpra|
|`xrandr`|*|x11-xserver-utils|xorg-xrandr|xorg-x11-server-utils|xrandr|
|`Xvfb`||xvfb|xorg-server-xvfb|xorg-x11-server-Xvfb|xvfb|
|`Xwayland`|**|xwayland|xorg-server-xwayland|xorg-x11-server-Xwayland|xorg-server-xwayland|
|(dummy video driver)||xserver-xorg-video-dummy|xf86-video-dummy|xorg-x11-drv-dummy|xf86-video-dummy|
|(Icon/launcher tools)||xdg-utils|xdg-utils|xdg-utils|xdg-utils|
|(Debian X wrapper)||xserver-xorg-legacy|-|-|-|
 - `*` Recommended base
 - `**` Recommended base for option `--gpu`

## Table of all possible dependencies in container and their package names

|Option|Debian<br>Ubuntu|Arch|Fedora|Alpine|
|---|---|---|---|---|
|`--dbus` `--dbus-system` `--hostdbus`|dbus|dbus|dbus|dbus|
|`--gpu`|mesa-utils mesa-utils-extra libxv|mesa-demos|glx-utils mesa-dri-drivers|mesa-demos mesa-dri-ati mesa-dri-intel mesa-dri-nouveau mesa-dri-swrast|
|`--lang`|locales|||-|
|`--printer`|libcups2|libcups||cups-libs|
|`--pulseaudio`|libpulse0|libpulse|||pulseaudio-libs|