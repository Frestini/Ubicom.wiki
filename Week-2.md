## Arduino vs. Q Edison

* Laat de LED knipperen op de Q Edison én op de ingebouwde LED op een Arduino.
 `// the setup function runs once when you press reset or power the board  
void setup() {  
  // initialize digital pin 13 as an output.  
  pinMode(13, OUTPUT);  
}  
// the loop function runs over and over again forever  
void loop() {  
  digitalWrite(13, HIGH);   // turn the LED on (HIGH is the voltage level)  
  delay(1000);              // wait for a second  
  digitalWrite(13, LOW);    // turn the LED off by making the voltage LOW  
  delay(1000);              // wait for a second  
}  `




 laat bij beiden de LED snel knipperen
 laat bij beiden de LED een morse-code bericht uitzenden
 wat zou je nodig hebben om de LEDs op de Q Edison en Arduino synchroon te laten knipperen? Elke student verzint en beschrijft één andere oplossing
 Wat zijn de overeenkomsten en verschillen tussen de Q Edison en de Arduino? Elke student beschrijft één verschil of overeenkomt.
 Als team: In welke situatie kies je voor een Q Edison, in welke voor een Arduino-gebaseerde oplossing?





## Probleem opdelen

* Beschrijf in een stroomdiagram een unieke manier om van bovengenoemd begin naar het doel te komen.
![Diagram](https://scontent.xx.fbcdn.net/hphotos-xap1/t31.0-8/12983234_1038734609552962_822430482565376205_o.jpg)

* Identificeer en beschrijf een aanname die je doet

* Bedenk een testopstelling om je aanname te falsifiëren; te bewijzen dat je ongelijk hebt


***

## Testontwerp

* beschrijf de variabelen
* beschrijf manieren waarop het fout kan gaan
* beschrijf meer dan vijf verschillende testopstellingen, waarbij je verschillende zintuigen en sensoren gebruikt
* bedenk zelf een (binnen je team) unieke manier om je testontwerp nog te verfijnen/professionaliseren.