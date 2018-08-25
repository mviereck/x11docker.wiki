# Sharing host X display for single applications
This is similar to x11docker option `--hostdisplay`:
 - Share access to host X server with environment variable `DISPLAY` and X unix socket in `/tmp/.X11-unix`. 
 - Allow access with `xhost` for current local user and create a similar container user.
 - Allow shared memory with `--ipc=host` to avoid RAM access failures and rendering glitches due to extension `MIT-SHM`.
 - Drop all capabilities with `--cap-drop=ALL --security-opt=no-new-privileges` to improve container security.
```
xhost +SI:localuser:$(id -un)
docker run --rm -e DISPLAY=$DISPLAY \
            -v /tmp/.X11-unix:/tmp/.X11-unix:rw \
            --user $(id -u):$(id -g) \
            --ipc=host \
            --cap-drop=ALL --security-opt=no-new-privileges \
            IMAGENAME IMAGECOMMAND
```
This nice short solution has the disadvantage of breaking container isolation. X security leaks like keylogging and remote host control can be abused by container applications.

# Providing X server Xephyr
This is similar to x11docker option `--xephyr`:
 - Run Xephyr with disabled shared memory (extension `MIT-SHM`) and disabled extension `XTEST`.
 - Set `DISPLAY` and share access to new unix socket `/tmp/.X11-unix/X1`.
 - Create unprivileged container user to avoid root in container.
 - Drop all capabilities with `--cap-drop=ALL --security-opt=no-new-privileges` to improve container security.
```
Xephyr :1 -extension MIT-SHM -extension XTEST &
docker run --rm -e DISPLAY=:1 \
            -v /tmp/.X11-unix/X1:/tmp/.X11-unix/X1:rw \
            --user $(id -u):$(id -g) \
            --cap-drop=ALL --security-opt=no-new-privileges \
            IMAGENAME IMAGECOMMAND
```
This solution is more secure than the above one as it does not give access to display :0 with host applications and does not need `--ipc=host`. To use this with single applications you can run a host window manager on Xephyr display, too, for example with `env DISPLAY=:1 x-window-manager`.
