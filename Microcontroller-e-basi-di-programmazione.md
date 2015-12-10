# Micro-controller

Diversi tipi di computer sono stati pensati per diversi scopi. Quello che fa funzionare un laptop e' troppo potente e costoso per altre applicazioni piu' semplici.

I microcontroller sono dei computer economici che eseguono sempre lo stesso programma.
Il loro uso principale e' quello di misurare qualcosa dal mondo esterno e rispondere con un output fisico.

# Firmware

Il firmware e' il programma che permette di controllare i pin, i contatti che permettono al microcontroller di parlare con altri dispositivi e con i componenti del circuito elettronico.

Il firmware viene programmato una volta nel microcontroller che da quel momento lo eseguira' fino a una nuova
programmazione. Normalmente viene usato un PC per questo processo.

# Arduino

Arduino e' un microcontroller come altri sul mercato. La particolarita' e' l'ambiente di sviluppo per i firmware
(sketch) e la grande quantita' di risorse fornite dalla comunita':

- esempi su http://playground.arduino.cc
- forum Arduino Community
- migliaia di siti su internet, gruppi, facebook


# Struttura di un programma

Ogni sketch di Arduino deve contenere le due funzioni setup() e loop()

<pre>
void setup()
{
// Setup viene eseguito solo una volta all'accensione
}
void loop()
{
// Loop viene chiamato in continuazione fino allo spegnimento.
}
</pre>

# Linguaggio di programmazione


# C Cheatsheet


## Condizionale
### if .. else
<pre>
if (c == 1) {
   // fai qualcosa
} else {
  // fa qualcos'altro
}
</pre>

### switch
<pre>
// fai qualcosa in base al contenuto di a *numero*
switch (a) {
   case 0:
    // fai qualcosa
    break;
   case 1:
   // fai qualcosa
   break;
   default:
   // fai qualcos'altro
}
</pre>

## Loop

### while
<pre>
// ripeti finche x e' positivo
while (x>0) {
  // fai qualcosa
} 
</pre>

### for
<pre>
// ripeti 10 volte
for (int i=0; i&lt;10; i++){
  // fai qualcosa 
}
</pre>


# Risorse

- [Arduino Cheatsheet](https://cdn.sparkfun.com/assets/f/4/9/2/2/Arduino_Cheat_Sheet-11-12-13.pdf)

