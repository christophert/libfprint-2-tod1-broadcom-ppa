===========================================================
             Broadcom Fingerprint driver for Linux
===========================================================


================
DESCRIPTION
================

This package is a Linux based package to install Broadcom Fingerprint driver and it also
upgrades device firmware and sensor firmware.


================
REQUIREMENTS
================

The utility should be run on Dell machines running Ubuntu 20.04

The utility depends on libusb-1.0-0 library to be installed.
The package should have been installed on your Ubuntu 20.04.
Issue "dpkg -l | grep libusb-1.0-0" to check if the package is installed. 
If it's not installed, issue "sudo apt install libusb-1.0-0" to install it.
This package also dependent on some of the host fingerprint utilities,
below commands will install requires packages
  sudo apt-get install fprintd*
  sudo apt-get install libpam-fprintd
  sudo apt-get install libfprint-2-tod*
  sudo apt-cache policy libfprint-2*  
  sudo apt install libssl-dev  

The utility must be run with "sudo".

================
GETTING STARTED
================

The installation package
-------------------
The installation package is named brcm_linux_fp_<version>.tgz

Install the package
---------------------------
Use below commands to extract and install the Broadcom package:
  sudo tar -xzf brcm_linux_fp_<version>.tgz
  sudo cd brcm_linux_fp
  sudo ./install.sh

After the package is installed, following directories/files are added in the system:

/usr/lib/x86_64-linux-gnu/libfprint-2/tod-1/libfprint-2-tod-1-broadcom.so
/lib/udev/60-libfprint-2-device-broadcom.rules
/usr/src/ush/fw/bcmDeviceFirmwareCitadel_1.bin
/usr/src/ush/fw/bcmCitadel_1.otp
/usr/src/ush/fw/bcmsbiCitadelA0_1.otp
/usr/src/ush/fw/bcm_cv_clearscd.bin
/usr/src/ush/fw/bcm_cv_current_version.txt
/usr/src/ush/fw/key.pem

Reboot the computer post driver installation.

Fingerprint enroll & identify
-----------------------------
Enroll:
  Fingerprint enroll enable option is present at settings, it can be easily located using search option with string "users"
  Enroll the fingerprint and follow the GUI guidelines to enroll the finger and post enroll, close the Fingerprint GUI.

Identify:
  Press "WIN + L" key on keyboard to lock the computer, user can login to computer using Fingerprint option at login screen.

Note: Current Linux infrastructure will not notify user about any firmware upgrade sequence happening at background, 
      when firmware upgrade is executing, Fingerprint enroll/identify operations will not work, if user observes any non working
      operations, user can try enroll/identify operations post 5 minutes of installation followed by a restart.

How to remove the installed package
-----------------------------------
Issue this command to remove it:
sudo ./rm.sh
