I motori servo sono realizzati con una serie di ingranaggi ed un potenziometro che permette di posizionare il braccio del motore nel raggio di 180 gradi in maniera abbastanza precisa.

![](http://i.imgur.com/7KUJFdr.png)

I motori hanno tre fili:
- VCC
- Ground
- Controllo

Il pin di controllo va pilotato tramite un voltaggio PWM.

## Controllo di un motore servo

![](http://i.imgur.com/9GIPSgU.png)

La larghezza dell'impulso indica il grado da impostare, il centro e' circa 1.5ms.

Inviamo un nuovo impulso ogni 20ms.

## Usare i servo con arduino

<pre>
#include <Servo.h>

Servo myservo;  // create servo object to control a servo

int potpin = 0;  // analog pin used to connect the potentiometer
int val;    // variable to read the value from the analog pin

void setup() {
  myservo.attach(9);  // attaches the servo on pin 9 to the servo object
}

void loop() {
  val = analogRead(potpin);            // reads the value of the potentiometer (value between 0 and 1023)
  val = map(val, 0, 1023, 0, 180);     // scale it to use it with the servo (value between 0 and 180)
  myservo.write(val);                  // sets the servo position according to the scaled value
  delay(15);                           // waits for the servo to get there
}
</pre>

Come si vede dall'esempio possiamo ignorare gli impulsi e semplicemente scrivere con

`myservo.write()` 

i gradi a cui il servo deve puntare.

I servo possono essere usati sui pin PWM (marcati con ~)

## Libreria e esempi

- [Servo library](https://www.arduino.cc/en/Reference/Servo)
- [Servo sweep](https://www.arduino.cc/en/Tutorial/Sweep) 
- [Servo knob](https://www.arduino.cc/en/Tutorial/Knob)