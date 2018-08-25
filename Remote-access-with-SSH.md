# SSH X forwarding
You can run x11docker on remote servers with `ssh -X` like a regular X application.

# SSH with xpra
SSH setup with xpra allows detaching and reattaching to a remote session. 

Example for an SSH setup with xpra:
```
read Xenv < <(x11docker --xdummy --display=30 x11docker/lxde pcmanfm)
echo $Xenv && export $Xenv
# replace "start" with "start-desktop" to forward a desktop environment
xpra start :30 --use-display --start-via-proxy=no
```
On another system in your network, attach with xpra over SSH:
```
xpra attach ssh:HOSTNAME:30     # replace HOSTNAME with IP or host name of ssh server
```
You can detach the SSH connection and reattach later again without terminating the application:
```
xpra detach ssh:HOSTNAME:30
```
You can stop xpra server without terminating x11docker:
```
xpra stop ssh:HOSTNAME:30
```
Warning: don't try this on localhost due to an xpra memory bug. On localhost, use `xpra attach :30` instead.
