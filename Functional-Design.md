# WORK IN PROGRESS

## Spel Omschrijving
Dit is een couch co-op spel dat makkelijk te begrijpen is en gespeeld kan worden door een breed scala aan mensen.
Het doel is om samen te coordineren om een bal voorzichtig naar beneden te brengen door een soort flipper kast. De spelers besturen de flippers.

## Bal
- Het uiterlijk van de bal wordt gekozen uit een selectie van verschillende thematische sprites (e.g. melk, kaas, ei..)  
- Als de bal ergens te hard tegen aan botst, wordt hij beschadigt. Dit wordt gereflecteerd in het uiterlijk van de bal.  
- Als de bal eventueel kapot gaat, respawned hij bij de laatste checkpoint of beginpunt en krijgen de spelers een nieuwe poging. 

## Flippers
Er zijn 2 vormen van flippers, een kromme en een rechte. Ze draaien rond om hun as, en sommige kunnen ook rond bewegen. In het geval van een flipper dat capabel is om rond te bewegen, bestuurd er een speler de beweging en een ander het draaien.
Alle flippers op het scherm zijn onderverdeelt tussen de spelers, en elke speler beweeg al zijn flippers tegelijkertijd. Bij het verlaten of bij het betreden van een nieuwe speler, worden de flippers ge-her-onderverdeelt.

## Camera
De camera volgt de bal

### Camera lock-on zones
<img src="https://github.com/user-attachments/assets/07e7b961-7dbb-44ea-a324-468530f21fe5" width="50%"></img>  
  
Flowchart:  
```mermaid
flowchart TD
    B("Ball enters camera-zone") --> C["Camera locks-on to the camera-zone"]
    C --> n1["Ball exits camera-zone"]
    n1 --> n2["Camera starts following the ball"]
    n2 --> B

    C@{ shape: rounded}
    n1@{ shape: rounded}
```

## Level Generatie
De 'course' bestaat uit samen gestikte 'levels' die wille keurig geselecteerd worden uit een lijst van prefabs. De levels zelf zijn hand gemaakt.

## Power-ups
De spelers kunnen power-ups tegenkomen die verschillende positieve en negatieve effecten kunnen hebben.  
<img src="https://github.com/user-attachments/assets/57158b90-51a7-4f0e-9fff-8e0a33ccb15d" width="25%"></img>  
Je weet of iets een negatieve of positive power-up is, maar niet welke.  
  
Positive power-ups:  
- Heal  
- Volle heal  
- Float  

Negatieve power-ups:  
- Damage  
- Random HP  
- Kleuren blind  
- Zwaarheid  
- Langzame controls  
  
Elke power-up heeft een bepaalde tijdsduur  



## Einde van het spel

### Nederlaag
De spelers verliezen het spel als ze geen ballen meer hebben om mee te spelen (alle ballen zijn kapotgegaan). Dit zijn er ~10.  

### Overwinst
Het einddoel van het spel is om de bal in de mand te krijgen, helemaal onderaan.    