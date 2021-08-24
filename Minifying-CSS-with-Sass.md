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

Je kan code ook nesten met SASS. Dit betekent dat je elementen in object kan stijlen zonder die apart te declareren. Hieronder een voorbeeld van hoe ik dat heb gedaan in de code van dit project:

```
/* editProfile.ejs */
form.editprofile{
    margin:1.5em;
    label{
        padding-top:.8em;
    }
    input{
        margin:.8em;

    }
    div{
        text-align:center;
        input:not[type=radio]{
        padding:1em;    
    }
    }
```

Zoals je kan zien heb ik alle objecten in het formulier kunnen stijlen zonder telkens het object apart te declareren en te verwijzen naar het formulier en de class mee te geven aan elk object.

### Partials

Met partials kan je een stukjes code opdelen en zo een overzichtelijke mappenstructuur maken. Bijvoorbeeld een partial file voor "fonts" en een partial file voor "colors". **Een partial bestand ziet er zo uit: _file.scss**. In principe hetzelfde als een normale file maar dan met een underscore ervoor. Dit is hoe Sass herkent dat het om een partial file gaat en dat deze file niet vertaald moet worden naar CSS. In plaats van alle partial files apart te vertalen naar CSS, wordt er een "main" file gemaakt waar alle partials in worden gezet. Deze "main" file wordt dan uiteindelijk gecompileerd naar CSS. **Partial files zet je in de main.scss met de @import rule**. @import is ook beschikbaar in CSS maar het werkt anders want Sass compileerd alleen de CSS die nodig is voor de pagina die wordt opgevraagd met het HTTP request naar de server. Dit zorgt er dus je dat er minder bronnen worden geladen en dat je webpagina sneller laadt. 

Hieronder een aantal voorbeelden van de partials voor dit project:

```
_colors.scss 
_fonts.scss 
_reset.scss 
_nav.scss 
```

En een voorbeeld van de inhoud van de main.scss:

```
@import "reset"; 
@import "nav"; 
@import "fonts"; 
@import "colors"; 
```

**Let op!** Zoals je kan zien is de volgorde van de hoe de partials staan in de main.scss anders. Dat komt omdat de DOM van boven naar beneden wordt geladen dus bij het opvragen van de CSS ook. Bepaal dus voor jezelf welke partials je je bovenaan in je main.scss moet zetten.

## Alle voordelen op een rijtje
- snellere laadtijd
- makkelijker te onderhouden
- herbruikbare code
- overzichtelijke mappenstructuur 
- gebruik alleen de code die je nodig hebt

## Het runnen Sass

Om Sass te kunnen gebruiken voor dit project heb ik twee terminals moeten gebruiken. 1 terminal voor het starten van de server met Nodemon `npm run start` en de andere voor het runnen van Sass `npm run build`.

## Sass als dev-dependencie

Sass is geïnstalleerd als een dev-dependency omdat het alleen gebruikt wordt door de developer. In de package.json file staat de extensie dan ook onder dev-dependencies.

## Bronnen

https://sass-lang.com/
https://github.com/sass/node-sass



