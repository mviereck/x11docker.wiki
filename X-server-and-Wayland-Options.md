# Choice of X server or Wayland compositor

If no X server option is specified, x11docker will automatically choose the best matching one depending on given or missing options `--desktop`, `--gpu` and `--wayland`. As default it assumes you want to run a single seamless application. The automatically chosen option will be shown in terminal output.

# Dependencies
For a base of recommended dependencies and their package names see [Dependencies - Recommended base](https://github.com/mviereck/x11docker/wiki/dependencies#recommended-base).

## Image x11docker/xserver
Instead of installing dependencies on host you can provide image [`x11docker/xserver`](https://github.com/mviereck/dockerfile-x11docker-xserver) that contains all recommended packages except `Xorg`.
 - Please install recommended tools `xauth` `xclip` `xrandr` `xdpyinfo` on host nonetheless.
 - Running from console is not possible using image `x11docker/xserver` but only nested in an already running X or Wayland session.
   To run directly from console you need `Xorg` or `weston`+`Xwayland` on host.

## Recommended base
| | Dependencies on host | Available options |
| --- | --- | --- |
| Minimal base | `Xorg` (probably already installed) | `--hostdisplay` <br> `--xorg` |
| Recommended base | `xpra` `Xephyr` or `nxagent`| `--xpra` <br> `--xephyr` <br> `--nxagent` |
| Recommended base<br>for `--gpu`<br> (except for proprietary<br>NVIDIA driver <470.x)| `xpra` `weston` `Xwayland` `xdotool` | `--xpra-xwayland` <br> `--weston-xwayland` <br> `--weston` <br> `--xwayland` <br> `--wayland` |
| Recommended tools<br>(used in background) | `xauth` `xclip` `xrandr` `xdpyinfo` | |
| Image providing most X servers | Image [`x11docker/xserver`](https://github.com/mviereck/dockerfile-x11docker-xserver) and <br> an already running X server <br> or Wayland compositor. <br>(Optionally also `xpra` <br> for `--xpra2` and `--xpra2-xwayland`). | `--xpra` <br> `--xpra2` <br> `--xpra2-xwayland` <br> `--nxagent` <br> `--xephyr` <br> `--weston-xwayland` <br> `--weston` <br> `--xwayland` <br> `--xvfb` |


## Dependencies of all X server and Wayland options
For package names in several distributions look at [Dependencies - Table of all packages](https://github.com/mviereck/x11docker/wiki/dependencies#table-of-all-packages).

| X server or Wayland option | Dependencies on host | Runs on X | Runs on Wayland | Runs on console |
| --- | --- | :---: | :---: | :---: |
| `--xpra` | `xpra` | √ | √ <br>(`xpra`>v3.0) | - |
| `--xpra2` | `xpra` | √ | √ <br>(`xpra`>v3.0) | - |
| `--xephyr` | `Xephyr`| √ | - | - |
| `--nxagent` | `nxagent`| √ | - | - |
| `--hostdisplay` | - | √ | - | - |
| `--xorg` | `Xorg`| [(√)](https://github.com/mviereck/x11docker/wiki/Setup-for-option---xorg) | [(√)](https://github.com/mviereck/x11docker/wiki/Setup-for-option---xorg) | √ |
| `--xpra-xwayland` | `xpra` `weston` `Xwayland` `xdotool` | √ | √ <br>(`xpra`>v3.0) | - |
| `--xpra2-xwayland` | `xpra` `xdotool` | √ | √ <br>(`xpra`>v3.0) | - |
| `--weston-xwayland` | `weston` `Xwayland` | √ | √ | √ |
| `--kwin-xwayland` | `kwin_wayland` `Xwayland` | √ | √ | √ |
| `--xwayland` | `Xwayland` | - | √ | - |
| `--xvfb` | `Xvfb` | √ | √ | √ |
| `--weston` | `weston` | √ | √ | √ |
| `--kwin` | `kwin_wayland` | √ | √ | √ |
| `--hostwayland` | - | - | √ | - |
| `--runx` | [`runx`](https://github.com/mviereck/runx) (MS Windows only) | - | - | - |
| `--xwin` | `xinit` and `xauth` in Cygwin (MS Windows only) | - | - | - |

# Description

## Attributes of X server and Wayland options

| Option | Supports seamless mode | Supports `--desktop` mode | Supports `--gpu` | Supported by proprietary NVIDIA driver |
| --- | :---: | :---: | :---: | :---: |
| `--xpra` | √ | √ | - | √ |
| `--xpra2` | √ | √ | - | √ |
| `--xephyr` | - | √ | - | √ |
| `--nxagent` | √ | √ | - | √ |
| `--hostdisplay` | √ | - | √ | √ |
| `--xorg` | - | √ | √ | √ |
| `--xpra-xwayland` | √ | √ | √ | >=470.x |
| `--xpra2-xwayland` | √ | √ | √ | >=470.x |
| `--weston-xwayland` | - | √ | √ | >=470.x |
| `--kwin-xwayland` | - | √ | √ | >=470.x |
| `--xwayland` | - | √ | √ | >=470.x |
| `--xvfb` | - | √ | - | √ |
| `--weston` | - | √ | √ | >=470.x |
| `--kwin` | - | √ | √ | >=470.x |
| `--hostwayland` | √ | - | √ | >=470.x |
| `--runx` | √ | √ | √ | √ (with XWin) |
| `--xwin` | √ | √ | √ | √ |

## Description of X server options

| X server options | Description |
| --- | --- |
| `--auto` (default) | Automatically chooses an X server depending on installed dependencies and on given or missing options `--desktop`, `--gpu` and `--wayland`. |
| `--xpra` | Seamless integration of application windows on host display. <br> Best `--clipboard` support, picture clips are possible. <br> Seamless scaling (0,5x, 1.5x, 3x ...) with option `--scale`. <br> (Supports option `--desktop`, too, but `--xephyr` is more performant in desktop mode.) <br> With option `--gpu` x11docker will use `--xpra-xwayland`. |
| `--xpra2` | Like `--xpra`, but provides a bit more performance combining image `x11docker/xserver` with `xpra` on host. |
| `--xephyr` | Nested X server for `--desktop`  mode. <br> Desktop appears in a window on host display. <br> Quite fast and stable, but not resizeable. |
| `--nxagent` | Fast and resizeable alternative to `--xpra` and `--xephyr`, but some compositing applications may fail. |
| `--hostdisplay` | Shares host display `:0` instead of running second X server. <br> ***Attention: Low security, quite bad container isolation!*** <br> Some x11docker security restrictions to avoid keylogging and remote host control may cause some applications to fail. <br> Options `--clipboard` and `--gpu` remove these restrictions. <br> If security is not a concern, get a quite fast setup with `--hostdisplay --gpu`. |
| `--xorg` | Core Xorg server. <br> Switch between displays with keys `[CTRL][ALT][F1]...[F12]`. <br> To run `--xorg` within X look at [setup for option `--xorg`](https://github.com/mviereck/x11docker/wiki/Setup-for-option---xorg). |
| `--xpra-xwayland` | Like `--xpra`, additionally supporting option `--gpu`. <br> Uses Weston and Xwayland in background. <br> Supports option `--desktop`, too, but `--weston-xwayland` is more performant in desktop mode. |
| `--xpra2-xwayland` | Like `--xpra-xwayland`, but provides a bit more performance combining image `x11docker/xserver` with `xpra` on host. |
| `--weston-xwayland` | All-rounder: can run nested on X or Wayland in a window or on its own from console. <br> Supports GPU acceleration, scaling (2x, 3x, 4x ...) and display rotation (0°, 90°, 180°, 270°, flipped, flipped-90°, ...). |
| `--kwin-xwayland` | Like `--weston-xwayland`, but uses KWin instead of Weston. <br> Runs in X, in Wayland and from console. |
| `--xwayland` | Core Xwayland needs a Wayland environment to run in. <br> Fullscreen display can be moved around with `[META][LMB]`. |
| `--xvfb` | Invisible X server for custom access e.g. with [SSH](https://github.com/mviereck/x11docker/wiki/Remote-access-with-SSH) or [HTML5](https://github.com/mviereck/x11docker/wiki/Container-applications-running-in-Browser-with-HTML5). <br> Output of environment variables with `--printenv`. |
| `--runx` | Runs X server XWin or VcXsrv for MS Windows. |
| `--xwin` | X server XWin for MS Windows. Can be used in Cygwin/X. |
| `--tty` | Run without X or Wayland. |

## Description of Wayland options

| Wayland options | Description |
| --- | --- |
| `--wayland` | Automatically sets up a Wayland environment. <br> Sets some Wayland environment variables. <br> Regards option `--desktop`. |
| `--weston` | Weston without X to run pure Wayland applications. <br> Scaling and rotation is possible. <br> Runs in X, in Wayland and from console. |
| `--kwin` | kwin_wayland without X to run pure Wayland applications. <br> Runs in X, in Wayland and from console. |
| `--hostwayland` | Shares host Wayland socket without X to run pure Wayland applications. <br> Needs a running Wayland compositor. |
