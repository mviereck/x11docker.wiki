```
x11docker: Create a new X server & run GUI applications and desktop
         environments in docker and show them on your display.
         Useful to avoid security issues concerning X forwarding.
         Doesn't have dependencies inside of docker images (except for
         special options --gpu, --pulseaudio and --dbus).
         Wayland support included.
         GPU hardware accelerated OpenGL with option --gpu.
         Pulseaudio sound with option --pulseaudio.
         Clipboard exachange with option --clipboard.

Usage:
To run a docker image with new X server (auto-choosing X server option):
  x11docker [OPTIONS] IMAGE [COMMAND]
  x11docker [OPTIONS] -- "[DOCKER_RUN_OPTIONS]" IMAGE [COMMAND [ARG1 ARG2 ...]]
To run a host application on a new X server:
  x11docker [OPTIONS] --exe COMMAND
  x11docker [OPTIONS] --exe -- COMMAND [ARG1 ARG2 ...]
To run only a new empty X server:
  x11docker [OPTIONS]

 * The new X server will be terminated once dockered application is closed.
 * On systems without a root password like Ubuntu, use option '--sudo'.
 * x11docker is designed to run images only. New containers will be discarded.

Dependencies:
  Depending on chosen options, x11docker needs some packages to be installed.
  It will check for them on startup and show messages if some are missing.
  List of possibly needed packages:
  more important:
      xpra xserver-xephyr weston xwayland xdotool
  less important:
      xclip pulseaudio xserver-xorg-legacy xserver-xorg-video-dummy kwin

Options:
     --help            display this message and exit
     --license         show license of script (MIT) and exit
 -w, --wm=COMMAND      host window manager to use. If COMMAND is 'auto' or 'm',
                       x11docker will try to autodetect an installed one.
 -e, --exe             execute host application on new X server (no docker)
     --xonly           only create new empty X server

X server options:
     --auto            auto choose X server for docker applications (default)
 -a, --xpra            use xpra to show application windows on display :0
                       (needs package 'xpra' to be installed.
                       On Ubuntu 16.04 also package 'xvfb')
 -y, --xephyr          use Xephyr to show desktops in a window on display :0
                       (needs package 'xserver-xephyr' to be installed)
 -A, --xpra-xwayland   use xpra to show single applications using Xwayland
                       (needs xpra and xwayland, on X also weston and xdotool)
 -Y, --weston-xwayland use Wayland weston with Xwayland. Runs as nested server
                       in X or on its own from console. Needs packages 'weston'
                       and 'xwayland' to be installed.
 -h, --hostdisplay     share host display :0, DEGRADES CONTAINER ISOLATION.
                       Discouraged, use with fully trusted images only.
                       Least overhead of all X server usage variations.
                       Rendering glitches due to MIT-SHM RAM access errors
                       can be avoided with options --untrusted or --ipc.
 -x, --xorg            use new core Xorg server, Runs from console.
                       On Ubuntu 16.04 you need package xserver-xorg-legacy.
                       Edit file '/etc/X11/Xwrapper.conf' and
                       replace line:        allowed_users=console
                       with lines           allowed_users=anybody
                                            needs_root_rights=yes
                       (This allows to start from within X, too!)
 -n, --nxagent         seamless like --xpra if --wm is empty or not given,
                       windowed like --xephyr if --wm is given or 'none'.
                       Needs nxagent to be installed.

special X servers:
 -X, --xwayland        use Xwayland, needs a running wayland compositor.
                       Needs 'xwayland' to be installed.
     --kwin-xwayland   like --weston-xwayland, but using kwin_wayland
 -N, --kwin-native     similar to --kwin-xwayland, but uses builtin xwayland
                       of kwin_wayland. Needs option --untrusted or --ipc
                       to avoid MIT-SHM errors. Experimental, testing purposes.
     --xdummy          invisible X server for custom setups of VNC, xpra
                       or network access. Needs package 'xvfb' or
                       'xserver-xorg-video-dummy'

No X server at all:
 -W, --weston          Weston without X for pure Wayland applications.
                       Runs in X or from console. Needs package weston.
 -H, --hostwayland     Share host Wayland without X for pure Wayland apps.
                       (Needs already running Wayland compositor)
 -K, --kwin            KWin without X for pure Wayland applications.
                       Runs from X or from console. Needs package kwin.
     --nothing         Do not provide any X or wayland server

Screensize options:
 -f, --fullscreen      run Xephyr, nxagent or Weston in fullscreen mode.
     --size XxY        set Xephyr, Weston or KWin screen size (f.e. 800x600).
 -r, --resizeable      make Xephyr window resizeable (Note: some window
                       managers/desktops won't like this and may misbehave).
 -l, --scale N         scale factor N for xpra or weston.
                       Allowed for --xpra and --xpra-xwayland: 0.25 ... 8.0.
                       Allowed for --weston and --weston-xwayland: 1...9.
                       (Mismatching font sizes can be adjusted with --dpi).
     --rotate N        Rotate display (--weston and --weston-xwayland only)
                       Allowed values: 0, 90, 180, 270, flipped, flipped-90,
                       flipped-180, flipped-270  (flipped = mirrored).
     --dpi N           dpi value (dots per inch) to submit to clients.

User and homedir options:
 -u, --hostuser        create a user in container similar to host user
                       (same UID, same GID, same name)
                       Recomended for all use cases, improves security.
 -U, --sudouser        same as '--hostuser', but container user gains root
                       permissions per sudo without password
 -m, --home            share folder ~/x11docker/Imagename in host home folder
                       with created container.

GPU, clipboard and sound options:
 -c, --clipboard       share clipboard between X servers (works best with xpra.
                       Most other X servers need xclip to be installed)
 -p, --pulseaudio      enable sound with pulseaudio over tcp. Needs
                       pulseaudio to be installed on host and in image
 -g, --gpu             Hardware accelerated OpenGL rendering. Shares files in
                       /dev/dri. Works with all X and Wayland options except
                       --xpra, --nxagent and --xdummy. --xephyr has limited
                       benefit. Needs MESA/OpenGL to be installed in image.
                       Degrades container isolation, container access to GPU.
Advanced options:
 -E, --waylandenv      set some environment variables summoning some toolkits
                       to use Wayland. (GTK QT Clutter SDL Elementary Evas)
 -d, --dbus            start image command with dbus-launch (often needed
                       for QT5 applications running on Wayland)
                       (needs dbus-x11 to be installed in image)
 -s, --sudo            use 'sudo' to run 'su -c docker ...' (Ubuntu special)
 -P, --no-password     don't ask for root password
 -o, --no-xhost        disable any access to host X server granted by xhost
 -t, --untrusted       create untrusted cookies. Restricts X access, avoids
                       keylogging with --hostdisplay, but some applications
                       will crash. OpenGL does not work.
     --starter         create starter on desktop and exit
     --orphaned        check for non-removed containers and left cache files
                       possibly owned by root and created by docker
 -v, --verbose         be verbose

Developer options:
     --showenv         echo $DISPLAY, $XAUTHORITY and $WAYLAND_DISPLAY
     --env VAR=value   set custom environment variable VAR=value
 -S, --sharewayland    share Wayland socket and WAYLAND_DISPLAY
     --vt N            use vt / tty N
     --display N       use display number N
     --ps              preserve container on exit (as a default, x11docker sets
                       docker run option '--rm' to remove created container)
     --root            allow root to run x11docker. Default: No
                       (A new X server should not run with root privileges)
     --cache           don't delete cache files on exit (including logs)
     --xhost+          set "xhost +" on new X server (testing purposes only)
     --no-auth         disable cookie authentication (testing purposes only)
     --ipc             set docker run option --ipc=host, BREAKS ISOLATION
                       share host interprocess communication and shared memory.
     --net             set docker run option --net=host, BREAKS ISOLATION
                       share host network stack including dbus connections

Installation options  (needs root permissions):
     --install        install x11docker (and x11docker-gui) on your system
                      (uses /usr/local/bin) (creates icon and desktop entry)
                      (creates /usr/share/doc/x11docker for readme and license)
     --update         update x11docker with latest version from github
     --remove         remove x11docker from your system

x11docker version: 3.2.1
x11docker website: https://github.com/mviereck/x11docker
```