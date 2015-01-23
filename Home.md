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
* Installare l'imagine scaricata in una sdcard. Da linux:
* * sudo dd if=file_imagine.img  of=/dev/sdb1 (sdb = cambiare e mettere il device appropriato)
* * oppure installare il programma imagewriter che potete trovare a questo indirizzo: http://www.ubuntuupdates.org/package/mint_upstream/olivia/upstream/base/usb-imagewriter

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
