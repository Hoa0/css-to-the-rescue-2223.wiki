# Voortgang
<section display="flex">
<img src="https://github.com/Hoa0/css-to-the-rescue-2223/blob/main/firework/imgWiki/svg-waves.png" width="400">
<img src="https://github.com/Hoa0/css-to-the-rescue-2223/blob/main/firework/imgWiki/vuurpijl.png" width="400">
</section>

>Mislukt .... golven animatie

>Status van deze week: vuurpijl en achtergrond kleuren

## Wat ging er soepel en wat was lastig?

Deze week ben ik verder gegaan met het toevoegen van strand elementen, zoals de zon en de zee. Daarnaast heb ik ook een input check toegevoegd om tussen dag en nacht te kunnen schakelen en een vuurpijl. Het toevoegen van deze elementen verliep over het algemeen goed, behalve bij het creëren van een bewegende zee. 

## Welke experimenten heb je gedaan die mislukt zijn?

Voor het creëren van de zee golven heb ik css before en after gebruikt en css keyframes toegepast om de golven te laten bewegen. Echter is het mij niet gelukt om een realistische zee te nabootsen in css hiermee, Dit kwam doordat ik moeite had met de positie plaatsen van de golven. Daarna heb ik nog even geprobeerd met een SVG-element, ook dit lukte niet met css.

## Heb je nieuwe inzichten hoe je de kracht CSS kunt benutten (of juist niet)?

In een korte tijd heb ik nieuwe inzichten gekregen over de kracht van CSS:

CSS: `CSS ::before ::after ` <br>
Met deze css element kun je voor en na een element interessante content toevoegen, zonder dat dit in de HTML hoeft te staan. Door het uitbreiden van css kan je deze vorm geven door het meegeven van content:””.

Stukje code waarbij ik dit heb toegepast:
In plaats van drie div-elementen te gebruiken, heb ik één label tag gebruikt om de vuurpijl te maken.

```Css
/* create the flare top*/
label::before {
 content: "";
 position: absolute;
 top: -2.2em;
 left: -0.78em;
 border-top: 1.2em solid transparent;
 border-right: 1.2em solid transparent;
 border-bottom: 1.2em solid #ff2727;
 border-left: 1.2em solid transparent;
}
```

CSS: `CSS radial-gradient() ` <br>
Met deze functie kun je een kleurverloop maken dat vanuit een middelpunt vanuit alle richtingen uitstraalt. Je kunt variabelen zoals kleur, startpunt en stoppunt instellen om het uiterlijk van je kleurverloop te bepalen. De waardes kunnen een "circle" of "ellipse" zijn. Dit heb ik toegepast voor de zon.

```CSS
/* de zon*/
 main > div:nth-of-type(2){
 background: radial-gradient(
   ellipse at center,
   #ffd000 1%,
   #f9b700 39%,
   #f9b700 39%,
   #e06317 100%
 );
 height: 4em;
 width: 4em;
 border-radius: 50%;
 }
```

CSS `CSS has() ` <br>
Themasessie has() gevolgd

### Neem wijzigingen aan je 1e plan op.

Voor de volgende keer, laat ik de bewegende zee achterwegen en zoek ik naar andere mogelijke opvulling die past bij mijn thema. Ook wil ik css code refactoren en nieuwe css inzichten implementeren die ik deze week heb opgedaan tijdens de les.

### Waar liggen je (nieuwe) uitdagingen voor komende week?

- Animatie toevoegen aan de vuurpijl
- Vuurwerk weergeven

## Bronnen

- [waves animate](https://dev.to/patilganesh1010/a-complete-guide-to-waves-bmb)
- [waves voorbeeld](https://codepen.io/Prachl/pen/XLveVd)
- [radial-gradient()](https://developer.mozilla.org/en-US/docs/Web/CSS/gradient/radial-gradient)
- [has()](https://developer.mozilla.org/en-US/docs/Web/CSS/:has)
