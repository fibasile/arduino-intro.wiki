# Micro-controller

Diversi tipi di computer sono stati pensati per diversi scopi. Quello che fa funzionare un laptop e' troppo potente e costoso per altre applicazioni piu' semplici.

I microcontroller sono dei computer economici che eseguono sempre lo stesso programma.
Il loro uso principale e' quello di misurare qualcosa dal mondo esterno e rispondere con un output fisico.

![](http://i.imgur.com/vrV5YSb.jpg)

# Firmware

Il firmware e' il programma che permette di controllare i pin, i contatti che permettono al microcontroller di parlare con altri dispositivi e con i componenti del circuito elettronico.

Il firmware viene programmato una volta nel microcontroller che da quel momento lo eseguira' fino a una nuova
programmazione. Normalmente viene usato un PC per questo processo.

# Bootloader

Il bootloader e' un programma speciale che viene a volte caricato nel microcontroller dalla fabbrica e consente di eseguire i programmi dell'utente. Arduino ha gia' un bootloader caricato. 

Se costruisco il mio Arduino dai componenti devo caricare io il bootloader.

[Optiboot il bootloader di Arduino](https://github.com/Optiboot/optiboot)