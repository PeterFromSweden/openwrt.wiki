## Openwrt v18.06.1   Telldus 2.1.2  
I used this method for my Netgear WNDR3700_v2  

## [Prerequisites](https://openwrt.org/docs/guide-developer/build-system/install-buildsystem)
Linux (I tested with Ubuntu 14 and 18) (virtual machine works fine)  
`sudo apt-get update`  
`sudo apt-get install build-essential subversion git-core libncurses5-dev zlib1g-dev gawk`  
`sudo flex quilt libssl-dev xsltproc libxml-parser-perl mercurial bzr ecj cvs unzip`  
  
## Checkout code
`cd ~`  
`git clone https://github.com/PeterFromSweden/openwrt.git`  
`cd openwrt`  
`git checkout --track origin/v18.06.1.telldus`  
  
## [Build](https://openwrt.org/docs/guide-developer/build-system/use-buildsystem)
_Ignore some original error from openwrt release, ERROR: please fix feeds/telephony/net/freeswitch/Makefile - see logs/feeds/telephony/net/freeswitch/dump.txt for details_  
`./scripts/feeds update -a`  
`./scripts/feeds install -a`  
`make menuconfig` Set target to build.  
`make defconfig`  
`make menuconfig` Set Utilites|telldus-core to M _(possibly 'Global build settings'|'Compile with full language support'?)_  
`make download`  
`make -j9`
  
## Copy to target
`find bin -name 'telldus*ipk'`  
`scp <path above> root@192.168.1.1:/root`  # Use your IP of router

## Login to target and install/configure
`ssh root@192.168.1.1`  
`opkg install telldus*ipk`  
`/etc/init.d/telldusd start`  
`cat /etc/tellstick.conf` [tellstick.conf](https://github.com/PeterFromSweden/openwrt/wiki/-etc-tellstick.conf) sample
## Get a prebuilt and skip everything above
[Telldus-core](https://drive.google.com/drive/folders/1JF_euemvxSa3BxpFWD-TzasbfdzOSYVR?usp=sharing)
WNDR3700v2 and others may use package mips24kc
***
Not up to date...
```
root@NETGEAR:~# opkg files telldus-core
Package telldus-core (2.1.2-1) is installed on root and has the following files:
/usr/lib/libtelldus-core.so.2.1.2
/usr/lib/libtelldus-core.so
/usr/sbin/telldusd
/usr/sbin/tdadmin
/usr/lib/libtelldus-core.so.2
/usr/share/telldus-core/helpers/udev.sh
/usr/bin/tdtool
/etc/udev/rules.d/05-tellstick.rules
/etc/tellstick.conf
/usr/include/telldus-core.h"  
```