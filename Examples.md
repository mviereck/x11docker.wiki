| Application | x11docker command |
| --- | --- |
| Xfce4 Terminal | `x11docker x11docker/xfce xfce4-terminal` |
| [Telegram messenger](https://telegram.org/) with persistant <br> `HOME` for configuration storage | `x11docker --home xorilog/telegram` |
| Fractal generator [XaoS](https://github.com/patrick-nw/xaos) | `x11docker patricknw/xaos` |
| GLXgears with hardware acceleration | `x11docker --gpu x11docker/xfce glxgears` |
| Firefox with shared `Download` folder. | `x11docker --hostipc --sharedir $HOME/Downloads jess/firefox` |
| Chromium browser | `x11docker -- jess/chromium --no-sandbox` |
| [Tor browser](https://www.torproject.org/projects/torbrowser.html) | `x11docker jess/tor-browser` |
| VLC media player with shared Video folder <br> and Pulseaudio sound | `x11docker --pulseaudio --sharedir=$HOME/Videos jess/vlc` |
| [Kodi](https://kodi.tv/). For setup look at [ehough/docker-kodi](https://github.com/ehough/docker-kodi). | `x11docker --gpu erichough/kodi`. |

| Desktop | x11docker command |
| --- | --- |
| FVWM (based on [alpine](https://alpinelinux.org/), 22.5 MB) | `x11docker --desktop x11docker/fvwm` |
| fluxbox (based on debian, 87 MB) | `x11docker --desktop x11docker/fluxbox` |
| [Lumina](https://lumina-desktop.org) (based on [Void Linux](https://www.voidlinux.org/))| `x11docker --desktop x11docker/lumina` |
| LXDE | `x11docker --desktop x11docker/lxde` |
| LXQt | `x11docker --desktop x11docker/lxqt` |
| Xfce | `x11docker --desktop x11docker/xfce` |
| [CDE Common Desktop Environment](https://en.wikipedia.org/wiki/Common_Desktop_Environment) | `x11docker --desktop --systemd --cap-default x11docker/cde` |
| Mate | `x11docker --desktop x11docker/mate` |
| Enlightenment (Based on [Void Linux](https://www.voidlinux.org/)) | `x11docker --desktop --gpu --runit x11docker/enlightenment` |
| [Trinity](https://www.trinitydesktop.org/) (successor of KDE 3) | `x11docker --desktop x11docker/trinity` |
| Cinnamon | `x11docker --desktop --gpu --dbus-system x11docker/cinnamon` |
| [deepin](https://www.deepin.org/en/dde/) | `x11docker --desktop --gpu --systemd x11docker/deepin` |
| [LiriOS](https://liri.io/) | `x11docker --desktop --gpu lirios/unstable` |
| KDE Plasma | `x11docker --desktop --gpu x11docker/plasma` |
| KDE Plasma as nested Wayland compositor | `x11docker --hostdisplay --gpu x11docker/plasma startplasmacompositor` |
| LXDE desktop with wine and PlayOnLinux <br> and  a persistent `HOME` folder to preserve <br> installed Windows applications, with <br> Pulseaudio sound and hardware acceleration | `x11docker --desktop --home --pulseaudio --gpu x11docker/lxde-wine` |
