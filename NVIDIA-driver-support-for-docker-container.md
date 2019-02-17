# NVIDIA driver
Proprietary closed source drivers from NVIDIA corporation need some manual setup and have some restrictions. Consider to use free `nouveau` driver instead.

The image needs the very same NVIDIA driver version in image as on host. You can install a driver version matching your host setup in image yourself. Note that this image will not be portable anymore. Alternatively x11docker can install NVIDIA driver during container startup.

Basically there a two ways that make sense.
 - End users can create a base image with NVIDIA driver. Other images base upon that. That is probably the best choice in performance and disk space usage for end users that want to set up several containerized applications for own use. 
   - Drawback of common base image: Every update of the NVIDIA driver needs a rebuild of all images. The automated installation by x11docker can avoid this drawback.
 - Developers who want to deploy images with OpenGL applications cannot provide images for all NVIDIA driver versions. But they can document the possibility to provide a matching NVIDIA driver in `~/.local/share/x11docker`. This is flexible and portable and does not need specific image setups (beside the dependencies on `xz` and `modprobe` in image).
   - Drawback: Automated install of NVIDIA driver slows down every container startup a bit.

For usage of NVIDIA GPU without x11docker look at [wiki: How to set up GPU hardware acceleration for docker containers.](https://github.com/mviereck/x11docker/wiki/Hardware-acceleration)

## Automated install of NVIDIA driver during container startup
x11docker can automatically install closed source nvidia drivers in container at every container startup. It gives some setup instructions and a probably matching download link in terminal output.
 - The image should contain `modprobe` (package `kmod`) and `xz`. (x11docker installs them if they are missing, but that slows down container startup.)
 - Find out installed NVIDIA driver version with:
   - `head -n1 </proc/driver/nvidia/version | awk '{ print $8 }'`
 - x11docker needs an installer file that matches the version on host. It must not be a `deb` or `rpm` package but an `NVIDIA_[...].run` file. Store it at one of the following locations:
   - `~/.local/share/x11docker` (current user only)
   - `/usr/local/share/x11docker` (system wide)
 - Look at [NVIDIA driver download page](https://http.download.nvidia.com/) or try the direct download link provided in x11docker terminal output.

## NVIDIA/nvidia-docker images
If your system is configured for [NVIDIA/nvidia-docker](https://github.com/NVIDIA/nvidia-docker), you can use the according images with x11docker adding docker run option `--runtime=nvidia`. Example:
```
x11docker --gpu -- --runtime=nvidia -- nvidia/cuda nvidia-smi
```

## Constraints
 - Hardware acceleration (option `--gpu`) with proprietary NVIDIA drivers will only work for insecure option `--hostdisplay` and for option `--xorg`. NVIDIA does not support Wayland that ist needed for some more advanced [x11docker X server options](https://github.com/mviereck/x11docker/wiki/X-server-and-Wayland-Options#attributes-of-x-server-and-wayland-options).
 - Closed source driver installation fails on image systems that are not based on `glibc`. This affects especially [Alpine](https://alpinelinux.org/) based images. NVIDIA corporation does not provide the source code that would allow you to use your hardware with different systems.