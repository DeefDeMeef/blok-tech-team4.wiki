Voor dit project gebruiken we Sass en dan wel de Sass versie SCSS (Sassy CSS). Beide vertalen naar CSS alleen lijkt SCSS qua opmaak iets meer op CSS. 

## Wat is Sass
Sass is een css extension language wat betekent dat je met Sass herbruikbare code kan schrijven die gewoon weer wordt vertaald naar CSS. Dit maakt het probleem van lange stylesheets met dubbele code verleden tijd. 

## Hoe het werkt
Sass heeft een aantal handige features om het schrijven van stylesheets eenvoudiger te maken. Hieronder leggen we er een aantal uit. 

### Variables 
In Sass kan je variabele maken voor je CSS code. Je kan bijvoorbeeld een font-color als variabele declareren en die variabele gebruiken voor elk element die je wil stijlen. Het voordeel hiervan is dat je niet door je hele stijlsheet hoeft te scrollen om een kleur te veranderen. Je hoeft dan alleen de waarde van de variabele aan te passen. Hieronder een voorbeeld: 

De onderstaande code kan je vinden in deze directory onder: Static > stylesheets > CSS > SCSS > _colors.scss

```
/* Body */
$body-color: linear-gradient(0deg, #343737 0%, 
#0a0a09 100%); 

$text-color: #ffffff;

/* Buttons */

$button-default: #000000;

$radius-border: .2em; 

$enabled-color:#000000;

$hover-color: #000000;
$hover-border: 1px solid  #ffffff;

$active-color: linear-gradient (0deg, #cb2f4f 0%, 
#c32a4b 100%); 

$focus-color:#000000;
$focus-shadow: inset 0 0 1px 
#ffffff00;

$disabled-color: #000000;
```
zoals je kan zien in de bovenstaande code is er voor elke state van een button een waarde ingesteld. Als je een style-guide hebt die je moet doorvoeren op je website is dit natuurlijk heel fijn om mee te werken. 

### Nesting

Je kan code ook nesten met SASS. 

### Partials

Met partials kan je een stukjes code opdelen en zo een overzichtelijke mappenstructuur maken. Bijvoorbeeld een partial file voor "fonts" en een partial file voor "colors"




### Installing Sass

## Preprocessing




### Mappen structuur

In dit project wordt gebruik gemaakt van no
