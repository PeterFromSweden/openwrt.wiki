# Openwrt v18.06.1 / Telldus 2.1.1
I used this method for my Netgear WNDR3700_v2  

## Checkout code
`cd ~`  
`git clone git@github.com:PeterFromSweden/openwrt.git`  
`cd openwrt`  
`git checkout --track origin/v18.06.1.telldus`  
  
## [Build](https://openwrt.org/docs/guide-developer/build-system/use-buildsystem)
`./scripts/feeds update -a`  
`./scripts/feeds install -a`  
`make menuconfig` Set target (Some package error will be there, ignore)  
`make defconfig`  
`make menuconfig` Set 'Global build settings'|'Compile with full language support', Utils|Telldus, argp-standalone 
???????????????? (depends has to be checked before telldus appears?!? depends used wrong?)  
`make download`  
`make -j9`
  
## Copy to target
find . -name 'telldus*ipk'  
scp <path above> root@192.168.1.1  # IP of router

PROBLEM: /etc/init.d/telldusd and /etc/tellstick.conf missing!  
root@NETGEAR:~# opkg files telldus-core
Package telldus-core (2.1.1-1) is installed on root and has the following files:
/usr/lib/libtelldus-core.so.2.1.1
/usr/lib/libtelldus-core.so
/usr/sbin/telldusd
/usr/sbin/tdadmin
/usr/lib/libtelldus-core.so.2
/usr/share/telldus-core/helpers/udev.sh
/usr/bin/tdtool
/etc/udev/rules.d/05-tellstick.rules
/etc/tellstick.conf
/usr/include/telldus-core.h
