| Application | x11docker command |
| --- | --- |
| Xfce4 Terminal | `x11docker x11docker/xfce xfce4-terminal` |
| [Telegram messenger](https://telegram.org/) with persistant `HOME` for configuration storage | `x11docker --home xorilog/telegram` |
| Fractal generator [XaoS](https://github.com/patrick-nw/xaos) | `x11docker patricknw/xaos` |
| GLXgears with hardware acceleration | `x11docker --gpu x11docker/xfce glxgears` |
| Firefox with shared `Download` folder. | `x11docker --hostipc --sharedir $HOME/Downloads jess/firefox` |
| Chromium browser | `x11docker -- jess/chromium --no-sandbox` |
| [Tor browser](https://www.torproject.org/projects/torbrowser.html) | `x11docker jess/tor-browser` |
| VLC media player with shared Video folder and pulseaudio sound | `x11docker --pulseaudio --sharedir=$HOME/Videos jess/vlc` |
| [Kodi](https://kodi.tv/). For setup look at [ehough/docker-kodi](https://github.com/ehough/docker-kodi). | `x11docker --gpu erichough/kodi`. |
