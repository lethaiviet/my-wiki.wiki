All documents about socket.io [here](https://socket.io/)

Create a room with socket.io [here](https://socket.io/docs/v4/rooms/) 

Get started with the chat application [here](https://socket.io/get-started/chat)

### Create a server with socket.io

+ install sokect.io lib

```
npm install express socket.io
```

+ Init socket.io

```javascript
const express = require("express");
const { createServer } = require("http");
const { Server } = require("socket.io");

const app = express();
const httpServer = createServer(app);
const io = new Server(httpServer, { /* options */ });

//use io.on with 'connection' keyword to create a socket on server
io.on("connection", (socket) => {

    //when any client connect to socket will print id to the console
    console.log(socket.id);

    //wait get message from client
    socket.on("send-messages", (msg) => console.log(msg))
});

httpServer.listen(3000);
```

### Create a client with socket.io

```
npm install socket.io-client
```

+ Create a connection to socket.io server

```javascript
const { io } = require("socket.io-client");

//create socket with domain is localhost with port 3000
const socket = io("http://localhost:3000");

//connect to socket server
socket.on("connect", () => {

    //after connecting, show socket id on console
    console.log(socket.id);

    //use socket.connected to check connection is success or not
    console.log(`Currentlly, isConnected: ${socket.connected}`)

    //send message to socket server
    socket.emit("send-messages", "this is a message from client")
});


```

### More tips

Should use the snippet code below during development

```
socket.onAny((event, ...args) => {
  console.log(event, args);
});
```

### Cheatsheet
```javascript
socket.emit('message', "this is a test"); //sending to sender-client only
socket.broadcast.emit('message', "this is a test"); //sending to all clients except sender
socket.broadcast.to('game').emit('message', 'nice game'); //sending to all clients in 'game' room(channel) except sender
socket.to('game').emit('message', 'enjoy the game'); //sending to sender client, only if they are in 'game' room(channel)
socket.broadcast.to(socketid).emit('message', 'for your eyes only'); //sending to individual socketid
socket.emit(); //send to all connected clients
socket.broadcast.emit(); //send to all connected clients except the one that sent the message
socket.on(); //event listener, can be called on client to execute on server

io.emit('message', "this is a test"); //sending to all clients, include sender
io.in('game').emit('message', 'cool game'); //sending to all clients in 'game' room(channel), include sender
io.of('myNamespace').emit('message', 'gg'); //sending to all clients in namespace 'myNamespace', include sender

io.sockets.socket(); //for emitting to specific clients
io.sockets.emit(); //send to all connected clients (same as socket.emit)
io.sockets.on() ; //initial connection from a client.
```
