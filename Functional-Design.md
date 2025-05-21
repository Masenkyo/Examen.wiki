# WORK IN PROGRESS

## Spel Omschrijving

Dit is een couch co-op spel dat makkelijk te begrijpen is en gespeeld kan worden door een breed scala aan mensen.

Het doel is om samen te coordineren om een bal voorzichtig naar beneden te brengen door een soort flipper kast. De spelers besturen de flippers.

## Spelers

Het spel begint in de lobby, hier kunnen spelers het spel joinen. Iedere speler heeft een andere kleur en er kunnen maximaal 4 spelers in het spel zijn.

![vlcsnap-2025-05-21-13h17m51s451](https://github.com/user-attachments/assets/186b76df-e319-4a3d-9b6f-5aec3ed5d862)

## Lobby

Alle spelers beginnen in de lobby, je kan meedoen door dpad links in te drukken en je kan de lobby verlaten door dpad rechts in te drukken. De eerste speler die joined is de "host" van de lobby en dat wordt aangegeven met een kroon.

## Bal

Het uiterlijk van de bal wordt gekozen uit een selectie van verschillende thematische sprites (e.g. melk, kaas, ei..). Als de bal iets te hard raakt, wordt hij beschadigt. Dit wordt gereflecteerd in het uiterlijk van de bal. Als de bal eventueel kapot gaat, respawned hij bij de laatste checkpoint of beginpunt en krijgen de spelers een nieuwe poging. Als de bal uit het scherm valt komt hij aan de andere kant van het scherm er weer uit.

https://github.com/user-attachments/assets/2b80acd7-b7b1-4984-9aa7-2960a7470995

*De bal krijgt schade*

https://github.com/user-attachments/assets/cd342708-6d4a-480c-9aea-dd7534084afb

*De bal breekt*

## Flippers

Er zijn 2 vormen van flippers, een kromme en een rechte. Ze draaien rond om hun as, en sommige kunnen ook rond bewegen. Als de flipper de mogelijkheid heeft om rond te bewegen is er een speler die heen en weer beweegt en een die de flipper ronddraait. De kleur van de flipper hangt af van de kleur van de speler, ook het pad waar de flipper mogelijk overheen zal bewegen is gekleurd in de kleur van de speler die de flipper beweegt.

Hieronder een voorbeeld:

https://github.com/user-attachments/assets/c50b9ee9-5e73-4ac8-9555-008d8e966144

*Hier zie je van links naar rechts: eerst een flipper waar rood roteert en groen beweegt en daarnaast een flipper waar blauw beweegt en geel kan roteren.*

Alle flippers op het scherm zijn onderverdeelt tussen de spelers, en elke speler beweeg al zijn flippers tegelijkertijd. Als een speler het spel verlaat of een nieuwe speler het spel betreedt, worden de flippers heronderverdeeld.

## Camera

Als de game start beweegt de camera van onder naar boven over het hele level zodat je kan zien hoe het level ongeveer zal zijn.

https://github.com/user-attachments/assets/42bc75c5-20d2-46ac-9c36-9cf6f76bb674

De camera volgt de bal, bij bepaalde gebieden blijf de camera stil staan in het level. Als de bal stuk valt  (en na dat hij respawned) of de afstand te ver van de bal is gaat de camera met hoge snelheid terug naar de locatie van de bal.

https://github.com/user-attachments/assets/b85fb452-f093-47fd-a561-15c51b0422f1

## Level Generatie

De 'course' bestaat uit samen gestikte 'levels' die willekeurig geselecteerd worden uit een lijst van prefabs. De levels zelf zijn hand gemaakt. Hierdoor heb je meer variatie in de levels.

![afbeelding](https://github.com/user-attachments/assets/0f2398af-213d-476c-b2d6-ee94ec4889cc)

## Power-ups

De spelers kunnen power-ups tegenkomen die verschillende positieve en negatieve effecten kunnen hebben.

https://github.com/user-attachments/assets/f52e66af-d3bd-45f4-96b6-4c932afeaf7e

*Hier zie je dat de ball een power up oppakt waardoor hij langzaam naar beneden zweeft, halverwege verloopt de powerup en valt hij verder naar beneden op normale snelheid.*

## Checkpoints

Door de levels kan je checkpoints tegen komen. Zodra de bal op een van de checkpoints land is dat zijn nieuwe spawnpoint en hoef je niet helemaal opnieuw te beginnen.

https://github.com/user-attachments/assets/7ae124ee-fa06-47b1-8832-d5d4404c9330

## Knives

The knives follow a path which loops, when the ball hits the knife it instantly dies.

https://github.com/user-attachments/assets/9dc71798-3f38-446a-914d-e12f099403a7

## Einddoel

Het einddoel van het spel is om de bal in de mand te krijgen, die onderaan alle levels staat.

https://github.com/user-attachments/assets/3482e1d9-20e9-4b39-bbb0-bb29ea817c87