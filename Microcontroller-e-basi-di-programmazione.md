# Micro-controller

Diversi tipi di computer sono stati pensati per diversi scopi. Quello che fa funzionare un laptop e' troppo potente e costoso per altre applicazioni piu' semplici.

I microcontroller sono dei computer economici che eseguono sempre lo stesso programma.
Il loro uso principale e' quello di misurare qualcosa dal mondo esterno e rispondere con un output fisico.

# Firmware

Il firmware e' il programma che permette di controllare i pin, i contatti che permettono al microcontroller di parlare con altri dispositivi e con i componenti del circuito elettronico.

Il firmware viene programmato una volta nel microcontroller che da quel momento lo eseguira' fino a una nuova
programmazione. Normalmente viene usato un PC per questo processo.

# Bootloader

Il bootloader e' un programma speciale che viene a volte caricato nel microcontroller dalla fabbrica e consente di eseguire i programmi dell'utente. Arduino ha gia' un bootloader caricato. 

Se costruisco il mio Arduino dai componenti devo caricare io il bootloader.

# Arduino

Arduino e' un microcontroller come altri sul mercato. La particolarita' e' l'ambiente di sviluppo per i firmware
(sketch) e la grande quantita' di risorse fornite dalla comunita':

- esempi su http://playground.arduino.cc
- forum Arduino Community
- migliaia di siti su internet, gruppi, facebook

## Com'e' fatto Arduino?

![](http://i.imgur.com/lz4Ywz9.png)



## Input e Output Digitali

Segnali digitali, hanno due possibili valori OFF-ON,LOW-HIGH,0-1.

Nel microcontroller sono rappresentati come voltaggi.

![Imgur](http://i.imgur.com/hKRh39w.png)

### Input digitali

Gli input digitali ci permettono di rispondere ad una domanda vero-falso, ad esempio se un pulsante e' premuto.

![](http://i.imgur.com/Mela9IV.jpg)

Questo e' un tipico input digitale. Con la resistenza connessa a VCC "pull-up" ci assicuriamo che il segnale sia 
sempre definito anche in assenza di input.


### Output digitali

Come gli input digitali possono avere due stati, gli output ci permettono di controllare processi con due stati, per la luce tramite i led acceso/spento, con dei motori dc, con relay etc.

![](http://i.imgur.com/APbkIto.png)


## Input Analogici

Gli input analogici ci permettono misurare non soltanto una condizione vero/falso, ma un valore variabile in un certo intervallo numerico. Ad esempio la temperatura, il rumore, o la quantita' di gas nell'aria.

L'intervallo di input che normalmente va da 0V al voltaggio di alimentazione (5V), viene convertito di un valore da 0 a 1024 all'interno del microcontroller tramite un ADC (analog digital converter).

Anche se c'e' solo un ADC e' possibile usarlo contemporaneamente* per piu' pin.

![](http://i.imgur.com/vXKphAg.png)

**Video**

[Video 1](https://vimeo.com/86551311)
[Video 2](https://vimeo.com/90534361)

## Output analogici

Come per gli input, a volte abbiamo bisogno di un controllo maggiore che il solo acceso/spento. 

In casi come pulsare un led, far girare un motore ad una certa velocita', produrre un suono o muovere un servomotore ad un certo angolo possiamo usare un output analogico.

### PWM

Questo termine descrive la gestione e la generazione di impulsi di larghezza variabile.

La tecnica permette di ottenere una certa corrente media semplicemente spegnendo ed accendendo la corrente con un particolare timing.

![](http://i.imgur.com/quy7gRK.png)

Pulse width: la larghezza del nostro impulso (quanto tempo rimane acceso il pin)
Period: il periodo acceso spento

Duty cycle: la percentuale in cui il pin e' acceso all'interno di un periodo.

Non tutti i pin del microcontroller possono generare segnali PWM. Su arduino sono marcati con **~**

## Programmare Arduino

Vedi [Programmare Arduino](Programmare Arduino)