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

## Step 3: Get server binary from Github Actions

We have an automated continuous delivery operation to build latest binary automatically when have a new commit. Grab `app` artifact from **Actions** tab, then choose the latest run on branch `master`

![CleanShot 2022-04-18 at 12 26 39](https://user-images.githubusercontent.com/22584594/163749987-61d0e1ba-b216-4864-bac2-8a552905e25a.png)

After extract the zip, you will get file called `app` without any file extensions. Copy it to "boot" partition as well

## Step 4: Configure server

Now we've to prepare for server to execute. Turn on Raspberry Pi, connect to the internet. By default, default password for username `pi` is `raspberry`, you're required to change it to something else first for security purpose. Please consult with manual on which password to be use.

```
passwd pi
```

Now, we can do some update to Raspberry Pi kernel, and do a full reboot once update an update complete.

```
sudo apt-get update
sudo apt-get upgrade -y
sudo reboot
```

Then, we will move `app` binary to proper location, and make sure that the file can be also be executed.

```
mkdir -p /application
sudo mv /boot/app /application
sudo chown pi:pi /application/app
sudo chmod +x /application/app
```

After that, we will create a service file to let binary to be run on the background. Run `sudo nano /etc/systemd/system/mirai.service` then add following content into the file

```
[Unit]
Description=Mirai
After=network.target

[Service]
WorkingDirectory=/application
ExecStart=/application/app
Restart=on-failure
User=pi
Environment="DEBUG=mirai:*,server:*"

[Install]
WantedBy=multi-user.target

```

Finally, refresh systemd to read new service into database. Configure it to start automatically after boot, then service can be start.

```
sudo systemctl daemon-reload
sudo systemctl enable mirai.service
sudo systemctl start mirai.service
```
