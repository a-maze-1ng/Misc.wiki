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
9. 