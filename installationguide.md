# Pisi Linux installation guide

* This is a basic (quick-start) guide to installing Pisi Linux.
* This guide is based on an install of Pisi Linux 1.0 (RC v1 'Izmir').
* The installer itself is called YALI (Yet Another Linux Installer).

**Pre-requisites:**
* **64bit** processor
* **10GB** recommended minimum space for install
* **Obtain ISO** 
* **Burn ISO** to either optical or USB media
* Optical media should be 'burnt' using a slow speed
* CLI method for bootable USB media:
``sudo dd bs=4M if=Pisi-Linux-Rc1-izmir-v01.iso of=/dev/sdX``
(Replace 'X' to match your target USB drive, for example: sdb, sdc, etc ...)

## Language
* Press **F2**
* Select language
* Press **ENTER** to confirm

_Note: The program will wait 10 seconds to receive F2 input. If no input is made within this time, it will proceed using the default (Turkish) language._

## Launch Install
* Select **1st item** from tools menu (launch installer)
* Press **ENTER**

_Note: the Linux kernel will now load and some output will be displayed, before automatically moving on to the next step_

## Accept Terms
* Click in the check-box to accept the licensing terms
* Click _**Next**_

## Validate Media
* If you wish to check the integrity of the installation media, click **Validate**, then click **Next**

_Note: although this may take a little while, this step is worthwhile and recommended _

## Time-Zone
* Set date and time
* Set region and city
* Click **Next**
