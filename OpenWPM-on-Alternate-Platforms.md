OpenWPM is only officially supported on Ubuntu 16.04 and 18.04. Although we don't currently have the bandwidth to support other platforms, other research groups have has success running OpenWPM on platforms other than Ubuntu. Please let us know if you're able to run OpenWPM on an unsupported platform and which changes were necessary to do so!

Fedora
======

OpenWPM has been successfully installed and run on Fedora 25. The only change from the Ubuntu procedure is the installation of system dependencies. Fedora requires a few extra dependencies and has a few different package names. As of February 7th, 2017 you can replace the follow line of `install.sh`:
```
apt-get install -y firefox htop git python-dev libxml2-dev libxslt-dev libffi-dev libssl-dev build-essential xvfb libboost-python-dev libleveldb-dev libjpeg-dev
```
with
```
dnf install firefox htop git python-devel libxml2-devel libxslt-devel libffi-devel openssl-devel gcc gcc-c++ kernel-devel xorg-x11-server-Xvfb boost-python-devel leveldb-devel libjpeg-devel
```

MacOS
=====

We have some developer support for macOS. See [Running OpenWPM natively on macOS](https://github.com/mozilla/OpenWPM/wiki/Running-OpenWPM-natively-on-macOS) for more info.