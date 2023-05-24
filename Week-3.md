# Voortgang

<img src="https://github.com/Hoa0/css-to-the-rescue-2223/blob/main/firework/imgWiki/wk3.png" width="600">

## Wat ging er soepel en wat was lastig?

Wat ging goed? <br>

- Animatie toevoegen aan de vuurpijl
- Code refactoren, input ~ checked vervangen met has() selector en customer properties
- SVG toevoegen

### Animatie toepassen op de vuurpijl.

Met Css `@keyframes` maakt het mogelijk om animaties toepassen op elementen, door stappen in de keyframes te definieren. Hiermee kan je de stijling bijvoorbeeld wijzigen over een bepaalde tijdsperiode. 
```Css
/* Vuurpijl trigger - animation */
body:has(:checked) div:nth-of-type(6) {
  animation-name: flareHigh; /* naam animatie van @keyframes*/
  animation-duration: 1s;
  /* animation-iteration-count: infinite; */
}

/* flare animation */
@keyframes flareHigh {
/* hier geeft je bijbehorende stijlen mee*/
  0% {
    transform: translateY(0); /* het begint bij 0% en past de transform eigenschap met translateX*/
  }

  100% {
    transform: translateY(-20rem); /* verplaats de element omhoog */
  }
}
```

### Syntax animatie

- `animation-name:` Hier geef je de naam van de gedefinieerde keyframes-animatie op die je wilt toepassen. Dit kan van alles zijn.
- `animation-duration`: Tijdsduur van de animatie opgeven bijvoorbeeld: 2s (2 seconden) 0f 300ms (300 milliseconden)
- `animation-timing-function:` timingfunctie in die de snelheid van de animatie bepaalt, zoals "ease", "linear", "ease-in", "ease-out", enz.
- `animation-delay:` Hiermee kan je vertraging opgeven voordat de animatie begint.
- `animation-iteration-count:` Hiermee geef je aan hoe vaak de animatie moet worden herhaald. Bijvoorbeeld, "infinite" voor oneindige herhaling of een getal zoals "3" voor 3 keer.

- `animation-direction:` bepaalt de richting van de animatie, zoals "normal" (standaard), "reverse" (omgekeerd) of "alternate" (afwisselend heen en terug).
- `animation-fill-mode:` Hiermee kun je de stijl van het element bepalen voordat de animatie begint of nadat deze is voltooid. Bijvoorbeeld, "forwards" om de stijl van het laatste keyframe toe te passen na afloop van de animatie.
- `animation-play-state:` Status meegeven zoals "running" of "paused"

## Welke experimenten heb je gedaan die mislukt zijn?

- Zelf toffe vuurwerk maken, moet hiermee nog even mee oefenen
- Verloop tussen de zon en maan, gaat niet geleidelijk 

## Heb je nieuwe inzichten hoe je de kracht CSS kunt benutten (of juist niet)?

Het verkennen van de kracht van CSS-animatie heeft me nieuwe inzichten gegeven over hoe ik visuele effecten en interactieve elementen kan creëren op webpagina's. Ik begin animeren beter te begrijpen, ook hoe je `@keyframes` moet definieren en dat je de verschillende stijl mee kan geven. Hiermee kan je controles op transformaties van een element meegeven. Met weinig opties meegeven ging mij goed af zoals bij de vuurpijl, helaas bij het experimenteren van vuurwerk ging dat iets minder. Zoals je kan zien onder dit plaatje, is er eentje redelijk gelukt en de ander totaal niet....

<img src="https://github.com/Hoa0/css-to-the-rescue-2223/blob/main/firework/imgWiki/wk4-1.png" width="400">

<img src="https://github.com/Hoa0/css-to-the-rescue-2223/blob/main/firework/imgWiki/wk4-2.png" width="400">

## Neem wijzigingen aan je 1e plan op.

### Waar liggen je (nieuwe) uitdagingen voor komende week?

- Achtergronden smooth weergeven wanneer het veranderd
- Verschillende soorten Vuurwerk laten zien
- Meer Vuurwerk producten creeren

### Bronnen

- [vuurwerk animatie](https://alvaromontoro.com/blog/68002/creating-a-firework-effect-with-css)
- https://developer.mozilla.org/en-US/docs/Web/CSS/animation