## How to build SUSIbian image

This script is just tested on a Raspberry Pi board. It is not tested in virtual machine running on a x86 host. But I (@hongquan) don't believe that it is reliable. To avoid any potential error, this RPi should be in fresh state, has just installed Raspbian Lite, and the prerequisite softwares listed in [`README`](https://github.com/fossasia/pi-gen#dependencies).

Now are the steps: 

- Clone this repo, checkout the `susi` branch.
- Navigate to newly created `pi-gen` folder.
- Create a text file, named `config`.
- In this _config_ file, put this line:
```
IMG_NAME=SUSIbian
```
- If you know that you will run this script many times, again and again, you should setup an [APT Cacher](https://help.ubuntu.com/community/Apt-Cacher-Server) (`sudo apt install apt-cacher-ng`) on the same RPi, or on other machine in the same LAN network, to save download time for the next run. If you have APT Cacher, put one more line to _config_ file:

```
APT_PROXY=http://localhost:3142
```
- Attach _ReSpeaker 2-Mics Pi HAT_ to your Raspberry Pi. Note that, because the ReSpeaker installation script will check for the presence of the card before installing driver, it is strongly recommended  to attach ReSpeaker card.

- Run `sudo ./build.sh`

The image, if built successfully, will be in `deploy` and _work/export-images_ subfolders.

Currently, the image is compressed in _zip_ file (to serve Windows user). But in the future, I will make it compressed as `img.xz` file. This `xz` format has advantage that the flash tool can use it without prior decompressing.