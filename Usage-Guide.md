## Using SwiftPhoenixClient

Quick usage guidelines for the client

### Creating a Socket
First, you need to create the socket that will join channels, receive events, and send messages

```Swift
let socket = Socket(url: "ws://localhost:400/socket/websocket", params:["token": "Bearer 123", "user": "Full Name"])
```

This will create a Socket that is pointed to `"ws://localhost:400/socket/websocket"` with query parameters `token` and `user` appended to the URL. `params` is optional and can be left out if desired. 

### Channels and Events

Once your socket is created, you can `join` channel topics.

```Swift
let socket = Socket(url: "ws://localhost:400/socket/websocket")
socket.join(topic: "rooms:lobby", payload: ["status":"joining"]) { (channel) in
    channel.on(event: "new:msg", handler: { (payload) in
        guard let username = payload["user"], let body = payload["body"] else { return }
    })
}
```

You can join as many channels as you need to by calling `socket.join()` again

### Sending Messages

You can send message through the socket with any topic. Then you can receive events as the message sends

```Swift
socket
    .send(event: "new:msg", topic: "room:lobby", payload: ["user": "Full Name", "body": "test message"])
    .receive("ok") { (payload) in
        // This will fire on an "ok" event
    }.receive("error", handler: { (payload) in
        // This will fire on an "error" event
    })
    .always {
        // This will fire on any event
    }
```

You can also send a message within a channel
```Swift
channel.send(event: "new:msg", payload: ["user": "Full Name", "body": "test message"])
```

