# Deployment optie research
De grootste 2 opties bij het deployen van node apps via github zijn Heroku en Digital Ocean.

Heroku is gelokaliseerd in San Francisco terwijl Digital Ocean is New York City zit. 

Heroku heeft een totaal aantal medewerkers van 225 en Digital Ocean heeft er 558. 

### Regio’s
Heroku heeft 2 regio’s waar gebruikers apps kunnen hosten; North Virginia en Ierland. Digital Ocean heeft 8 locaties; New York, San Francisco, Toronto, London, Frankfurt, Amsterdam, Singapore en Banglore. 

### IaaS and PaaS
Ik ga er niet te diep op in maar Digital Ocean is een cloud-based service of IaaS, het heeft netwerking, opslag, en virtualizatie opties. 

Heroku daarentegen is PaaS en dat betekend software en hardware tools op het internet.

# Installaties
## Heroku: Cloud Application Platform
Bij Heroku kan je drukken op “create new app”

![alt text](https://github.com/DeefDeMeef/blok-tech-team4/blob/main/wiki/images/Stap1HK.png)

Vervolgens kan je je app naam invullen en een server kiezen welke dichtbij is bij jou. Bij Heroku kan je kiezen uit United States en Europe.

![alt text](https://github.com/DeefDeMeef/blok-tech-team4/blob/main/wiki/images/Stap2HK.png)

![alt text](https://github.com/DeefDeMeef/blok-tech-team4/blob/main/wiki/images/Stap3HK.png)

Hier kan je de deployment method kiezen, dus hier klik ik op Github. Dan klapt er door middel van Responsive Disclosure een ander menu uit:

![alt text](https://github.com/DeefDeMeef/blok-tech-team4/blob/main/wiki/images/Stap4HK.png)

Hier kan ik mijn github repo kiezen. Als ik op connect druk krijg ik weer een uitgeklapt menu door middel van responsive disclosure:

![alt text](https://github.com/DeefDeMeef/blok-tech-team4/blob/main/wiki/images/Stap5.png)

Hier kan ik automatic deploys aanzetten, dus elke keer als ik naar main push dan wordt de app opnieuw gedeployed.
Ook kan ik drukken op deploy.

![alt text](https://github.com/DeefDeMeef/blok-tech-team4/blob/main/wiki/images/Stap6HK.png)

Dan krijg ik een live console met de app die deployed. De envoriment elements moest ik zelf vinden in de instellingen anders werkte de app niet.

![alt text](https://github.com/DeefDeMeef/blok-tech-team4/blob/main/wiki/images/ConfigVarsHK.png)

## DigitalOcean – The developer cloud
Als je op Digital Ocean een nieuwe app wilt creëren dan kom je als eerst op dit scherm:
![alt text](https://github.com/DeefDeMeef/blok-tech-team4/blob/main/wiki/images/stap1DO.png)

Hier klik ik op Github aangezien mijn project op Github staat.
Vervolgens krijg ik dit scherm te zien:

![alt text](https://github.com/DeefDeMeef/blok-tech-team4/blob/main/wiki/images/Stap1.2DO.png)

Hier selecteer ik de repository en welke branch ik wil. Het vinkje onderaan is erg belangrijk, want dat geeft aan dat elke keer als de main wordt geupdate, dan wordt er opnieuw gedeployed.
Als ik op next druk kom ik op dit scherm:

![alt text](https://github.com/DeefDeMeef/blok-tech-team4/blob/main/wiki/images/Stap2DO.png)

Op dit scherm laat ik alles zoals het is behalve Environment Variables. Deze vul ik allemaal in. Dit zijn geheime variabelen die de gebruikers niet mogen weten. Denk dan aan de database connectie link en het session geheim. Onder Run Command heb ik node server.js staan. Dat is default anders en dan werkt de app uiteraard niet. Ik hoef geen Database toe te voegen want die hebben we al en de link is gemaakt in de code zelf.
Als ik op Next druk kom ik hier:

![alt text](https://github.com/DeefDeMeef/blok-tech-team4/blob/main/wiki/images/Stap3DO.png)

De volgende stap is een server selecteren waar je de app gehost wilt hebben. Voor mij is dat Amsterdam aangezien dat de plek is waar ik woon.

![alt text](https://github.com/DeefDeMeef/blok-tech-team4/blob/main/wiki/images/Stap4DO.png)

Als laatste is het betalingsproces, in eerste instantie moest ik 5 euro betalen en daarna kreeg ik via studenten GitHub 100$ bonus op mijn account. Maar je moet dus wel voorbereid zijn om 5 euro te betalen. Hier kies ik de basic optie en vind ik 1gb ram wel genoeg voor deze app.
Tenslotte druk ik op Launch basic app en dan kom ik op het overzichtscherm:

![alt text](https://github.com/DeefDeMeef/blok-tech-team4/blob/main/wiki/images/OverzichtDO.png)

Hier kan ik nog de nodige dingen aanpassen en hier kan ik drukken op deploy om de app te launchen. Je kan zelfs de live console zien:

![alt text](https://github.com/DeefDeMeef/blok-tech-team4/blob/main/wiki/images/ConsoleDO.png)

# Voordelen en Nadelen

![alt text](https://github.com/DeefDeMeef/blok-tech-team4/blob/main/wiki/images/VenNverbeterd.png)

# Conclusie
Het komt er dus op neer dat Digital Ocean veel meer te bieden heeft, maar wel dus met een startprijs. Ik vond het de 5 euro wel waard omdat ik gratis geld erbij kreeg omdat ik student ben. Heroku is een prima app en het kost niets, maar de voordelen van Digital Ocean overtreffen het in mijn ogen.

# Bronnen
Özcan, F. (2020, 18 februari). Node.js+Socket.io+Nginx - Ferit Özcan. Medium. https://medium.com/@feritzcan/node-js-socket-io-1cde93315a7d

DigitalOcean – The developer cloud. (z.d.). Digital Ocean. https://www.digitalocean.com/

Cloud Application Platform | Heroku. (2021, 17 april). Heroku. https://www.heroku.com/