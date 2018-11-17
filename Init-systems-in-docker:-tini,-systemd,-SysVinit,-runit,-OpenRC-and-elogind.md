# Init in docker container
x11docker supports several init systems as PID 1 in container. Init in container solves the [zombie reaping issue](https://blog.phusion.nl/2015/01/20/docker-and-the-pid-1-zombie-reaping-problem/).

## tini
As default, x11docker uses `/usr/bin/docker-init` that is [tini](https://github.com/krallin/tini) with docker run option `--init`.
 - You can disable init in container with option `--no-init`. 
 - On some distributions `/usr/bin/docker-init` is missing in docker package. Compare [#23](https://github.com/mviereck/x11docker/issues/23#issuecomment-386817295). 
   To provide a replacement, download `tini-static` from https://github.com/krallin/tini and store it at one of following locations:
   - `~/local/share/x11docker`
   - `/usr/local/share/x11docker`

Example installation code:
```
mkdir -p ~/.local/share/x11docker
cd ~/.local/share/x11docker
wget https://github.com/krallin/tini/releases/download/v0.18.0/tini-static
chmod +x tini-static
```
      
## systemd, SysVinit, runit, OpenRC
x11docker sets up the init system to run desired command. No special setup is needed beside installing the init system in image. Installing `dbus` in image is recommended.
 - `--systemd`: [systemd](https://wiki.debian.org/systemd) in container.
   - To get a faster startup, it helps to look for services that fail to start in container and to mask them in image with `systemctl mask servicename`.
   - Tested with fedora, debian and Arch Linux images. Debian 10 images run well; debian 9 images additionally need insecure option `--sys-admin`.
   - Image example based on debian buster: [x11docker/cinnamon](https://hub.docker.com/r/x11docker/cinnamon/)
 - `--runit`: [runit](https://wiki.voidlinux.org/Runit) in container.
   - For a bit faster startup, failing services can be disabled by deleting their softlinks in `/etc/runit/runsvdir/default`.
   - Image examples based on [Void Linux](https://www.voidlinux.org/): [x11docker/enlightenment](https://hub.docker.com/r/x11docker/enlightenment/) and [x11docker/lumina](https://hub.docker.com/r/x11docker/lumina/).
 - `--openrc`: [OpenRC](https://wiki.gentoo.org/wiki/OpenRC) in container.
   - cgroup usage possible with option `--sharecgroup`.
   - Image example based on [Alpine Linux](https://alpinelinux.org/): [x11docker/fvwm](https://hub.docker.com/r/x11docker/fvwm/)
 - `--sysvinit`: [SysVinit](https://wiki.archlinux.org/index.php/SysVinit) in container.
   - Tested with [devuan](https://devuan.org/) images from [gitlab/paddy-hack](https://gitlab.com/paddy-hack/devuan/container_registry).

## elogind
x11docker automatically supports [`elogind`](https://github.com/elogind/elogind) in container with init system options `--dbus-system`, `--sysvinit`, `--runit` and `--openrc`. Set option `--sharecgroup` to allow `elogind` in container.
 - If your host does not run with `elogind` (but e.g. with `systemd`), x11docker needs an elogind cgroup mountpoint at `/sys/fs/cgroup/elogind`. Run x11docker with root privileges to automatically create it.
 - Same goes for `elogind` on host and `systemd` in container; a cgroup mountpoint for `systemd` must be created. x11docker does this automatically if it runs as root.
 - If you want to manually set up cgroup:
   - Create elogind cgroup mountpoint on a systemd host:
```
mount -o remount,rw cgroup /sys/fs/cgroup  # remove write protection
mkdir -p /sys/fs/cgroup/elogind
mount -t cgroup cgroup /sys/fs/cgroup/elogind -o none,name=elogind
mount -o remount,ro cgroup /sys/fs/cgroup  # restore write protection
```
   - Create a systemd cgroup mountpoint on an elogind host:
```
mkdir -p /sys/fs/cgroup/systemd
mount -t cgroup cgroup /sys/fs/cgroup/systemd -o none,name=systemd
```
