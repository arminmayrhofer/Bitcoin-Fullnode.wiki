WORK IN PROGRESS
The draft below is not complete and likely obsolete. Will update once new approach is known.
---

Your Node consists of 3 main parts:
1. **CPU**: we are using an Odroid HC1, which are running an ARM-chipset. Power adapter usually sold separately
2. **OS**: We are using an Armbian OS that is well suited for Odroid devices with ARM processors. This will be installed on an SD card.
3. **Harddrive**: The actual harddrive onto which we will install the Bitcoin full node

# A word on security:
The aim of this guide is to provide a fully encrypted version of a node that can neither be tampered with online, nor can be compromised in case somebody gains physical access to your node. There are 3 main components that need to be encrypted in order to ensure this:
1. Armbian OS (SD Card)
2. Bitcoin Node (Harddrive)
3. Password Entry/Access (Trezor)
To ensure a state-of the art encryption, this guide includes a full encryption of the Armbian OS, the Bitcoin Node and includes a password access controlled by the Trezor password manager. The Armbian OS has been rebuilt using the Debian Build process to allow full disc encryption using [LUKS](https://en.wikipedia.org/wiki/Linux_Unified_Key_Setup).

# Hardware

Get familiar with your hardware first.
These are your basic components:
![](https://github.com/arminmayrhofer/Bitcoin-Fullnode/blob/master/OdroidHC1_SD_harddrive.jpg)
(Ordoid HC1, SD Card, Harddrive- just for illustration purpose, this one would be too small)

Assembled Odroid HC1:
![](https://github.com/arminmayrhofer/Bitcoin-Fullnode/blob/master/Odroid_assembled.jpg)
Make sure you secure the harddrive with the enclosed screw

# Armbian installation on SD Card
* Download the rebuilt Armbian image file containing the LUKS encryption from our dropbox [here](https://www.dropbox.com/s/1y8q9itqvwq7eb9/Armbian_5.37_Odroidxu4_Debian_stretch_next_4.9.71.img?dl=0). (This is a temporary location and will be ported to a github repository in the future.)

## Re-encrypt the Debian image file
Follow these steps to re-encrypt the image file of the Debian download. Afterwards only you will be able to access the Debian/Armbian OS that will run your node
* Open Terminal and enter these commands
1. `sudo losetup /dev/loop0 ~/Downloads/Armbian_5.37_Odroidxu4_Debian_stretch_next_4.9.71.img`
   * The command [losetup](http://manpages.ubuntu.com/manpages/xenial/man8/losetup.8.html) is setting up your Debian image file as a [loop device](https://en.wikipedia.org/wiki/Loop_device), so that we can manipulate it further.
2. `sudo partprobe /dev/loop0`
   * This tells Ubuntu to re-read this loop devices, check out details for [partprobe](http://manpages.ubuntu.com/manpages/trusty/man8/partprobe.8.html).
3. `sudo cryptsetup-reencrypt -h sha512 -s 512 /dev/loop0p2`
   * You will be asked to enter the keyphrase. Enter 'abcd' as the default keyphrase that was used in the build generic build process of the Debian OS. This process might not return. Wait a few minutes in case it is stuck and close and restart the Terminal

## Change the default passphrase
1. `sudo cryptsetup -y luksAddKey /dev/loop0p2`
   * Now you select your individiual passphrase for your Debian OS.
   * Enter password for your Ubuntu user
   * 'Enter any existing passphrase:' Here enter the 'abcd' and re-enter to verify
   * 'Enter new passphrase for key slot:' Select a new passphrase and enter this. You will use this passphrase to unlock your Debian OS
2. `sudo cryptsetup luksRemoveKey /dev/loop0p2`
   * Now we delete the generic 'abcd' password to restrict access only to you
   * Enter password for your Ubuntu user
   * 'Enter passphrase to be deleted:' Enter 'abcd'
3. `sudo losetup -d /dev/loop0`
   * This detaches the loop device
After all these steps your terminal window should looks something like this:
![](https://github.com/arminmayrhofer/Bitcoin-Fullnode/blob/master/Ubuntu_Terminal_passphrase_change.png)

## Flash to SD-Card
Now we will copy the updated Debian OS image to your SD card using Etcher. To avoid SD drive detection issues between your machine and the VirtualBox I suggest copying your updated Armbian image file to your local machine into the shared folder 'sf_Downloads'.
1. Insert your SD Card into your machines SD card Slot. Us the SD Adaptaper or an external SD card reader as applies to your machine hardware
2. Open Etcher
3. Select your image file
4. Select the SD Card slot
5. Select 'Flash'
![](https://github.com/arminmayrhofer/Bitcoin-Fullnode/blob/master/Etcher_Flash.png)
6. Upon completion select 'Eject'. Keep in mind that this is an encrypted image file, so your operation system will not be able to read it, that's expected
![](https://github.com/arminmayrhofer/Bitcoin-Fullnode/blob/master/Etcher_Eject.png)
