# Aim:  
Integrating offline printers into the network using a raspberry pi zero  
## Installation  
1. Install ```Raspberry Pi OS (Legacy, 32-bit)``` with Raspberry Pi Imager  
2. ```sudo apt-get update```  
3. ```sudo apt-get upgrade -y && clear```  
4. create ```Pi``` user (Raspberry Pi Imager does not like to create ```Pi``` as default)
5. ```sudo adduser pi```  
6. ```sudo visudo```  
7. Add ```pi``` user to root privilege ```pi    ALL=(ALL:ALL) ALL```  
8. ```sudo apt-get install samba cups -y```  
8.2 ``` sudo apt install printer-driver-splix``` install printer driver
9. Backup cupsd.conf ```sudo cp /etc/cups/cupsd.conf /etc/cups/cupsd.conf_backup```  
10. ```sudo nano /etc/cups/cupsd.conf```  
11. Change```Listen 0.0.0.0:631``` in cupsd.conf
12. Add ```ServerAlias *``` ```Allow all```  
![grafik](https://github.com/a-maze-1ng/MISC/assets/105156333/21c0437f-17e4-495f-9d26-3fa7c4d9999d)
13. ```sudo gpasswd -a pi lpadmin```  
14. ```sudo systemctl enable cups```  
15. ```sudo systemctl start cups```  
16. set up printer ```https:\\<IP-Adress>:631```
16.1   
![grafik](https://github.com/a-maze-1ng/MISC/assets/105156333/ab2463c4-3fe7-4b7a-bbef-14e99ab909bf)  
![grafik](https://github.com/a-maze-1ng/MISC/assets/105156333/82897bf4-3d07-4350-8c77-0211cca5a358)  
![grafik](https://github.com/a-maze-1ng/MISC/assets/105156333/b217b080-95ee-4934-909c-2b4a97cc9113)  

17. ```sudo nano /etc/samba/smb.conf```  
![grafik](https://github.com/a-maze-1ng/MISC/assets/105156333/67a6d601-c356-4e61-a615-a45d318bdf51)   
![grafik](https://github.com/a-maze-1ng/MISC/assets/105156333/f7d91ca6-affa-4a8a-b546-040f163706cc)  
18. ```sudo systemctl enable smbd```  
19. ```sudo systemctl start smbd```  
20.
![grafik](https://github.com/a-maze-1ng/MISC/assets/105156333/d27913fe-570e-4794-8872-a7d0e43b3fa9)  
![grafik](https://github.com/a-maze-1ng/MISC/assets/105156333/d72aafe0-9c41-401e-9684-daedbea09300)  
![grafik](https://github.com/a-maze-1ng/MISC/assets/105156333/ba691849-9714-4a08-9c70-58e163b302f8)  
21. use the right printer driver in Windows!

## Source:  
[https://community.element14.com/products/raspberry-pi/raspberrypi_projects/b/blog/posts/use-a-raspberry-pi-zero-w-as-a-wireless-print-server](https://community.element14.com/products/raspberry-pi/raspberrypi_projects/b/blog/posts/use-a-raspberry-pi-zero-w-as-a-wireless-print-server)  

# Turn printer on/off with a ESP32 + Relay  
## Flash Tasmota to ESP32 module with USB to serial adapter  
1. install python  
2. check if python is installed -> open cmd prompt as admin
3. ```python --version```
4. check if pip is installed
5. ```pip --verion```
6. install esptool see [https://tasmota.github.io/docs/Getting-Started/](https://tasmota.github.io/docs/Getting-Started/)
7. ```python -m pip install esptool```
8. attach USB to serial adapter to ESP32 module and the PC, check in windows device manager which COM port the serial adapter is
9. backup firmware
10. ```python -m esptool --port COM4 read_flash 0x00000 0x100000 fwbackup2.bin```
11. delete flash storage of the ESP32 module
12. ```python -m esptool --port COM4 erase_flash```
13. download tasmota.bin from tasmota website, add to the system32 directory. tasmota32.factory.bin for the first time flash should be used!
14. ```python -m esptool write_flash 0x0 tasmota32.factory.bin```
15. after flash is finished, disconnect ESP32 module. The normal tasmota GUI should appear.

