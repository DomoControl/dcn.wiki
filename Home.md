# Documentazione DomoControl v.2

## Requisiti necessari
* Raspberry PI qualsiasi versione
* Una o più schede con più ingressi e uscite per il controllo dei dispositivi
* Linguaggio Python
* Framework Flask con relativi moduli
* Database SQlite per memorizzare le informazioni
* In un secondo momento, più schede I/O remote con Arduino collegate al Raspberry tramite RS485

## Installazione
* Scaricare il sistema operativo Raspbian da http://www.raspberrypi.org/downloads/
* Installare l'imagine scaricata in una sdcard tramite `gnome-disks` che ho trovato molto semplice
* Inserire la SD appena creata su Raspberry PI, collegare il cavo di rete al router e dare alimentazione
* Dopo circa 40 secondi verificare il numero IP che è stato assegnato a Raspberry PI e connettersi in ssh <br />
```ssh pi@numero_ip```<br />
 e alla richiesta della password digitare `raspberry`
* Loggarsi com root `sudo su -` e apparirà il tool di configurazione di Raspberry PI. Se non dovesse avviarsi il tools di configurazione, digitare `raspi-config`. Tramite il tool
espandere il Filesystem, cambiare eventualmente la password dell'untente `pi` e la localizzazione.
* Su Opzioni Avanzate:
    abilitare i2c kernel module e selezionare che il modulo venga caricato di default (A7 I2C)
    fare l'update all'ultima versione (menu: A0 Update)
    uscire dal tool tramite l'opzione `Finish`
* Riavviare Raspberry con il comando `sudo reboot`; dopo circa 40 secondi riconnetersi in ssh (vedi sopra)
* Modificare `sudo nano /etc/modules` e aggiungere la riga `i2c-dev`
* Modificare il file `sudo nano /etc/modprobe.d/raspi-blacklist.conf` e commentare la riga `#blacklist i2c-bcm2708` se esistente
* Scaricare da github il software Domocontrol New tramite il comando `git clone https://github.com/DomoControl/dcn.git`
* Installare `pip` tramite `sudo apt-get install python-pip`
* Installare il server web `Flask` tramite `sudo pip install Flask`
* Installare `bootstrap` tramite `sudo pip install Flask-bootstrap`
* Installare `sudo pip install flask-babel`
* Installare `sudo pip install gevent`
* Installare `sudo pip install flask-socketio`
* Installare il modulo che gestisce il bus `I2C` tramite `sudo apt-get install python-smbus`
* Nel caso si debba utilizzare i vari GPIO disponibili, è necessario installare la libreria pigpio http://abyz.co.uk/rpi/pigpio/index.html seguendo le istruzioni all'indirizzo: http://abyz.co.uk/rpi/pigpio/download.html e avviare il demone prima di lanciare domocontrol tramite il comando `sudo pigpiod`. Il servizio può essere avviato automaticamente tramite `crontab`
* Aggiungere l'utente `pi` al gruppo `i2c` con il comando: `sudo usermod -a -G i2c pi` e riavviare Raspberry PI `sudo reboot` e riconnettersi in ssh (vedi sopra)
* Entrare nella directory dcn `cd dcn` e lanciare DomoControl New con `python web.py`. Per far partire lo script all'avvio di raspberry, digitare `crontab -e` e aggiungere la riga `@reboot bash /home/pi/dcn/start.sh &`  
### Importare l'IP statico
* Editare il file `sudo nano /etc/network/interfaces`, commentare le righe 
    `#iface eth0 inet dhcp`
    `#iface default inet dhcp`
e alla fine aggiungere  le righe:

`auto eth0`
`iface eth0 inet static`
`address 192.168.1.248 #inserire il numero IP desiderato`
`netmask 255.255.255.0`
`gateway 192.168.1.1 #inserire il gatway desiderato`

Il file completo `/etc/network/interface` dovrebbe essere:
`auto lo`  
`iface lo inet loopback`  
`allow-hotplug wlan0`\n
`iface wlan0 inet manual`\n
`wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf`
`auto eth0`
`iface eth0 inet static`
`      address 192.168.1.248`
`      netmask 255.255.255.0`
`      gateway 192.168.1.1`

## Menu Principale

* Home: presentazione del progetto
* Stato: mostra lo stato degli ingressi e uscite
* Configurazione
* Entra / Esci
* Log: accesso utenti
* Doc: Installazione del softwware e il manuale utente

## Sottomenu Setup

* Impostazione programma: Configurazione dei programmi, ovvero quali ingressi attivano le uscite e in che modalità
* Utenti: Configurazione degli utenti
* Area: definisce in quale locazione sono posizionati gli ingressi e uscite
* Privilegi: definisce le tipologia di privilegi degli utenti
* Tipo Scheda: definisce le tipologie delle schede
* Board Setup: configura le proprietà delle schede
* Tipo I/O: setta la descrizione della tipologia degli ingressi e uscite
* Tipo Programma: imposta la descrizione della modalità dei programmi
