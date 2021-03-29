### Topic beschreven door: Nino van der Vinden

# Nodemailer

## In het kort

Nodemailer is een package die je via npm kunt implementeren binnen een Node.js applicatie.
Met Nodemailer maak je het versturen van emails binnen je applicatie gemakkelijk. 

### Handige/leuke features die ik heb toegepast
* Gmail ~~& SMTP transport~~
* Unicode support voor o.a. emoji's! :grin:
* Mail versturen in zowel plain text als HTML output
* Embedded image attachments voor HTML content

## Installatie

```js
npm install nodemailer
```

## Hoe gebruik ik Nodemailer binnen onze applicatie?

De gebruiker kan via de route /mail door middel van een formulier een mailtje sturen naar het "Support Team" van de app.
Dit kan een vraag of een suggestie zijn. De gebruiker vult zijn/haar e-mail in, vervolgens het onderwerp van de mail en 
het stukje tekst met de vraag of een suggestie.

Deze mail wordt vervolgens vanaf ons eigen Gmail account terug gestuurd naar de gebruiker als bevestiging voor het versturen van de mail.
Allereerst had ik dit principe andersom in mijn hoofd dat alle mailtjes van het specifieke e-mail adres verstuurd zouden worden naar onze eigen e-mail. Na lang ploegen kwam ik er achter dat dit uiteraard niet mogelijk is omdat je maar 1 authenticatie vastlegt binnen de code voor je eigen e-mail.

## Transfer Protocol

Allereerst toen ik begon met het opzetten van de mail functionaliteit verstuurde ik de mailtjes via SMTP. Dit werkte overigens ook gewoon prima maar ik ben uiteindelijk overgestapt naar Gmail omdat dat praktischer was om een gezamenlijk e-mail adres te maken voor het project waar iedereen bij kon.

## Hoe ziet het er uit in code?

### Transport/authenticatie

**controllers/mailController.js**

```js
require(`dotenv/config`);
const path = require(`path`);
const nodemailer = require(`nodemailer`);
const password = process.env.GMAIL_PW;
const transporter = nodemailer.createTransport({
  service: `gmail`,
  auth: {
    user: `matchingapptech@gmail.com`,
    pass: password,
  },
});
```

Zoals je in bovenstaand stukje code kunt zien require ik een aantal modules die ik nodig heb om de mail functie te schrijven.
**dotenv** heb ik bijvoorbeeld nodig om het wachtwoord van de e-mail secure te houden zodat deze niet op GitHub belandt. Uiteraard
require ik ook **nodemailer**. Vervolgens leg ik de credentials vast om in te kunnen loggen.


### Why this is useful for our project