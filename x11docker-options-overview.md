```
x11docker: Run GUI applications and desktop environments in docker.
           Avoids X security leaks using additional X servers.
           Container user is same as host user to avoid root in container.
           Default docker container capabilities are dropped.
           Wayland support included. Published under MIT license.

Usage:
To run a docker image with new X server (auto-choosing X server):
  x11docker [OPTIONS] IMAGE [COMMAND]
  x11docker [OPTIONS] -- "[DOCKER_RUN_OPTIONS]" IMAGE [COMMAND [ARG1 ARG2 ...]]
To run a host application on a new X server:
  x11docker [OPTIONS] --exe COMMAND
  x11docker [OPTIONS] --exe -- COMMAND [ARG1 ARG2 ...]
To run only a new empty X server:
  x11docker [OPTIONS]
To run a HTML5 web application (needs package websockify):
  Example:
    read Xenv < <(x11docker --xdummy  x11docker/lxde pcmanfm)
    echo $Xenv && export $Xenv
    xpra start $DISPLAY --use-display --html=on --bind-tcp=localhost:14500
  (In your browser go to adress:  http://localhost:14500
   Further infos at https://xpra.org/trac/wiki/Clients/HTML5 ).

 * The new X server will be terminated once dockered application is closed.
 * On systems without a root password like Ubuntu, use option '--sudo'.
 * x11docker is designed to run images only. New containers will be discarded.
 * Doesn't have dependencies inside of docker images 
   (except for special options --gpu, --pulseaudio and --dbus).

Dependencies: 
  Depending on chosen options, x11docker needs some packages to be installed. 
  It will check for them on startup and show messages if some are missing. 
  List of possibly needed packages:
  more important: 
      xpra xserver-xephyr weston xwayland xdotool xvfb
  less important: 
      xclip pulseaudio kwin nxagent xdpyinfo
  least important:
      xserver-xorg-legacy xserver-xorg-video-dummy

Options:
     --help            display this message and exit
 -e, --exe             execute host application on new X server (no docker)
     --xonly           only create empty X server (default for no image name)
 
X server options: 
     --auto            auto choose X server for docker applications (default)
                       (regards options --wm and --gpu. If --wm=none, a desktop
                       environment in container is assumed.)
 -a, --xpra            use xpra to show application windows on host display
                       (needs package 'xpra' to be installed. On Ubuntu 16.04 
                       also package 'xvfb'). If option --wm is given, xpra runs 
                       in desktop mode like --xephyr.
 -y, --xephyr          use Xephyr to show desktops in a window on host display
                       (needs package 'xserver-xephyr' to be installed)
 -A, --xpra-xwayland   use xpra to show single applications using Xwayland.
                       Supports options --gpu and --scale. (Needs 'xpra' and 
                       'xwayland', on X also 'weston' and 'xdotool') If option
                       --wm is given, xpra runs in desktop mode like --xephyr.
 -Y, --weston-xwayland similar to --xephyr, but support of option --gpu.
                       Uses Weston with Xwayland. Runs as nested server
                       in X or on its own from console. (Needs packages 'weston'
                       and 'xwayland' to be installed.)
 -h, --hostdisplay     share host display :0, QUITE BAD CONTAINER ISOLATION.
                       Discouraged, use with full trusted images only.
                       Least overhead of all X server usage variations.
 -x, --xorg            use new core Xorg server. Runs from console.
                       On Ubuntu 16.04 you need package xserver-xorg-legacy.
                       Edit file '/etc/X11/Xwrapper.conf' and 
                       replace line:        allowed_users=console
                       with lines           allowed_users=anybody
                                            needs_root_rights=yes
                       (This allows to start from within X, too.)
 
special X servers:
 -n, --nxagent         seamless like --xpra if --wm is empty or not given,
                       windowed like --xephyr if --wm is given or 'none'.
                       (Needs nxagent to be installed.) (experimental)
 -X, --xwayland        use Xwayland, needs a running Wayland compositor.
                       (Needs 'xwayland' to be installed.)
     --kwin-xwayland   like --weston-xwayland, but using kwin_wayland
 -N, --kwin-native     Seamless X and Wayland together. Experimental.
     --xdummy          invisible X server. (needs 'xserver-xorg-video-dummy')
     --xvfb            invisible X server. (needs 'xvfb')
                       --xdummy and --xvfb can be used for custom access,
                       for example with xpra and/or ssh. They include
                       option --showenv.
                       Along with option --gpu, an invisible setup with Weston,
                       Xwayland and xdotool is used (instead of Xdummy or Xvfb) 
                       
No X server at all:
 -W, --weston          Weston without X for pure Wayland applications.
                       Runs in X or from console. (Needs package weston.)
 -H, --hostwayland     Share host Wayland without X for pure Wayland apps.
                       (Needs already running Wayland compositor.)
                       (Can be combined with --hostdisplay.)
 -K, --kwin            KWin without X for pure Wayland applications.
                       Runs from X or from console. (Needs kwin_wayland.)
     --nothing         Do not provide any X or wayland server
     
Host window manager and container desktop environment:
 -w, --wm COMMAND      host window manager to use.
                       If COMMAND=auto or 'm', autodetect a host wm.
                       Usefull f.e to run single applications in Xephyr.
                       If COMMAND=none or 'n', don't use a host wm, but assume
                       a desktop environment in image (influences --auto).
 -d, --desktop         use windowed desktop mode (influences --auto).
                       (setting option --wm=none has the same effect).

Screensize and related options:
 -f, --fullscreen      run Xephyr, nxagent or Weston in fullscreen mode.
     --size XxY        set Xephyr, Weston or KWin screen size (f.e. 800x600).
 -r, --resizeable      make Xephyr window resizeable (Note: some window
                       managers/desktops won't like this and may misbehave).
 -l, --scale N         scale factor N for xpra or Weston. 
                       Allowed for --xpra and --xpra-xwayland: 0.25 ... 8.0.
                       Allowed for --weston and --weston-xwayland: 1...9.
                       (Mismatching font sizes can be adjusted with --dpi).
     --rotate N        Rotate display (--xorg, --weston and --weston-xwayland)
                       Allowed values: 0, 90, 180, 270, flipped, flipped-90,
                       flipped-180, flipped-270  (flipped = mirrored).
     --dpi N           dpi value (dots per inch) to submit to clients.
                       Influences font size of some applications.
     --output-count N  Count of outputs for Weston, KWin or Xephyr. Default: 1
                       Simulates multiple monitors. (experimental)

User, shared folders, GPU, clipboard and sound options:
     --user N          Create container user N (N=name or N=uid). Default: 
                       same as host user. N can also be an unknown user id.
                       You can specify a group id with N being 'user:gid'.
 -m, --home            use a host folder ~/x11docker/imagename as home folder
                       in container. (Note: docker user namespaces will
                       be disabled if configured, currently not supported.)
     --homedir DIR     specify custom host folder DIR for option --home.
     --sharedir DIR    share host folder DIR with r/w access at same location.
                       (can be specified multiple times for multiple folders).
 -c, --clipboard       share clipboard between X servers (works best with xpra.
                       Most other X servers need xclip to be installed).
 -p, --pulseaudio      enable sound with pulseaudio over tcp. Needs
                       pulseaudio to be installed on host and in image.
 -g, --gpu             Hardware accelerated OpenGL rendering. Shares files in
                       /dev/dri. Works with all X and Wayland options except
                       --xpra --xephyr, --nxagent and --xdummy.
                       Needs MESA/OpenGL to be installed in image.
                       Degrades container isolation. Container access to GPU.
                       
Advanced options:
     --no-entrypoint   disable ENTRYPOINT in image to allow other commands, too
 -o, --no-xhost        disable any access to host X server granted by xhost
 -E, --waylandenv      set some environment variables summoning some toolkits
                       to use Wayland. (GTK3 QT5 Clutter SDL Elementary Evas)
 -b, --dbus            start image command with dbus-launch.
                       (often needed for QT5 applications running on Wayland)
                       (needs dbus-x11 to be installed in image)
     --env VAR=value   set custom environment variable VAR=value
 -v, --verbose         be verbose
     --silent          do not show any terminal messages
     --stdout          show stdout of image command
     --stderr          show stderr of image command
     --pw FRONTEND     choose frontend for password prompt. Possible FRONTEND:
                     pkexec su sudo gksu gksudo lxsu lxsudo kdesu kdesudo none

Developer options:
     --sudouser        sudo without password for container user (testing only,
                       severe reduction of default x11docker security).
     --hostuser USER   run X (and container user) as user USER. Default is
                       result of $(logname). (x11docker needs to run as root).
     --showenv         echo $DISPLAY, $XAUTHORITY and $WAYLAND_DISPLAY.
 -S, --sharewayland    share Wayland socket and WAYLAND_DISPLAY.
     --westonini FILE  custom weston.ini for --weston and --weston-xwayland.
     --cachedir DIR    custom cache folder. (Default: $HOME/.cache/x11docker)
     --xhost STR       set "xhost STR" on new X server (see 'man xhost').
                       (Use with care. '--xhost +' allows access for everyone).
     --no-auth         disable cookie authentication (testing purposes only)
     --trusted         Use trusted cookies for --hostdisplay and --kwin-native
 -   --untrusted       create untrusted cookies. Restricts X access. 
                       Default for --hostdisplay and --kwin-native to avoid
                       MIT-SHM errors. Avoids keylogging with --hostdisplay.
                       If --gpu is set, --trusted is used.
     --vt N            use vt / tty N (affects --xorg, --xdummy, --xpra)
     --display N       use display number N
     --ps              preserve container on exit.
     --ipc             set docker run option --ipc=host, BREAKS ISOLATION.
                       share host interprocess communication and shared memory.
                       Allows MIT-SHM extension.
     --net             set docker run option --net=host, BREAKS ISOLATION.
                       share host network stack including dbus communication.
     --cap-default     allow default docker container capabilities.
                       Disables contaier security hardening normally done with
                        '--cap-drop=ALL --security-opt=no-new-privileges'
     --rw              Allow read/write access to container root filesystem
                       (default for --user=root and --sudouser)

Options not starting docker or X server:
     --license         show license of script (MIT) and exit
     --starter         create starter on desktop and exit
     --orphaned        cleanup check for orphaned containers and cache files

Installation options   (needs root permissions):
     --install         install x11docker and x11docker-gui on your system
                       (uses /usr/bin, creates xdg icon and desktop entry,
                       creates /usr/share/doc/x11docker for readme and license)
     --update          update x11docker with latest version from github
     --remove          remove x11docker from your system
     
Weaknesses / ToDo:
 - If docker daemon runs with --selinux-enabled, it is disabled for x11docker 
   containers as it inhibits access to X unix socket.
   Compare: http://www.projectatomic.io/blog/2015/06/using-volumes-with-docker-can-cause-problems-with-selinux/
 - User namespace remapping has limited support and is disabled for 
   options --home and --homedir.

x11docker version: 3.6.1
Please report issues at https://github.com/mviereck/x11docker
```
