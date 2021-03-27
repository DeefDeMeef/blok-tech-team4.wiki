# Het verschil tussen een relationele en object georiënteerde database

## Relational
Een relationele database wordt gestructureerd door tabellen waarin de rijen informatie bevatten die aan elkaar gerelateerd is. Dit wordt een record genoemd. De kolommen bepalen het soort/type informatie dat er wordt opgeslagen, eigenlijk de structuur van de record. Verschillende records kunnen aan elkaar gelinkt worden door een kolom toe te voegen die naar een record uit een andere tabel wijst.

_Een voorbeeld van een schema voor een relationele database (van wikipedia):_
```
Klanten:
KlantID  Naam    Achternaam
1        David   Copperfield
2        Hans    Kazan
   |
   |___________
               |
Facturen:      |
FactuurID  KlantID  bedrag
1          2        10
2          1        20
3          2        20
4          2        30
5          1        40
```
Je ziet hier dat een klant in de database met het ID '1' ook in de database 'facturen' staat. Dus het ID '1' is gekoppeld aan zowel de naam, als de facturen die bij die naam horen.
De bekendste taal hiervoor is SQL(Structured Query Language)

## Object Oriented
Een object georiënteerde database is gebaseerd op informatie die gegroepeerd is in een object. Dit is een tekstbestandje in bijvoorbeeld JSON. Het idee van deze vorm was om het zo makkelijk mogelijk te maken om objecten op te slaan in de database. 
In de database heeft elk object eigenschappen die je een waarde kunt meegeven om ze uniek te maken. In ons project gebruiken we MongoDB als opslag voor de gebruikers van onze applicatie. In MongoDB krijgt elk object automatische een uniek ObjectID mee waarmee je ze kunt opzoeken. 
```
_id:605e657302a76714e6b716a5
email:"davey@test.nl"
password:"$2b$10$WskCmqe5lyrZCaoRBsja3OiVBX9uOoU22RfbnoB5gDVcUuM0j4p2O"
birthdate:"2000-11-24"
sex:"man"
__v:0
  profile:
  likes: []
  _id:605e65e002a76714e6b716a6
  name:"Davey Zaal"
  sport:"Formule1"
  bio:"Ik ben hopelijk blij nu"
  upload:"upload-1616799200711.png"
```
# Hoe passen wij dit toe
In ons project zijn er een aantal relaties tussen objecten die we gebruiken om de app functie te geven. De belangrijkste toepassing zijn de likes. Binnen de applicatie moet je mensen kunnen liken. Om bij te houden wie je geliked hebt houden we een array van likes bij: `likes[]`.  
Hierin komen dan de ObjectId's van de objecten/gebruikers die jij hebt geliked. Op deze manier kunnen we de mensen die jij geliked hebt makkelijk terugvinden en aan je laten zien. 