1. Download the [CoreFreq](https://github.com/cyring/CoreFreq) Live CD (853 MB) from this [link](https://www.cyring.fr/live/archlinux-corefreq.iso)  
* Verify against the [sha1sums.txt](https://www.cyring.fr/live/sha1sums.txt)  
* Next, [blank](https://wiki.archlinux.org/index.php/Optical_disc_drive#Erasing_CD-RW_and_DVD-RW) a CD and [burn](https://wiki.archlinux.org/index.php/Optical_disc_drive#Burning_an_ISO_image_to_CD.2C_DVD.2C_or_BD) the image onto it:  
```
# cdrecord dev=/dev/cdrom blank=fast
# cdrecord dev=/dev/cdrom -overburn archlinux-corefreq.iso
```  
* On **Linux**, copy the image to a flash disk:  
```
# dd status=progress if=archlinux-corefreq.iso of=/dev/sdx
# sync
```  

  **warning**: `/dev/sdx` is the block device name of the flash disk.  
  Make sure to not use one referring to the system and data disks.  
  `lsblk` lists information about all available block devices.  

* On **Windows**, run [Rufus](https://rufus.ie) to easily prepare the boot medium from the downloaded _[CoreFreq](https://github.com/cyring/CoreFreq)_ ISO image

2. Reboot the computer from the CD-ROM, or the flash disk  
![alt text](http://blog.cyring.free.fr/images/CoreFreq_LiveCD_Step1.png "SysLinux")
![alt text](http://blog.cyring.free.fr/images/CoreFreq_LiveCD_Step2.png "Boot Linux")
![alt text](http://blog.cyring.free.fr/images/CoreFreq_LiveCD_Step3.png "Systemd")
![alt text](http://blog.cyring.free.fr/images/CoreFreq_LiveCD_Step4.png "Compile")
![alt text](http://blog.cyring.free.fr/images/CoreFreq_LiveCD_Step4bis.png "Update")
![alt text](http://blog.cyring.free.fr/images/CoreFreq_LiveCD_Step5.png "CoreFreq")

3. Screenshots 
* See in the [CPU Support](https://github.com/cyring/CoreFreq/wiki/CPU-support) a sample of Processors tested with _[CoreFreq](https://github.com/cyring/CoreFreq)_  

4. Packaging guidelines  
* How to build the [CoreFreq](https://github.com/cyring/CoreFreq) Live CD ? check [this](http://corefreq.blogspot.com/2018/07/how-to-build-corefreq-live-cd.html) out.

5. Nightly build
* The development version of _CoreFreq_ is available at [this](https://www.cyring.fr/live/archlinux-corefreq-dev.iso) link

6. Archives
* Version 1.90 (804 MB) at this [link](https://www.cyring.fr/live/archlinux-corefreq-190.iso)  
* Version 1.88 (949 MB) at this [link](http://blog.cyring.free.fr/live/archlinux-corefreq-188.iso)
* Version 1.87 (876 MB) at this [link](http://blog.cyring.free.fr/live/archlinux-corefreq-187.iso)
* Version 1.86 (876 MB) at this [link](http://blog.cyring.free.fr/live/archlinux-corefreq-186.iso)