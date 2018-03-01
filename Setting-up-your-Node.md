Your Node consists of 3 main parts:
1. **CPU**: we are using an Odroid HC1, which are running an ARM-chipset. Power adapter usually sold separately
2. **OS**: We are using an Armbian OS that is well suited for Odroid devices with ARM processors. This will be installed on an SD card.
3. **Harddrive**: The actual harddrive onto which we will install the Bitcoin full node

# Hardware

Get familiar with your hardware first.
These are your basic components:
![](https://github.com/arminmayrhofer/Bitcoin-Fullnode/blob/master/OdroidHC1_SD_harddrive.jpg)
(Ordoid HC1, SD Card, Harddrive- just for illustration purpose, this one would be too small)

Assembled Odroid HC1:
![](https://github.com/arminmayrhofer/Bitcoin-Fullnode/blob/master/Odroid_assembled.jpg)
Make sure you secure the harddrive with the enclosed screw

# Armbian installation on SD Card
* Download the latest stable version of the 'Debian' OS for your Odroid from [here](https://dl.armbian.com/odroidxu4/). Select latest stable _next version. Filename should read like this: 'Debian_..._next.7z'
* Unzip this file in your download folder
* Download 'Etcher' from [here](https://etcher.io/). You will use this software to copy the Debian OS onto your SD card later


