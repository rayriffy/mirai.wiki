## Step 1: Install Raspberry Pi OS

Download **64-bit** version of Raspberry Pi OS image on [their official website](https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-64-bit)

![CleanShot 2022-04-12 at 01 53 32](https://user-images.githubusercontent.com/22584594/162791170-fec0cbaa-4c37-4de2-9a08-841e2d010d09.png)

## Step 2: Flash SD card

Use [balenaEtcher](https://www.balena.io/etcher/) to flash Raspberry Pi OS into micro SD card.

![CleanShot 2022-04-12 at 01 56 43](https://user-images.githubusercontent.com/22584594/162791620-e0369866-4c77-4c17-962e-65d362f28313.png)

**Please wait until flashing process finished**

## Step 3: Prepare credentials

Go to admin dashboard to generate per-store credentials. You will get a file called `mirai.credentials`, move this file to the accessible partition called "boot".

> If you cannot see it, try to unplug and plug SD card again.

