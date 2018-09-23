# Wayland on MS Windows

It is possible to run Wayland compositor `weston` on MS Windows with x11docker.

 - Runs sucessfully on WSL with debian. Fails on WSL with Ubuntu 16.04.
 - Install `weston` and `dbus` in WSL with debian. QT5 applications also need `qtwayland`.
 - Needs X server VcXsrv installed on Windows.

Wayland compositors can run nested within an X server. To accomplish this, first x11docker with an empty X server is started and its environment variables are stored and provided to run x11docker with Wayland.

 - Example: `xfce4-terminal` in docker container on Wayland in VcXsrv on Windows:
```
read xenv < <(x11docker --showenv)
env $xenv x11docker --wayland x11docker/xfce xfce4-terminal
```
