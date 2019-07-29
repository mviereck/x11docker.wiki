# x11docker on MS Windows
x11docker can run natively on MS Windows electively in one of:
 - [WSL (Windows subsystem for Linux)](https://docs.microsoft.com/en-us/windows/wsl/about)
 - [Cygwin](https://www.cygwin.com/) 
 - [MSYS2](https://www.msys2.org/)

x11docker on MS Windows provides basic functionality, but misses some features available on Linux. E. g. `--webcam`, `--pulseaudio` and `--printer` do not work. However, running in a Linux VM instead of running natively on Windows is fully supported.

## Installation
 - To install x11docker in one of MSYS2, Cygwin or WSL follow the general [installation instructions](https://github.com/mviereck/x11docker#installation). 
   - For the [shortest way](https://github.com/mviereck/x11docker#shortest-way-for-first-installation) you might need to install `curl` first.
 - Provide an X server to allow graphical Linux applications.

### X server
x11docker needs an X server on MS Windows.
 - In Cygwin it is enough to install packages `xinit` and `xauth` using the Cygwin installer. Example:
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
 - To fix possible error message `Error response from daemon: error while creating mount source path: mkdir /host_mnt/c: file exists.` have a look at ticket [#104](https://github.com/mviereck/x11docker/issues/104).
 - Error messages like `./x11docker: line 2: $'\r': command not found` indicate a wrong line ending conversion from git. Run `dos2unix x11docker` once to fix it.
 - Firewall settings in Windows can cause issues for container applications accessing the X server. 
   If everything starts up without an obvious error, but no application window appears, have a look at ticket [#108](https://github.com/mviereck/x11docker/issues/108).
   ![Firewall](https://user-images.githubusercontent.com/6628437/52170408-c86a0d00-2749-11e9-8b73-ebc8801c3353.png)