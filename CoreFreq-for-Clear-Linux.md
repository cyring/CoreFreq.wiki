# Clear Linux Installation
## Clear Linux Project
* Download the Clear Linux OS Server [ISO image](https://clearlinux.org/downloads)
## Prepare
* VM [ Clear Linux ]
* HOST [ Arch Linux ]
* Hard disk of **`40` GB** minimum space size for the Clear Linux Kernel bundle
  * _Base is requiring `2.5` GB and Kernel bundle `29` GB_
```sh
qemu-img create clearlinux.img 40G
qemu-system-x86_64 -cpu EPYC-v3 -smp 4 -m 4096 -cdrom clear-33590-live-server.iso clearlinux.img
```
## Boot
* Run the Clear Linux installer ( `7'` )
  * _Stay with the default `us` keyboard map during the whole installation_
  * _You must create one User as Administrator > root account will be deactivated_
```sh
clr-installer
```
# Development prerequisites
* Once installed and rebooted, log with the User account and set the keyboard map
  * _Remember keyboard is still `us`_
  * _Wait until the end of the post-installation processes_
```
sudo loadkeys fr
```
* Set up kernel development environment ( `63'` )
```sh
sudo swupd bundle-add git
git --version
curl --version
sudo swupd bundle-add kernel-native-dkms
```
* Reboot with the installed Kernel and the KVM hardware acceleration enabled
```sh
 qemu-system-x86_64 -cpu EPYC-v3 -smp 4 -m 4096 --enable-kvm clearlinux.img
```
* [Build, install, and load an out-of-tree module](https://github.com/clearlinux/clear-linux-documentation/blob/master/source/guides/kernel/kernel-modules.rst#build-install-and-load-an-out-of-tree-module)
```sh
## as root
mkdir -p /etc/kernel/cmdline.d
$EDITOR /etc/kernel/cmdline.d/allow-unsigned-modules.conf
```
---
```
module.sig_unenforce
```
---
```sh
## as root
clr-boot-manager update
reboot
```

# CoreFreq installation
## Download and Build
```sh
git clone https://github.com/cyring/CoreFreq.git
cd CoreFreq
make clean all
```
## Run
### Driver and Daemon
* Start the Driver
```sh
sudo insmod corefreqk.ko
```
* Start the Daemon
```sh
# option '-q' for quiet mode
sudo ./corefreqd -q &
```
### Client
* Start the Client
```sh
./corefreq-cli
```
![CoreFreq_ClearLinux](https://user-images.githubusercontent.com/11563789/92952812-2398d100-f450-11ea-812c-3c4eae7c52d2.png)
## Exit
### Client
* Press [Ctrl] + [x] to exit from the Client
### Daemon
* Get the Daemon job pid
```sh
jobs -p
```
```sh
435
```
* Kill the Daemon
```sh
sudo kill 435
```
```sh
[1]+ Done sudo ./corefreqd -q
```
### Driver
* Unload the Driver
```sh
sudo rmmod corefreqk
```
