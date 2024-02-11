# Aim: integrating offline printers into the network using a raspberry pi zero  
## Installation  
1. Install ```Raspberry Pi OS (Legacy, 32-bit)``` with Raspberry Pi Imager  
2. ```sudo apt-get update```  
3. ```sudo apt-get upgrade -y && clear```  
4. create ```Pi``` user (Raspberry Pi Imager does not like to create ```Pi``` as default)
5. ```sudo adduser pi```  
6. ```sudo visudo```  
7. Add ```pi``` user to root privilege ```pi    ALL=(ALL:ALL) ALL```  
8. ```sudo apt-get install samba cups -y```  
9. Backup cupsd.conf ```sudo cp /etc/cups/cupsd.conf /etc/cups/cupsd.conf_backup```  
10. ```sudo nano /etc/cups/cupsd.conf```  
11. Remove ```Listen localhost:631``` in cupsd.conf
12. Add ```Listen 631``` ```ServerAlias *``` ```Allow 192.168.178.0/24```  
![grafik](https://github.com/a-maze-1ng/MISC/assets/105156333/508574a0-3742-4bd9-b985-21cfedd3f6c1)
13. ```sudo gpasswd -a pi lpadmin```  
14. ```sudo systemctl enable cups```  
15. ```sudo systemctl start cups```  
16. set up printer ```https:\\IP-Adress:631```
17. ```sudo nano /etc/samba/smb.conf```  
![grafik](https://github.com/a-maze-1ng/MISC/assets/105156333/adb7b3bc-d532-455d-b64d-a67b580d7be0)  

![grafik](https://github.com/a-maze-1ng/MISC/assets/105156333/09e9557d-ebee-45f7-a630-d0f9160cf15b)  
18. ```sudo systemctl enable smbd```  
19. ```sudo systemctl start smbd```  
20.
![grafik](https://github.com/a-maze-1ng/MISC/assets/105156333/b80f5bde-e562-45ea-909d-10e3630642fe)  
![grafik](https://github.com/a-maze-1ng/MISC/assets/105156333/fd4ddb14-a2a4-430f-b33a-4279e63cbb07)  




