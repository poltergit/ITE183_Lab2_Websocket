# ITE183 Laboratory 2: HTTP and WebSocket

**Course:** ITE183 - Web Systems and Technologies

**Repository:** [poltergit/ITE183_Lab2_Websocket](https://github.com/poltergit/ITE183_Lab2_Websocket)

**License:** MIT

## Introduction

This project is a small web application built with Bonezegei Scripting Language (BZG). It serves a chat page over HTTP and uses a WebSocket connection to exchange messages between the browser and the server. Multiple browser tabs can connect at once, and a message sent by one client is broadcast to all clients connected at that time.

The activity focuses on three related ideas. HTTP delivers the initial web page and handles requests for unknown paths. WebSocket keeps a two-way connection open after the page loads. Event handlers on the server respond to connections, incoming messages, and disconnections. Combining these parts makes it possible to build a simple live application without repeatedly reloading the page.

## Learning Objectives

The implementation provides practice with:

- Starting an event-driven HTTP and WebSocket server.
- Serving a browser client and a custom not-found page.
- Responding to WebSocket connection and disconnection events.
- Identifying connected clients with server-assigned IDs.
- Sending a message to one client and broadcasting messages to all clients.
- Verifying multi-client behavior using separate browser windows.

## Interpreter Version

The activity instructions specify Bonezegei v1.3.3. I was unable to downgrade my installed interpreter, so I completed and tested the project with Bonezegei v1.3.4 on Windows (build v1.3.4a). The version screenshot below records the version used. The application behavior described in this report was verified in that environment; testing with v1.3.3 has not been performed.

## Requirements

- Bonezegei Scripting Language. The activity specifies v1.3.3; this project was tested with v1.3.4 (Windows build v1.3.4a).
- A desktop browser with WebSocket support.
- PowerShell or another terminal.
- The Bonezegei `bzg` package manager and the HTTP package declared in `package.json`.

## Project Structure

```text
ITE183_Lab2_Websocket/
|-- app.bzg                  # HTTP server and WebSocket event handlers
|-- package.json             # Project metadata and HTTP package dependency
|-- .gitattributes           # GitHub language highlighting for .bzg files
|-- LICENSE                  # MIT License
|-- README.md                # Project and activity documentation
|-- lib/
|   |-- http.bzg             # BZG binding for the HTTP/WebSocket library
|   |-- http.json            # Library function metadata
|   `-- http/http.dll        # Native library used by the BZG binding
`-- public/
    |-- index.html           # Chat page and browser WebSocket client
    |-- 404.html             # Custom not-found page
    `-- images/              # Screenshots used in this report
        |-- bonezegei-version-verification.png
        |-- package-install-and-server-startup.png
        |-- multi-client-chat-broadcast.png
        |-- server-terminal-event-logs.png
        `-- custom-404-page.png
```

The `.gitattributes` file contains `*.bzg linguist-language=JavaScript`, which asks GitHub to display BZG source files with JavaScript-style highlighting. The HTTP library files are installed and used by Bonezegei; they are not application source files to rewrite manually.

## Installation and Startup

Open a terminal in the project directory and check the interpreter:

```powershell
bonezegei -v
```

Install the declared HTTP dependency with Bonezegei:

```powershell
bzg install
```

The dependency is declared in `package.json`; `bzg install` reads that manifest and installs the package into the project library directory. This is a Bonezegei dependency, so use `bzg` rather than `npm install`.

Start the application:

```powershell
bzg run
```

The application listens on port `8000`. Keep the server process running while you test it.

| Purpose | Address |
|---|---|
| Chat page | `http://localhost:8000/` |
| WebSocket endpoint | `ws://localhost:8000` |
| Custom not-found page test | `http://localhost:8000/unknown-page` |

## Implementation Discussion

### HTTP server and routes

`app.bzg` loads `lib/http.bzg` and calls `http(8000)` to create the server. The `server.get` callback receives the requested `path` and request `data`. It logs each path, sends `public/index.html` for `/`, and sends `public/404.html` for any other path. This makes the chat page the single valid page route in this small demonstration.

The custom not-found page is visibly returned for unknown paths. One implementation detail is worth noting: with the installed HTTP library, `sendFile("public/404.html")` serves the custom page body with HTTP status **200 OK**, rather than a protocol-level **404 Not Found** status. The page-rendering behavior is verified, but a strict HTTP status-code 404 is not currently produced by this route.

### WebSocket connection lifecycle

After the browser loads, its JavaScript opens a WebSocket connection to `ws://localhost:8000`. The server's `onConnect` handler receives the server-assigned `clientId`, logs the connection, and calls `server.send()` to deliver a welcome message only to that client. This targeted send distinguishes a private connection response from a room-wide broadcast.

When a browser submits a non-empty message, it sends the text through the open WebSocket. The server's `onData` handler receives the message and sender ID, logs both, and calls `server.sendAll()` with a message prefixed by the sender's ID. Every connected browser receives the same broadcast. When a client closes its connection, `onDisconnect` logs the ID. The server does not store a chat history: messages are delivered to clients that are connected when the broadcast occurs.

### Browser chat client

`public/index.html` contains the user interface and the client-side JavaScript. At page load, the status displays a connecting state and the message input and Send button are disabled. Once the WebSocket opens, the client displays **Connected**, enables those controls, and adds a connection notice to the chat log.

The submit handler trims the input, ignores empty text, and checks that the socket is open before sending. Incoming WebSocket data is added to the message log as text, and the log scrolls to the newest entry. On a closed connection, sending is disabled; on a connection error, the page displays an error status and a message suggesting that the user check the server.

## Variables and Event Handlers

### Server-side values in `app.bzg`

| Name | Where it is used | Purpose |
|---|---|---|
| `server` | `var server = http(8000)` | Holds the server instance used for HTTP and WebSocket operations. |
| `path` | `server.get = function (path, data)` | Holds the requested HTTP route, such as `/` or `/unknown-page`. |
| `data` | `server.get` parameter | Receives request data from the library callback; this application does not otherwise use it. |
| `clientId` | `onConnect`, `onData`, `onDisconnect` | Identifies the client involved in the WebSocket event. |
| `message` | `onData` parameter | Contains text received from a WebSocket client. |

### Server-side event handlers

| Handler | Event and response |
|---|---|
| `server.get` | Logs the HTTP path and serves either the chat page or custom not-found page. |
| `server.onConnect` | Logs the new client ID and sends that client a welcome message with `server.send()`. |
| `server.onData` | Logs the sender and text, then broadcasts a client-prefixed message with `server.sendAll()`. |
| `server.onDisconnect` | Logs the ID of the client that disconnected. |
| `server.run()` | Starts the server after handlers are assigned. |

### Browser-side values in `public/index.html`

| Name | Purpose |
|---|---|
| `wsUrl` | Holds the WebSocket address, `ws://localhost:8000`. |
| `statusElement` | References the status label and its connection-state styling. |
| `messagesElement` | References the chat log where system notices and received messages appear. |
| `emptyElement` | References the initial empty-state message, removed when the first message arrives. |
| `composer` | References the form that handles message submission. |
| `messageInput` | References the text field containing the user's message. |
| `sendButton` | References the form's Send button. |
| `socket` | Holds the browser's `WebSocket` instance. |
| `event.data` | Contains the message data delivered by the WebSocket `onmessage` event. |

The helper functions `setStatus()` and `addMessage()` update the connection indicator and chat log. The `connect()` function creates the socket and assigns its `onopen`, `onmessage`, `onclose`, and `onerror` handlers.

## Testing Procedure and Results

1. Run `bonezegei -v` and record the installed interpreter version.
2. Run `bzg install` and confirm that the HTTP dependency is installed.
3. Run `bzg run` and confirm that the server starts on port `8000`.
4. Open `http://localhost:8000/` in two browser windows or tabs.
5. Confirm that both clients show **Connected** and receive the welcome message.
6. Send a message from either window and confirm it appears in both.
7. Check the terminal for HTTP requests, connection IDs, received messages, and disconnect events.
8. Open `http://localhost:8000/unknown-page` and confirm the custom not-found page appears.

The screenshots show successful package installation and startup, two connected clients displaying identical broadcasts, and terminal logs for connections, messages, and a disconnection. The not-found page was also loaded and captured. As noted above, the installed library returns HTTP 200 for the not-found page even though its content is the custom 404 page.

## Screenshot Evidence

### Interpreter version

![Bonezegei version verification](<public/images/bonezegei-version-verification.png>)

The terminal shows Bonezegei Script Interpreter v1.3.4, build v1.3.4a, on Windows. The activity specified v1.3.3; the version note above explains why this project was run with v1.3.4.

### Dependency installation and server startup

![Package installation and server startup](<public/images/package-install-and-server-startup.png>)

This terminal evidence shows `bzg install` reading the project dependency configuration and `bzg run` starting the application on port `8000`.

### Multi-client broadcast

![Two browser clients demonstrating broadcast messages](<public/images/multi-client-chat-broadcast.png>)

Both browser windows show an active connection and the same welcome and chat messages. The `User 0` and `User 1` prefixes correspond to the sender IDs supplied to the server's data handler.

### Server event output

![Terminal logs for HTTP, WebSocket, message, and disconnection events](<public/images/server-terminal-event-logs.png>)

The terminal shows page requests, client connections, messages received from both clients, and a disconnection. Browser requests for `/favicon.ico` are also logged; they are ordinary browser icon requests and are handled like other non-root paths by the current route callback.

### Custom not-found page

![Custom 404 page](<public/images/custom-404-page.png>)

Opening an undefined path displays the custom **Page not found** page and its link back to the chat. The HTTP status-code behavior is described in the HTTP discussion above.

## Discussion and Limitations

The two-browser test demonstrates the central purpose of the activity: WebSocket connections remain open while users exchange messages, and a message from one client reaches the other active clients without refreshing the page. Client IDs make the terminal output and broadcast sender clear. The HTTP route and WebSocket callbacks also demonstrate how one application can serve a page and then handle a separate, persistent communication channel.

This is a local classroom example, not a production chat service. It has no authentication, user-selected display names, persistent message history, or TLS configuration. Its browser WebSocket URL is intentionally `ws://localhost:8000`, and the custom not-found file is served with HTTP 200 by the current library's `sendFile` method. Those limitations should be considered before using the example outside the local activity.

## Troubleshooting

- **The server does not start:** Confirm that Bonezegei is installed, run `bzg install`, and check whether another process is already using port `8000`.
- **The browser stays on Connecting:** Keep `bzg run` active and open the page through `http://localhost:8000/`; do not open `public/index.html` directly from disk.
- **The chat is not synchronized:** Confirm both browser windows show **Connected**, then send a non-empty message.
- **A route shows the not-found content:** This is expected for any path other than `/`. The page content is custom, although the library currently responds with HTTP 200.

## Conclusion

This project completes the main implementation goals of Laboratory 2: it starts an HTTP/WebSocket server, serves a browser client and custom not-found page, handles WebSocket connection lifecycle events, and broadcasts messages between active clients. The included terminal and browser screenshots document the test process and results. The interpreter version difference and the HTTP status behavior of the not-found route are reported explicitly so the submission reflects what was actually tested.

## License

This project is released under the MIT License. See [LICENSE](LICENSE).
