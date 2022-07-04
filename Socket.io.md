All documents about socket.io [here](https://socket.io/)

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

io.on("connection", (socket) => {
    console.log(socket.id);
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

const socket = io("http://localhost:3000");

socket.on("connect", () => {
    console.log(socket.id);
});
```