# Software recommendations
Program|Application|Link
|---|---|---|
SD Card Formatter|Format SD Cards|https://www.sdcard.org/downloads/formatter/
Balena Etcher|Flash OS images to SD cards|https://www.balena.io/etcher/
Win32DiskImager|write a raw disk image to a removable device or backup a removable device|https://sourceforge.net/projects/win32diskimager/
Putty|PuTTY is an SSH and telnet client|https://www.putty.org/
WinSCP|WinSCP is a SFTP client and FTP client|https://winscp.net/eng/download.php

# Standard Setup
## Wifi connection
* create ```wpa_supplicant.conf``` in ```/boot```
* use any text editor and edit the ```wpa_supplicant.conf``` file and add:
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=DE

network={
	scan_ssid=1
	ssid="SSID"
	psk="PASSWORD"
	key_mgmt=WPA-PSK
}
```

## Activate SSH connection
* create a file ```ssh``` in ```/boot```

## Change Timezone and Hostname
* Use [Putty](https://www.putty.org/) and the RPi IP-adress to connect via SSH
* ```raspi-config```
* Change Timezone and setup a new Hostname

## Change standard password
* ```passwd```
* ```sudo passwd```

## Update the all installed packages
* ```sudo apt-get update && sudo apt-get upgrade -y && sudo apt autoremove -y && clear```

# Pihole  
## Pihole customized block page
* ```nano /etc/pihole/pihole-FTL.conf```  
* add ```BLOCKINGMODE=IP``` to file  


# OpenVPN  