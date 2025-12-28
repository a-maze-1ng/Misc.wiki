# Pihole  
Größe SD-Karte: 32GB  
Achtung es muss ein Nutzer Pi vorhanden sein!  
Seit einiger Zeit muss über den RaspberryPi Imager explizit ein Nutzer vergeben werden!  
[https://pi-hole.net/](https://pi-hole.net/)  

## Pihole customized block page
* ```nano /etc/pihole/pihole-FTL.conf```  
* add ```BLOCKINGMODE=IP``` to file  

## Unbound root hints
```wget https://www.internic.net/domain/named.root -qO- | sudo tee /var/lib/unbound/root.hints```  

## For Android ads  
[Youtube Link](https://www.youtube.com/watch?v=ir5IF-DlHhc&t=325s)  
Android apps are allowed by default to use an own DNS-server.  
A workaround is to block port 53 and 853 on the Router  

### Block Port 53 and 853 @Fritz!Box  
Internet -> Filter -> Listen -> Netzwerkanwendung (Dropdown-Menü)  
![Pic1](https://github.com/a-maze-1ng/MISC/blob/main/pictures/fritzbox/01%20-%20Block%20Port%2053%20and%20853.png)  
![Pic2](https://github.com/a-maze-1ng/MISC/blob/main/pictures/fritzbox/02%20-%20Block%20Port%2053%20and%20853.png)  
![Pic3](https://github.com/a-maze-1ng/MISC/blob/main/pictures/fritzbox/03%20-%20Block%20Port%2053%20and%20853.png)  
![Pic4](https://github.com/a-maze-1ng/MISC/blob/main/pictures/fritzbox/04%20-%20Block%20Port%2053%20and%20853.png)  

## 3.4 - Pihole DNS @ Fritz!Box  
Internet -> Zugangsdaten -> DNS-Server  
![Pic1](https://github.com/a-maze-1ng/MISC/blob/main/pictures/fritzbox/01%20-%20DNS-Server.png)  

Heimnetz -> Netzwerk -> Netzwerkeinstellungen -> IPv4-Einstellungen  
![Pic2](https://github.com/a-maze-1ng/MISC/blob/main/pictures/fritzbox/02%20-%20DNS-Server.png)  
![Pic3](https://github.com/a-maze-1ng/MISC/blob/main/pictures/fritzbox/03%20-%20DNS-Server.png)   

## 3.5 - Dynamic DNS with noip  
Free service: [NoIP](https://www.noip.com/)  
* register and setup  