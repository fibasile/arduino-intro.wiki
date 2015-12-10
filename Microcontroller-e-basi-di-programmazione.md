# Micro-controller



# Firmware



# Arduino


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

