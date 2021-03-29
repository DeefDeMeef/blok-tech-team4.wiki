### Topic beschreven door: Davey Zaal 
# Wat zijn websockets?
Websocket is een netwerkprotocol dat bidirectional data kan verwerken tussen de client en de server. Hoe werkt dit in een echte usecase.
Stel je hebt een chat, je wil zelf een chat versturen en chats van andere mensen ontvangen. Dan wil je niet continu je browser refreshen om te kijken of er al iets nieuws is. Om dit probleem te tackelen zijn er dus websockets. Ik heb een soort infographic gemaakt om mijn uitleg te verduidelijken:
### Infographic
![Imgur](https://i.imgur.com/B3aDv9H.png)
### Om in stappen uit te leggen wat er gebeurd:
- client opent de pagina die de data moet gaan verwerken.
- client stuurt een http request naar de server om toegang te krijgen tot de websocket.
- Wanneer de server hiermee akkoord gaat wordt er een response gegeven met een 101 switching protocol.
- Vanaf dit moment is de connectie compleet en kan data dus bidirectional (beide kanten op) gegeven of verkregen worden.

### Hoe gebruik ik dit in onze applicatie
In onze applicatie wilden we graag een chatfunctie zodat je met andere mensen kon praten over een bepaalde sport. Ik was helemaal nieuw met socket.io en hun documentatie is niet de beste die ik ooit gelezen heb. Dus het implementeren van socket.io op de manier die we graag wilden was dan ook best lastig.

#### Hoe het bij ons werkt:
- Client opent de chat pagina.
- Clientside JavaScript stuurt een request om een connectie te maken met de socket.
```js
const socket = io.connect("http://localhost:4000")
```
- De server vangt deze request op door het connection event.
- Vervolgens krijgt de server nog een request van een event genaamd "joinRoom".
```js
socket.emit('joinRoom', { username, roomUser })
```
- De server weet wat hij met dit event moet doen namelijk: een user maken en laten joinen in de socket.room die wordt aangevraagd. De room is in ons geval de sport die de gebruiker heeft geselecteerd bij het aanmaken van zijn account.
```js
socket.on('joinRoom', ({ username, roomUser }) => {
        const user = userJoin(socket.id, username, roomUser);

        socket.join(user.room)
```
- Oke, nu is de connectie gemaakt, is de user gedefinieerd en is de user zijn room gejoined om te praten over zijn favoriete sport.
- De volgende stap is het daadwerkelijke chatten! Dit doen we weer met een event die vanaf de client naar de server gaat en weer terug.
```js
messageForm.addEventListener('submit', (e) => {
  e.preventDefault()
  let msg = e.target.elements.msg.value;
  console.log(msg)

  socket.emit('chatMessage', msg)

  e.target.elements.msg.value = '';
})
```
messageForm is het formulier waarin de gebruiker zijn bericht kan typen, de functie maakt vervolgens een variable van dit bericht en emit dit met als event chatMessage. Dit event staat gedefinieerd in de server waardoor de server weet wat hij ermee moet doen.
```js
socket.on('chatMessage', message => {
  const user = getCurrentUser(socket.id)
  io.to(user.room).emit('message', formatMessage(user.username, message))
})
```
Met deze functie kan de server het bericht naar de gebruikers sturen waarvoor het bedoeld is, iedereen in dezelfde room als de huidige gebruiker dus.
Dit is in een notendop hoe een websocket werkt.

### Waarvoor kan je websocket gebruiken?
Websocket kan je voor veel dingen gebruiken eigenlijk, de meest voorkomende usecase is denk toch het chatten maar je kan ook een multiplayer game maken waarin je realtime tegen elkaar kan spelen.

### Wat wilde ik nog doen?
Het liefst wilde ik een prive chat maken maar dat is helaas anders gelopen doordat ik moest wachten op andere functies, geeft verder niet want het doel is nogsteeds behaald: een realtime chat met websocket. Verder leek het me erg gaaf om te laten zien dat een gebruiker aan het typen is, dit is niet heel moeilijk maar omdat het nu een room is met meer mensen is het een beetje apart als je telkens ziet wie er aan het typen is daarom is dit er nu uitgelaten. Kortom het is niet helemaal wat ik voor ogen had om te gaan maken maar evengoed is het toch iets geworden met een websocket en een realtime chat.

### Welke websocket package gebruiken wij?
Ik heb geen vergelijkend onderzoek gedaan naar andere websockets maar voor zover ik weet is Socket.io de meest gebruikte met ongeveer 4.3 miljoen downloads per week.
- [Socket.io](https://socket.io/)
- [NPM Link](https://www.npmjs.com/package/socket.io)

### Bronnen
- [De geweldige documentatie van Socket.io zelf](https://socket.io/docs/v3/emitting-events/)
- [YouTube: Websockets in 100 seconds & beyond with socket.io](https://www.youtube.com/watch?v=1BfCnjr_Vjg)
- [YouTube: Realtime chat with users & rooms - Socket.io, Node & Express](https://www.youtube.com/watch?v=jD7FnbI76Hg)
- [Stackoverflow](https://stackoverflow.com/)

