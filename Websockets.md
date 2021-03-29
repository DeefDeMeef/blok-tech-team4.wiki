# Wat zijn websockets?
Websocket is een netwerkprotocol dat bidirectional data kan verwerken tussen de client en de server. Hoe werkt dit in een echte usecase.
Stel je hebt een chat, je wil zelf een chat versturen en chats van andere mensen ontvangen. Dan wil je niet continu je browser refreshen om te kijken of er al iets nieuws is. Om dit probleem te tackelen zijn er dus websockets. Ik heb een soort infographic gemaakt om mijn uitleg te verduidelijken:
### Infographic
![Imgur](https://i.imgur.com/B3aDv9H.png)
### Om in stappen uit te leggen wat er gebeurd:
- client opent de pagina die de data moet gaan verwerken.
- client stuurt een http request naar de server om toegang te krijgen tot de websocket.
- Wanneer de server hiermee akkoord gaat wordt er een response gegeven met een 101 switching protocol.
- Vanaf dit moment is de connectie compleet en kan data dus bidirectional (beide kanten) op gegeven of verkregen worden.

### Hoe gebruik ik dit in onze applicatie
In onze applicatie wilden we graag een chatfunctie zodat je met andere mensen kon praten over een bepaalde sport.
