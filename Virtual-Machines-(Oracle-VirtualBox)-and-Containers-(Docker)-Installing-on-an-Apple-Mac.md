Author: Michael Lusignan

Shortened URL for this page: https://git.io/fhx6F

NOTE: The installation instructions tested on Windows 10 are posted at https://git.io/fhdkn

## My Installation:
1. An Apple MacBook with iOS running
1. a virtualbox hypervisor that is running
1. a ubuntu virtual machine with
1. fabric-samples docker images and containers

## My Installation Links:

### 1.	an Apple device (example: Apple MacBook) running iOS
### 2.	a virtualbox hypervisor: 
* Ensure that you are using the VirtualBox 5.2.26 (released January 28, 2019) which can be found here: https://www.virtualbox.org/wiki/Download_Old_Builds_5_2
* Select the ‘OS X hosts’ option under VirtualBox 5.2.26
* Go through the download steps and install the VirtualBox onto you Apple device.
* You may receive an error message when attempting to install on the Apple based computer.To solve:
- Go to the Launchpad and into System Preferences.
- Select: Security & Privacy
- You may see an error message stating something similar to:
- System software from developer “Oracle America, Inc.” was blocked from loading.
- Select the button to allow in order for the installation of VirtualBox to proceed.

### 3.	a ubuntu virtual machine – [these are the same steps as on the Windows 10 based PC]:
* installation iso: https://www.ubuntu.com/download/desktop or http://releases.ubuntu.com/16.04/ . We have tested Ubuntu version 16.04.
* installation instructions: https://websiteforstudents.com/how-to-install-ubuntu-16-04-17-10-18-04-guest-machines-on-virtualbox/
* Install OS updates: apt-get update and then apt-get upgrade
* Install Virtual Box Guest Additions: https://www.addictivetips.com/windows-tips/install-guest-additions-on-virtual-box/
* Configure Shared Clipboard Copy: https://www.liberiangeek.net/2013/09/copy-paste-virtualbox-host-guest-machines/
* Install LXDE: sudo apt-get install lubuntu-desktop

**To make it easier to be able to navigate between the VirtualBox and the Apple OS, once the Ubuntu instance is configured:**
- Select the Ubuntu instance and go into Settings, then select the Advanced menu.
- Ensure that both Shared Clipboard and Drag’n’drop are set to “bidirectional” in the dropdown menus.
