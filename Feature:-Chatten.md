#### Feature door: Davey Zaal
### Chatten in Sportify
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
### Hoe ziet dit eruit in de praktijk?
![Imgur](https://i.imgur.com/wFmp9yj.png)

### Bronnen
- [De geweldige documentatie van Socket.io zelf](https://socket.io/docs/v3/emitting-events/)
- [YouTube: Websockets in 100 seconds & beyond with socket.io](https://www.youtube.com/watch?v=1BfCnjr_Vjg)
- [YouTube: Realtime chat with users & rooms - Socket.io, Node & Express](https://www.youtube.com/watch?v=jD7FnbI76Hg)
- [Stackoverflow](https://stackoverflow.com/)