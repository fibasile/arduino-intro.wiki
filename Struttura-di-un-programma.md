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

Arduino usa un linguaggio di programmazione chiamato C++ che deriva dal linguaggio C per sintassi.

Ecco i principali comandi

## Tipi di dati

<pre>
int
long
boolean 
void
char
byte
float
</pre>

## Variabili

`<tipo> <nomevariabile>`

<pre>
int pippo; // in cima al programma
char pluto;

pippo = 5
pluto = 'A';

pippo = pippo * 32 / 123;
</pre>


## Commenti

<pre>
/* 
   Questo e' un commento, viene ignorato 
   Va su piu' linee
*/

// Anche questo e' un commento, solo su una linea

</pre>

## Operazioni

<pre>
n = n + 1
n = n / 2
n = (n + m)*z/k
</pre>

## Espressioni


<pre>
a &gt; b
a &lt; b
a &gt;= b
a &lt;= b
a == b
a != b
a && b // and logico
a || b // or logico
</pre>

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
- [Arduino programming notebook](http://playground.arduino.cc/uploads/Main/arduino_notebook_v1-1.pdf)