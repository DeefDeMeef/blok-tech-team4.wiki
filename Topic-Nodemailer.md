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

De gebruiker kan via de route **/mail** door middel van een formulier een mailtje sturen naar het "Support Team" van de app.
Dit kan een vraag of een suggestie zijn. De gebruiker vult zijn/haar e-mail in, vervolgens het onderwerp van de mail en 
het stukje tekst met de vraag of een suggestie.

Deze mail wordt vervolgens vanaf ons eigen Gmail account terug gestuurd naar de gebruiker als bevestiging voor het versturen van de mail.
Allereerst had ik dit principe andersom in mijn hoofd dat alle mailtjes van het specifieke e-mail adres verstuurd zouden worden naar onze eigen e-mail. Na lang ploegen kwam ik er achter dat dit uiteraard niet mogelijk is omdat je maar 1 authenticatie vastlegt binnen de code voor je eigen e-mail.

## Transfer Protocol

Allereerst toen ik begon met het opzetten van de mail functionaliteit verstuurde ik de mailtjes via SMTP. Dit werkte overigens ook gewoon prima maar ik ben uiteindelijk overgestapt naar Gmail omdat dat praktischer was om een gezamenlijk e-mail adres te maken voor het project waar iedereen bij kon.

## Hoe ziet het er uit in code?

### Transporter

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

## De functie zelf: sendMail()

**controllers/mailController.js**

```js
exports.sendMail = (req, res) => {
  const imagePath = path.join(__dirname, '../static/images/banner.jpeg')
  const mailOptions = {
    from: `matchingapptech@gmail.com`,
    to: req.body.email,
    subject: req.body.subject,
    html: `<img src="cid:banner" style="width: 50%; height: 50%; margin-bottom: 2em;"/><br>${req.body.message}<p><b>Dit e-mailbericht is een service van MATCHING APP. Wij pakken uw vraag/suggestie zo spoedig mogelijk op</b> &#128221;</p>`,
    attachments: [{
        filename: 'banner.jpeg',
        path: imagePath,
        cid: 'banner' 
    }]
  };
```

Binnen de variable mailOptions leg ik de waardes binnen de properties vast die denk ik wel vanzelfsprekend zijn. Wat er in de property html in het begin staat: `<img src="**cid:banner**" style="width: 50%; height: 50%; margin-bottom: 2em;"/>`, sluit aan op **cid: 'banner'** in de property **attachments**. Wat ik hier doe is het toewijzen van een attachment naar een `<img>` tag binnen HTML. Op deze manier kun je dus
logo's of banners of wat voor afbeelding dan ook toevoegen aan je bericht. 

Daarnaast geeft ik een emoji mee met de HTML content omdat Nodemailer Unicode support dus waarom niet.

## Authenticate & send

**controllers/mailController.js**

```js
  transporter.sendMail(mailOptions, (error, info) => {
    if (error) {
      console.log(error);
    } else {
      console.log(`Email sent: ${info.response}`);
    }
  });
  req.flash(`success`, `Mail verstuurd!`);
  res.redirect(`mail`);
};
```

Wat er in bovenstaand stukje code gebeurd is het onderwater authenticeren van de credentials die gedefinieerd staan in de variable **transporter**. Vervolgens wordt de functie sendMail uitgevoerd en wordt de email verstuurd.

<img src="https://user-images.githubusercontent.com/33895563/112862388-01963180-90b6-11eb-8d4e-a904f3c7f55e.png" alt="drawing" width="50%"/>

## Flash Messages
Als toevoeging aan de mail functie zorg ik ervoor dat de gebruiker feedback krijg d.m.v. flash messages.

```
npm install connect-flash
```

**index.js**

```js
const flash = require(`connect-flash`);

// flash messages
app.use(flash());

// add message(s) on locals.
app.use((req, res, next) => {
  res.locals.messages = req.flash(`success`);
  next();
});
```

**controllers/mailerController.js**

```js
req.flash(`success`, `Mail verstuurd!`);
```

## Bronnen

**Nodemailer:**

* https://www.w3schools.com/nodejs/nodejs_email.asp
* https://nodemailer.com/smtp/
* https://nodemailer.com/message/embedded-images/
* https://stackoverflow.com/questions/48449379/embed-image-in-email-body-nodemailer-nodejs
* https://nodemailer.com/usage/using-gmail/

**Connect Flash:**

* https://github.com/jaredhanson/connect-flash
* https://stackoverflow.com/questions/30563321/error-req-flash-requires-sessions
* https://www.npmjs.com/package/connect-flash