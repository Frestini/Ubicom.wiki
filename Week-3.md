## Vul het Vacuum

> Als jullie concept op de markt komt, zal het een onderdeel uitmaken van een ecosysteem van Internet of Things producten. Ga tijdens deze één-na-laatste ontwerpfase (naast het ontwerpen) ook op zoek naar relevante producten in dit ecosysteem.

> Als startpunt kun je de periodieke tabel van enchanted objects gebruiken, of de Works with Nest producten.

* Verken ten minste één ander IoT product en vertelt kort hoe het zich verhoudt met jullie concept.

***

## Voorbij het vacuum

> Leuk dat je weet wat er nu is, maar wat gaat er komen? Hoe zou een huidig IoT product er over een paar jaar -wanneer jullie product op de markt komt- eruit zien? Hoe zullen de fabrikanten reageren op jullie product? Wie zijn partners en wie concurrenten?

> Je kunt bijvoorbeeld Google Trends gebruiken om te zien hoe de interesse in zoektermen zoals ubiquitous computing, internet of things, home automation, smart home en smart city zich ontwikkelen. Welke termen dalen en wat zijn de stijgers? Kun je een nieuwe term voorstellen? 
> Laat twee concepten vechten met Google Fight. Bekijk wat Consultants voorspellen in de Gartner Hypecycle 2015. Combineer dit met de ladder of enchantment en de human drives in de periodic table om de eigenschappen van het produt van je toekomstige concurrenten of partners te voorspellen.

> Elke student extrapoleert één product naar ten minste twee versies in de toekomst. Welke eigenschappen moet je nu aan je eigen concept veranderen? Welk nieuws moet je in de gaten gaan houden?

## Sensor, open u!

_Touch sensor_

* Wat heb je nodig om de sensor te laten werken?

Arduinio Uno

Computer met software

Touch sensor

Kabels

Led's

* Hoe weet je dat je sensor werkt?

Via de serial monitor binnen de ontwerpsoftware van arduinio kan je zien, mits geprogrammeerd(digital write), hoe de touch sensor via waardes reageert op de acties die worden uitgevoerd. Om te testen of de Arduinio daadwerkelijk de acties uitvoert die geprogameerd zijn zal ik gebruik maken van een LED. Wanneer de sensor is ingedrukt gaat het lampje branden.

* Beschrijf de technische eigenschappen van deze sensor

Merk: CATALEX

Voltage: 5V

Breedte: 2,4 mm

Hoogte: 2,8 mm

Aansluitingen: 3 (Power 5v, Ground, Output)

Reageersnelheid: 60ms op 5v

* Wat is een alternatief, als je het niet aan de praat krijgt?

Hot-wiren, Als de sensor niet werkt naar behoren kan het via deze methode(als resultaat) toch werken, door de draden tegen elkaar te houden onstaat net als bij de touch sensor een circuit. Deze kan direct op de led worden aangesloten om het gewenste resultaat te faken. Ook kan de arduinio zelf het circuit lezen als gebruik word gemaakt van de In -en -output hiervan(zelf aangeven op Arduinio).

## Na input komt...

* Elke student beschrijft hoe de aansturing van één bestaand product kan werken en hoe het nuttig ingezet kan worden bij de test. Baseer de techniek op dit voorbeeld.

In ons concept willen we gebruik maken van energizers om de student net dat extra zetje te geven om zijn huiswerk af te ronden, we hebben hier met het team flink op gebrainstormd om te kijken hoe we een energizer kunnen inzetten voor dit extra beetje motivatie. Een van de mogelijke energizers die we bedacht hadden was het spelen van een spelletje PONG, wat mij bracht op het idee om met de arduinio een gameboy aan te sturen. De gameboy krijgt zijn stroom via 2 AA batterijen, wat neer komt op een voltage van 3V wat de Arduinio zelf kan uitgeven. Het gebruik van het voorgestelde board is voor deze test niet noodzakelijk. Door de gameboy in verbinding te zetten met een voorgeprogameerde timer op de Arduinio kan de student een gelimiteerde tijd een spelletje spelen op de gameboy. Door gebruik te maken van deze timer die tijdens het verliezen van de student zijn focus de gameboy aanzet voor een energizer word de student weer gemotiveerd. Om te voorkomen dat de student blijft spelen schakelt de Arduinio de gameboy na enige tijd vanzelf uit, zodat de student niet afgeleid blijft om te blijven spelen.
