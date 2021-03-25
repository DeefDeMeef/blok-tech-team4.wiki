# Relational
Een relationele database wordt gestructureerd door tabellen waarin de rijen informatie bevatten die aan elkaar gerelateerd is. Dit wordt een record genoemd. De kolommen bepalen het soort/type informatie dat er wordt opgeslagen, eigenlijk de structuur van de record. Verschillende records kunnen aan elkaar gelinkt worden door een kolom toe te voegen die naar een record uit een andere tabel wijst.

_Een voorbeeld van een schema voor een relationele database:_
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

# Object Oriented
Een object geörienteerde database is gebaseerd op informatie die gegroepeerd is in een object.