The following describes the process it took me to install driver + CUDA SDK on my Ubuntu 16.04 LTS in March 2018. [this post](https://www.linkedin.com/pulse/installing-nvidia-cuda-80-ubuntu-1604-linux-gpu-new-victor) helped a lot (this wiki entry essentially follows it up to additions), and there were some additional things that I found useful. 

## 1. Preliminaries
Update system: 
~~~~
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get dist-upgrade -y
~~~~
make sure build essential is installed: 

~~~~
sudo apt-get install build-essential
apt-get install linux-image-extra-virtual
~~~~

## 2. Blacklist nouveau driver
nouveau is an open-source (non-proprietary) driver for nvidia cards used by default. To disable it: 
~~~~
echo -e "blacklist nouveau\nblacklist lbm-nouveau\noptions nouveau modeset=0\nalias nouveau off\nalias lbm-nouveau off\n" | sudo tee /etc/modprobe.d/blacklist-nouveau.conf
echo options nouveau modeset=0 | sudo tee -a /etc/modprobe.d/nouveau-kms.conf
sudo update-initramfs -u
~~~~
from [1]: reboot the computer and repeat step 1


## 3. Compatibility and linux source
Important: 

1. see on [latest cuda version](http://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#system-requirements) website the supported kernel for your linux version. 

2. your kernel version is given by the command `uname -r`

3. if the above is newer than the supported version, [you need to](https://askubuntu.com/questions/945403/how-to-downgrade-kernel-after-bad-update-16-04)
~~~~
sudo apt remove linux-image-x.x.x-xx-generic linux-headers-x.x.x-xx-generic
~~~~

4. install Linux source and headers for current kernel version: 
~~~~
apt-get install linux-source
apt-get source linux-image-$(uname -r)
apt-get install linux-headers-$(uname -r)
~~~~


## 4. Download CUDA
download from [NVIDIA website](http://www.nvidia.com/Download/index.aspx), or replace your version in: 
~~~~
wget https://developer.nvidia.com/compute/cuda/8.0/Prod2/local_installers/cuda_8.0.61_375.26_linux-run﻿ ﻿
~~~~

## 5. Shutdown X server
The above ([window system](https://en.wikipedia.org/wiki/X_Window_System)) needs to be disabled to install graphics drivers. Here two things hold. First, it apparently can be disabled using

1. Ctrl + Alt + F1, login using credentials

2. `sudo service lightdm stop`

More generally, it might be worth [setting the runlevel](https://askubuntu.com/questions/788323/change-runlevel-on-16-04) so that after restart, Ubuntu does not attempt to load graphical interface by default (in case there's any problem with that). To change the current runlevel: 
~~~~
sudo systemctl isolate multi-user.target
~~~~
will turn off graphical display (and you will need to switch and log on to a terminal e.g. Ctrl+Alt+F1). 
~~~~
sudo systemctl set-default multi-user.target
~~~~
will, well, set the default (for next restart). 
~~~~
sudo systemctl isolate graphical.target
~~~~
will turn the graphical interface back on. 

## Run installation 
﻿sudo sh cuda_8.0.61_375.26_linux.run --override --no-opengl-lib

## Remarks
This is not finished. Before installing also need to disable secure boot. See in [1]

## Additional Links
[1] [Installing Nvidia CUDA 8.0 on Ubuntu 16.04 for Linux GPU Computing (New Troubleshooting Guide)](https://www.linkedin.com/pulse/installing-nvidia-cuda-80-ubuntu-1604-linux-gpu-new-victor)

[2] [Installing NVIDIA drivers in ubuntu](http://www.linuxandubuntu.com/home/how-to-install-latest-nvidia-drivers-in-linux)

[3] [Changing Ubuntu runlevel](https://askubuntu.com/questions/788323/change-runlevel-on-16-04)
