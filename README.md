## Server Sent Events (SSE) vs Web Sockets
Server Sent Events (SSE) and Web Sockets are both technologies used for real-time communication between a client and a server, but they have different use cases and characteristics.

### Server Sent Events (SSE)
- **Unidirectional**: SSE allows the server to push updates to the client, but not the other way around. The client cannot send messages back to the server over the same connection.
- **HTTP-based**: SSE uses standard HTTP protocols, making it easier to implement and compatible with existing web infrastructure.
- **Text-based**: SSE is designed for sending text data, typically in UTF-8 encoding.
- **Automatic Reconnection**: If the connection is lost, the client will automatically attempt to reconnect to the server.
- **Use Cases**: SSE is suitable for applications that require real time updates from the server, such as live notifications, news feeds, or stock price updates.
- **Example**: A live sports score update system where the server sends updates to the client whenever a score changes.

### Web Sockets
- **Bidirectional**: Web Sockets allow for two-way communication between the client and server
- **Persistent Connection**: Once established, the Web Socket connection remains open, allowing for continuous data exchange without the overhead of HTTP requests.
- **Binary and Text Data**: Web Sockets can handle both text and binary data,
- **Low Latency**: Web Sockets provide low latency communication, making them suitable for applications that require real-time interaction.
- **Use Cases**: Web Sockets are ideal for applications that require real-time interaction, such as chat applications, online gaming, or collaborative editing tools.
- **Example**: A real-time chat application where users can send and receive messages instantly.
- **Example Code**: 
  - **SSE**: 
    ```javascript
    const eventSource = new EventSource('/events');
    eventSource.onmessage = function(event) {
        console.log('New message:', event.data);
    };
    ```
  - **Web Sockets**: 
    ```javascript
    const socket = new WebSocket('ws://example.com/socket');
    socket.onmessage = function(event) {
        console.log('New message:', event.data);
    };
    ```