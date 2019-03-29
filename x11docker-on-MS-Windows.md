## x11docker on MS Windows
x11docker can run natively on MS Windows in [MSYS2](https://www.msys2.org/), [Cygwin](https://www.cygwin.com/) 
and [WSL (Windows subsystem for Linux)](https://docs.microsoft.com/en-us/windows/wsl/about).
Although it basically works, it misses some features available on Linux and cannot be guaranteed to be as reliable as on Linux.
However, running in a Linux VM instead of running natively on Windows is fully supported.
Setup:
 - Install X server [`VcXsrv`](https://sourceforge.net/projects/vcxsrv/) on Windows into `C:/Program Files/VcXsrv` (option `--vcxsrv`).
   - Alternative: Cygwin provides X server `Xwin` (option `--xwin`). Install `xinit` package in Cygwin. Can be used in Cygwin only.
 - For sound with option `--pulseaudio` install Cygwin in `C:/cygwin64` with package `pulseaudio`. It works for MSYS2 and WSL, too.
 - Error messages like `./x11docker: line 2: $'\r': command not found` indicate a wrong line ending conversion from git. Run `dos2unix x11docker`.
 - Not all x11docker options are implemented on MS Windows. E.g. `--webcam` and `--printer` do not work.
 - Firewall settings in Windows can cause issues for container applications accessing the X server. 
   If everything starts up without an obvious error, but no application window appears, look at issue [#108](https://github.com/mviereck/x11docker/issues/108).

