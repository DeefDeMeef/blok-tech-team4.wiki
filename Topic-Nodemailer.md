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


Binnen de app kan de gebruiker 

### Why this is useful for our project