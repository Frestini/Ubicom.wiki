## Arduino vs. Q Edison

* Laat de LED knipperen op de Q Edison én op de ingebouwde LED op een Arduino.
![Slow](https://scontent-ams3-1.xx.fbcdn.net/hphotos-xpf1/v/t1.0-9/12987235_1039336009492822_3091034225117071863_n.jpg?oh=3541bd7a9e5bb890f9f854ffdd5e5c57&oe=57C04E11)

* Laat bij beiden de LED snel knipperen
![Fast](https://scontent-ams3-1.xx.fbcdn.net/hphotos-xal1/v/t1.0-9/12963767_1039336012826155_1495660476925480461_n.jpg?oh=13f969027185c62f7bdf52f56b508659&oe=57B69D2B) 

* Laat bij beiden de LED een morse-code bericht uitzenden
![Morse](https://scontent-ams3-1.xx.fbcdn.net/hphotos-xpf1/t31.0-8/12984047_1039336016159488_9955699351645226_o.jpg)

* wat zou je nodig hebben om de LEDs op de Q Edison en Arduino synchroon te laten knipperen? Elke student verzint en beschrijft één andere oplossing

Geen idee? Maar, out of the box denkende zal ik een Piezo plaatsen op de Arduinio die een geluidje laat afgaan. Hierdoor ben ik in de staat de q-edison te laten reageren op geluid. Waardoor ik staat ben de Q-Edison zijn led te laten afgaan bij gehoor van geluid. Op de Arduinio zal ik de LED en Piezo tegelijkertijd laten afgaan voor het gesynchroniseerde effect.

* Wat zijn de overeenkomsten en verschillen tussen de Q Edison en de Arduino? 

Het uiterlijk en de hardware, Plus het feit dat de Arduinio te customizen is, waarbij je het met de q-edison moet doen met de riemen die je hebt.

## Arduino: can you feel me?
* Kies vijf concrete sensoren om te verkennen. Beschrijf wat ze kunnen en wat je ermee zou kunnen voor jouw concept

_Temperatuursensor_

Met deze sensor kan de temperatuur gemeten worden van bijvoorbeeld, ruimtes, vloeistoffen, lichaamstemperatuur etc. Door gebruik te maken van deze sensor kunnen bepaalde acties die de Arduinio moet uitvoeren beïnvloed worden. Uit uitgevoerde testen en deskresearch zijn wij als team erachter gekomen dat de temperatuur van een ruimte invloed heeft op het gedrag van de gebruiker. Bij een te koude of te warme ruimte tijdens het studeren handelt de student anders, de tempratuursensor zou hierin een rol kunnen spelen.

_Druksensor_

Deze sensor meet het aantal gewicht wat word uitgevoerd op de sensor. Door gebruik te maken van deze sensor kunnen bepaalde acties die de Arduinio moet uitvoeren beïnvloed worden. De handeling van een gebruiker voorspelt in vele gevallen zijn emotie, een geïrriteerd iemand zal eerder met veel kracht de handeling uitvoeren dan een vrolijk iemand. Door gebruik te maken van deze sensor in ons concept, zouden we de emotionele toestand van de gebruiker te weten kunnen komen. (optie voor concept)

_Bewegingssensor_

Deze sensor detecteert de beweging in de ruimte waar hij geplaatst word. Door gebruik te maken van deze sensor kunnen bepaalde acties die de Arduinio moet uitvoeren beïnvloed worden. Zo zou voor ons concept de sensor geplaatst kunnen worden op het bureau waar de student zijn huiswerk zal uitvoeren, hierdoor kan ons concept device uit zich zelf communiceren met de student en het voorgeprogameerde progamma starten, zonder dat de student hiervoor iets hoeft te doen.

_Lichtsensor_

Deze sensor meet het aantal lumen in de geplaatste ruimte. Door gebruik te maken van deze sensor kunnen bepaalde acties die de Arduinio moet uitvoeren beïnvloed worden. Uit testen en deskresearch zijn wij als team er achter gekomen dat licht invloed heeft op het studiegedrag, zo word een student sneller moe in een donkere ruimte. De sensor zou in ons concept de intensiteit van het licht kunnen veranderen, al zal de student dan al zelf smart-verlichting moeten hebben waar het device mee moet kunnen communiceren.

_Hartslagsensor_

Deze sensor meet de hartslag van de persoon die hem gebruikt. Door gebruik te maken van deze sensor kunnen bepaalde acties die de Arduinio moet uitvoeren beïnvloed worden. De Hartslag van een student vertelt veel over zijn acties, zo is bekend dat bij een lage hartslag de persoon waarschijnlijk slaapt. Iets wat niet de bedoeling is tijdens het studeren, maar je gedachten wel vaak naar uitgaan(Tenminste, Bij mij!). Hierop zou de sensor kunnen inspelen door bijvoorbeeld een geluidje af te spelen.


## Probleem opdelen

* Beschrijf in een stroomdiagram een unieke manier om van bovengenoemd begin naar het doel te komen.
![Diagram](https://scontent.xx.fbcdn.net/hphotos-xap1/t31.0-8/12983234_1038734609552962_822430482565376205_o.jpg)

* Identificeer en beschrijf een aanname die je doet

Student raakt tijdens het studeren afgeleid en dwaalt af op zijn computer naar het voor hem veel interessante internet.
Door middel van een energizer word de student zijn focus weer naar het huiswerk geleid, waardoor hij van zijn internet behoefte word afgehaald en weer verder zijn huiswerk maakt.


* Bedenk een testopstelling om je aanname te falsifiëren; te bewijzen dat je ongelijk hebt

Student word in een studieomgeving  geplaatst(met eigen laptop) en krijgt een opdracht toegelegd waarbij hij verschillende opdrachten moet voltooien, de opdrachten lijken naar websites waarbij bekend is dat het afdwaal niveau hoog is. Als de student afdwaalt en andere content word bekeken dan de bedoeling is word hij gewezen op zijn werk dat hij verder moet gaan d.m.v. energizer


***

## Testontwerp

* beschrijf de variabelen

Tijd om te voltooien van opdracht.

Website's waardoor de student afgeleid kan worden zijn voor ieder verschillend.

Tijdsdruk om de opdracht te voltooien heeft invloed op maken opdracht.


* beschrijf manieren waarop het fout kan gaan

Student dwaalt af op zijn computer.

Student dwaalt af door gebeurtenissen in zijn omgeving.

Student snapt opdracht niet.

Spanningsboog van student is korter of langer dan andere studenten.


* beschrijf meer dan vijf verschillende testopstellingen, waarbij je verschillende zintuigen en sensoren gebruikt

Student maakt opdracht waarbij verschillende lichtjes worden gebruikt om te kijken of dit invloed heeft op zijn focus.

Student word gevolgd tijdens het maken van zijn opdracht en word onderbroken wanneer hij afdwaalt

Student maakt een enegizer om te zien wat dit doet met student zijn spanningsboog.

Student zijn beweging word gevolgd om te zien hoe actief hij beweegt tijdens het maken van opdracht.

Omgevingsfactoren worden gemeten om te kijken of dit invloed heeft op student zijn focus.



* bedenk zelf een (binnen je team) unieke manier om je testontwerp nog te verfijnen/professionaliseren.

Naast het gebruik van verschillende kleuren licht spelen met de insentiteit hiervan. Een Pulsende lichtbron heeft waarschijnlijk een andere invloed op gebruiker dan een knipperend licht.