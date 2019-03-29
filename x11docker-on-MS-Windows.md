# x11docker on MS Windows
x11docker can run natively on MS Windows electively in one of:
 - [MSYS2](https://www.msys2.org/)
 - [Cygwin](https://www.cygwin.com/) 
 - [WSL (Windows subsystem for Linux)](https://docs.microsoft.com/en-us/windows/wsl/about)

Although it basically works, it misses some features available on Linux and cannot be guaranteed to be as reliable as on Linux. However, running in a Linux VM instead of running natively on Windows is fully supported.

## X server
x11docker needs an X server on MS Windows. Recommended: `VcXsrv.exe` (option `--vcxsrv`).
 - Install X server [`VcXsrv`](https://sourceforge.net/projects/vcxsrv/) on Windows into `C:/Program Files/VcXsrv`.
 - Alternative for Cygwin users: X server `Xwin` (option `--xwin`). Install `xinit` package in Cygwin.

## Sound
For sound with option `--pulseaudio` install Cygwin in `C:/cygwin64` with package `pulseaudio`. x11docker uses it for MSYS2 and WSL, too.

## Troubleshooting
 - Error messages like `./x11docker: line 2: $'\r': command not found` indicate a wrong line ending conversion from git. Run `dos2unix x11docker`.
 - Firewall settings in Windows can cause issues for container applications accessing the X server. 
   If everything starts up without an obvious error, but no application window appears, look at issue [#108](https://github.com/mviereck/x11docker/issues/108).

## Constraints
Not all x11docker options are implemented on MS Windows. E.g. `--webcam` and `--printer` do not work.
