# x11docker on MS Windows
x11docker can run natively on MS Windows electively in one of:
 - [WSL (Windows subsystem for Linux)](https://docs.microsoft.com/en-us/windows/wsl/about)
   - x11docker is supposed to work in WSL2, too. This is barely tested yet. Feedback is appreciated whether it works or fails. Please use latest master version for test runs.
 - [Cygwin](https://www.cygwin.com/) 
 - [MSYS2](https://www.msys2.org/)

x11docker on MS Windows provides basic functionality, but misses some features available on Linux. E. g. `--webcam`, `--pulseaudio` and `--printer` do not work. However, running in a Linux VM instead of running natively on Windows is fully supported.

## Installation
 - To install x11docker in one of MSYS2, Cygwin or WSL follow the general [installation instructions](https://github.com/mviereck/x11docker#installation). 
   - For the [shortest way](https://github.com/mviereck/x11docker#shortest-way-for-first-installation) you might need to install `curl` first.
 - Provide an X server to allow graphical Linux applications.

### X server
x11docker needs an X server on MS Windows. The X server can bei either XWin from Cygwin/X or [VcXsrv](https://sourceforge.net/projects/vcxsrv/).
 - In Cygwin it is enough to install packages `xinit` and `xauth` using the Cygwin installer. That provides X server XWin. Example:
   ```
   x11docker x11docker/check
   ```
 - In WSL you need [`runx`](https://github.com/mviereck/runx) to provide X server VcXsrv or XWin. Example:
   ```
   runx -- x11docker x11docker/check
   ```
 - In MSYS2 you need [`runx`](https://github.com/mviereck/runx) to provide X server VcXsrv. 
   - In MSYS2 only X server VcXsrv is supported by `runx`. XWin is not supported.
   - Usage in MSYS2 is discouraged because X server access can not be restricted with an authentication cookie.
   - Example:
   ```
   runx --no-auth -- x11docker x11docker/check
   ```

## Troubleshooting
 - Docker might be configured not to allow sharing files from drive `C:` or other Windows partitions.
 ![image](https://miro.medium.com/max/700/1*8z5yjgdt6QynG8dR-Y9DpA.png)
   - Change docker settings to [allow access to drive `C:`](https://rominirani.com/docker-on-windows-mounting-host-directories-d96f3f056a2c) (or another partition specified with `--cachebasedir` or `--homebasedir`). 
     - x11docker creates cache files on drive `C:` that it shares with the container. You can specify another cache path with e.g. `--cachebasedir=D:/x11docker/cache`.
     - Same issue might occur with option `--home`. You can specify another home base folder with e.g. `--homebasedir=D:/x11docker/home`.


 - Firewall settings in Windows can cause issues for container applications accessing the X server. 
   If everything starts up without an obvious error, but no application window appears, have a look at ticket [#108](https://github.com/mviereck/x11docker/issues/108).
   ![Firewall](https://user-images.githubusercontent.com/6628437/52170408-c86a0d00-2749-11e9-8b73-ebc8801c3353.png)

 - To fix possible error message `Error response from daemon: error while creating mount source path: mkdir /host_mnt/c: file exists.` have a look at ticket [#104](https://github.com/mviereck/x11docker/issues/104).
 - Error messages like `./x11docker: line 2: $'\r': command not found` indicate a wrong line ending conversion from git. Run `dos2unix x11docker` once to fix it.