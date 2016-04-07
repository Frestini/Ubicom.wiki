## Stip aan de horizon 1

> Verifiëer of jullie concept de zeven abilities van een enchanted object aantikken. Vul omissies aan met een suggestie.
> Zorg dat jullie concept tot en met "personaliseren" op de ladder of enchantment komt en ook ten minste één concept (maar liever meer...) daarboven aantikt.
> tip: verdeel taken, deel de tijd in, zorg dat je individueel aanpakt wat je mogelijk nog mist voor een of ander criterium.

> door het samenhangende idee "Enchanted Objects" zo compleet mogelijk toe te passen, wordt jouw concept steeds samenhangender. Het kunnen toepassen van een ontwerp-idee helpt je bij toekomstig ontwerp om een sluitend, samenhangend concept te ontwikkelen, ongeacht de randvoorwaarden. Bovendien leer je om eventuele gaten in randvoorwaarden te ontdekken en bespreekbaar te maken.


## Stip aan de horizon 2

> De "pivot" is een begrip uit Lean Startup. In grote lijnen betekent het dat je met je opgebouwde kennis en technologie een compleet nieuw concept opzet. Dit in het geval dat je concept niet blijkt te werken.`

> `Bedenk voor jullie concept een aantal mogelijke pivots. Rangschik ze op mogelijk succes. Ontdek in welk deel van jullie bestaande kennis, concept en technologie de grootste waarde ligt. Kun je die nog versterken?`
> `Handvatten voor het bedenken van pivots: de periodic table of enchantment of lijst van branches en beroepen`

> `Voorbeelden van pivots`

> `Pinterest, Twitter, Android, Groupon, Nokia`
> `14 famous pivots`
> `15 greatest tech pivots`
> `11 pivots`
> `door te bedenken hoe je dezelfde apparatuur en kennis op een andere manier kunt inzetten, ontdek je welke aspecten waardevol zijn. En dat kan jou weer helpen om voortaan bij het ontwerp (of resterende schoolwerk) te focussen op waardevolle producten.

## Arduino - pc interface

> Laat je arduino automatisch reageren op commando's uit je computer. Gebruik de camera, twitter of IFTTT om je prototype aan te sturen én te laten reageren.

> Verschillende wegen leiden naar Rome. In je arduino software zit Firmata als programma al ingebakken. Dit maakt van je arduino een domme slaaf, die luistert naar commando's over uit je computer. Een Quick & Dirty manier om dit te laten werken, is met de firmata testapp. Installeer uit je Arduino programma de Firmata firmware en gebruik de testapp om aan te sturen en uit te lezen.

> Een andere manier is om Arduino direct via serial te laten praten met Processing. Velen gingen jou voor.

> Als derde manier kun je nog node red installeren i.c.m. Firmata. 
> Voor avonturiers!
> installeer eerste nodejs
> zeg "ja" als er Xcode tools moeten worden geinstalleerd
> installeer dan via NPM node-red

> sudo npm install -g node-red
> installeer dan de Arduino nodes voor node-red:

> sudo npm install -g node-red-node-arduino
> start node-red

> node-red
> bezoek op je browser http://localhost:1880