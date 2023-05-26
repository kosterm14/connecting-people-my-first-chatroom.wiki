* [Socket.io](https://github.com/kosterm14/connecting-people-my-first-chatroom/wiki/Bouwen#socketio)
* [Chatroom](https://github.com/kosterm14/connecting-people-my-first-chatroom/wiki/Bouwen#chatroom)
* [Hexagons](https://github.com/kosterm14/connecting-people-my-first-chatroom/wiki/Bouwen#hexagons)
* [History](https://github.com/kosterm14/connecting-people-my-first-chatroom/wiki/Bouwen#history)
* [States](https://github.com/kosterm14/connecting-people-my-first-chatroom/wiki/Bouwen#states)

## Socket.io
Ik begon door socket te installeren in de terminal met "npm install socket.io". Ik heb de onderstaande code van het voorbeeld dat Justus gaf in de les gekopieerd.

``` js
/* Losjes gebaseerd op https://socket.io/get-started/chat */

import * as path from 'path'

import { Server } from 'socket.io'
import { createServer } from 'http'
import express from 'express'

const app = express()
const http = createServer(app)
const ioServer = new Server(http)
const port = process.env.PORT || 4242

// Serveer client-side bestanden
app.use(express.static(path.resolve('public')))

// Start de socket.io server op
ioServer.on('connection', (client) => {
  // Log de connectie naar console
  console.log(`user ${client.id} connected`)

  // Luister naar een message van een gebruiker
  client.on('message', (message) => {
    // Log het ontvangen bericht
    console.log(`user ${client.id} sent message: ${message}`)

    // Verstuur het bericht naar alle clients
    ioServer.emit('message', message)
  })

  // Luister naar een disconnect van een gebruiker
  client.on('disconnect', () => {
    // Log de disconnect
    console.log(`user ${client.id} disconnected`)
  })
})

// Start een http server op het ingestelde poortnummer en log de url
http.listen(port, () => {
  console.log('listening on http://localhost:' + port)
})
```
Er wordt een server opgesteld en dit wordt lokaal op port 4242 geopend. Ook worden connects/disconnects afgehandeld.

``` js
let ioServer = io()
let messages = document.querySelector('section ul')
let input = document.querySelector('input')

// Luister naar het submit event
document.querySelector('form').addEventListener('submit', (event) => {
  event.preventDefault()

  // Als er überhaupt iets getypt is
  if (input.value) {
    // Stuur het bericht naar de server
    ioServer.emit('message', input.value)

    // Leeg het form field
    input.value = ''
  }
})

// Luister naar berichten van de server
ioServer.on('message', (message) => {
  addMessage(message)
})

/**
 * Impure function that appends a new li item holding the passed message to the
 * global messages object and then scrolls the list to the last message.
 * @param {*} message the message to append
 */
function addMessage(message) {
  messages.appendChild(Object.assign(document.createElement('li'), { textContent: message }))
  messages.scrollTop = messages.scrollHeight
}
```
Hier worden de messages die verstuurd worden door de gebruikers afgehandeld.

## Chatroom
In de onderstaande code is het formulier te zien waarin je getypte messages komen te staan. Als een message verzonden is wordt er een list-item aangemaakt in de unordered list.

``` html
    <section>
      <img src="assets/vtHBO-v1.0-Logo_1 1.svg" alt="">
      <ul></ul>
      <form>
        <input type="text" autocomplete="off" />
        <button><span>Send</span></button>
      </form>
    </section>
```

## Hexagons
Hier worden de decoratieve hexagons gemaakt voor in de achtergrond van de chatroom. Deze zijn er voor de Visual Thinking huisstijl.

``` html
    <section class="hexBig1"></section>
    <section class="hexBig2"></section>
```
Er worden sections aangemaakt die beide een width van 300px krijgen en een height van 275px. Ik heb gebruik gemaakt van [clippy](https://bennettfeely.com/clippy/) om een clip-path te krijgen om zo een perfecte hexagon te krijgen. Deze heb ik de gele kleur gegeven uit de Visual Thinking Styleguide.

``` css
.hexBig1, .hexBig2 {
  width: 300px;
  height: 275px;
  clip-path: polygon(25% 0%, 75% 0%, 100% 50%, 75% 100%, 25% 100%, 0% 50%);
  transform: rotate(90deg);

  background-color: var(--yellow);
```

## History
De onderstaande code zorgt ervoor dat de messages van een user niet verwijderd worden zelfs als de user de pagina verlaat. Zo kunnen meerdere users samen chatten.

<img src= "https://github.com/kosterm14/connecting-people-my-first-chatroom/assets/61830362/9297ed24-0931-48dc-a617-5ac9daa1fca8" width= 500px>

``` js
ioServer.on('connection', (client) => {
  // Stuur de history
  client.emit('history', history)

  // Luister naar een message van een gebruiker
  client.on('message', (message) => {
    // Check de maximum lengte van de historie
    while (history.length > historySize) {
      history.shift()
    }
    // Voeg het toe aan de historie
    history.push(`user ${client.id}: ` + message)
```

## States
Ik heb verschillende states toegevoegd aan mijn chatroom om zo een empty, loading en offline state te hebben. Deze zijn [hier](https://github.com/kosterm14/connecting-people-ui-stack/wiki/Bouwen) te vinden.