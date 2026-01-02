# x11docker on MS Windows
x11docker can run natively on MS Windows electively in one of:
 - [WSL (Windows subsystem for Linux)](https://docs.microsoft.com/en-us/windows/wsl/about)
   - In WSL2 x11docker defaults to use a native Docker installation within WSL2. To use the Docker-for-win MobyVM instead, add option `--mobyvm`.
   - `WSL2g` provides an X server on its own. There you can use nested X servers like e.g. `Xepyhr`. If available, `WSLg` is the most recommend environment to run x11docker on MS Windows.
 - [Cygwin](https://www.cygwin.com/)
 - [MSYS2](https://www.msys2.org/)


x11docker on MS Windows provides basic functionality, but misses some features available on Linux. For example,  options `--webcam`, `--pulseaudio` and `--printer` do not work. However, running in a Linux VM instead of running directly on MS Windows is fully supported.

## Installation
 - To install x11docker in one of MSYS2, Cygwin or WSL follow the general [installation instructions](https://github.com/mviereck/x11docker#installation). 
   - In WSL please install `ipcalc`.
   - In Cygwin and MSYS2 please install package `procps`. 
   - For the [shortest way](https://github.com/mviereck/x11docker#shortest-way-for-first-installation) you might need to install `curl` first.
 - Provide an X server to allow graphical Linux applications.

### X server
x11docker needs an X server on MS Windows. 
 - `WSLg` provides an X server on its own. There you can additionally use nested X servers like `Xephyr` or simply option `--hostdisplay`.
 - Older WSL and WSL 2, and Cygwin or MSYS2 need XWin from Cygwin/X or [VcXsrv](https://sourceforge.net/projects/vcxsrv/).
 - In Cygwin it is enough to install packages `xinit`, `xauth`, `xwininfo` and `xhost` using the Cygwin installer. That provides X server XWin. 
 - In WSL and WSL2 you need to install [`runx`](https://github.com/mviereck/runx), `xauth` and `xhost` to provide X server VcXsrv or XWin.
 - In MSYS2 you need to install [`runx`](https://github.com/mviereck/runx) to provide X server VcXsrv.
   - In MSYS2 only X server VcXsrv is supported by `runx`. XWin is not supported in MSYS2.
   - Usage in MSYS2 is discouraged because X server access can not be restricted with an authentication cookie.

## Troubleshooting
 - Docker might be configured not to allow sharing files from drive `C:` or other Windows partitions.
 ![image](https://miro.medium.com/max/700/1*8z5yjgdt6QynG8dR-Y9DpA.png)
   - Change docker settings to [allow access to drive `C:`](https://rominirani.com/docker-on-windows-mounting-host-directories-d96f3f056a2c) (or another partition specified with `--cachebasedir` or `--homebasedir`). 
     - x11docker creates cache files on drive `C:` that it shares with the container. You can specify another cache path with e.g. `--cachebasedir=D:/x11docker/cache`.
     - Same issue might occur with option `--home`. You can specify another home base folder with e.g. `--homebasedir=D:/x11docker/home`.


 - Firewall settings in Windows can cause issues for container applications accessing X servers `Xwin` or `Vcxsrv`. 
   If everything starts up without an obvious error, but no application window appears, have a look at ticket [#108](https://github.com/mviereck/x11docker/issues/108).
   ![Firewall](https://user-images.githubusercontent.com/6628437/52170408-c86a0d00-2749-11e9-8b73-ebc8801c3353.png)

 - Sometimes docker fails to start with an error message that it tries to create a shared folder that already exists on host:
   ```
   Error response from daemon: error while creating mount source path: mkdir /host_mnt/c: file exists.
   ```
   It is a bug of Docker or MS Windows. x11docker cannot do anything about it.
   Bug reports and workarounds here: https://github.com/docker/for-win/issues/1560 .
   One promising workaround seems to go into Docker settings and do "Reset credentials" under "Shared Drives", than restart Docker.

 - Error messages like `./x11docker: line 2: $'\r': command not found` indicate a wrong line ending conversion from git. Run `dos2unix x11docker` once to fix it.