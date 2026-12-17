# ITE183 Laboratory 2 - HTTP and WebSocket

ITE183 - Web Systems and Technologies

Repository: [poltergit/ITE183_Lab2_Websocket](https://github.com/poltergit/ITE183_Lab2_Websocket)

## Project Description

This laboratory uses Bonezegei Scripting Language to create an HTTP server and a real-time WebSocket chat server. The server serves `public/index.html` at `/`, serves `public/404.html` for undefined routes, and broadcasts messages to every connected browser.

The implementation demonstrates:

- HTTP request handling.
- WebSocket connection and disconnection events.
- Unique client identification.
- Targeted welcome messages.
- Real-time broadcasting with `server.sendAll()`.
- Custom 404 page rendering.

## Requirements

- Bonezegei Scripting Language v1.3.3.
- Desktop browser with WebSocket support.
- Windows PowerShell or a compatible terminal.
- HTTP package installed with Bonezegei's `bzg` package manager.

## Project Files

```text
ITE183_Lab2_Websocket/
|-- app.bzg
|-- package.json
|-- .gitattributes
|-- LICENSE
|-- README.md
|-- lib/
|   |-- http.bzg
|   |-- http.json
|   `-- http/http.dll
`-- public/
    |-- index.html
    |-- 404.html
    `-- images/
        |-- bonezegei-version-verification.png
        |-- package-install-and-server-startup.png
        |-- multi-client-chat-broadcast.png
        |-- server-terminal-event-logs.png
        `-- custom-404-page.png
```

## Installation

1. Install Bonezegei v1.3.3.
2. Open a terminal in the repository directory.
3. Verify the installed version:

   ```powershell
   bonezegei -v
   ```

4. Install the HTTP package:

   ```powershell
   bzg install
   ```

Use `bzg install` instead of `npm install` because the project dependency is managed by Bonezegei.

## Running the Server

```powershell
bzg run
```

The server runs on port `8000`:

- Chat page: `http://localhost:8000/`
- WebSocket: `ws://localhost:8000`
- Custom 404 test: `http://localhost:8000/unknown-page`

Keep the terminal open during testing.

## Testing Procedure

1. Run `bonezegei -v` and confirm the required version.
2. Run `bzg install`.
3. Run `bzg run`.
4. Open `http://localhost:8000/` in two browser tabs or windows.
5. Confirm that each tab displays **Connected**.
6. Send a message from one tab.
7. Confirm that both tabs display the broadcast.
8. Check the terminal for connection IDs, messages, HTTP requests, and disconnections.
9. Open `http://localhost:8000/unknown-page` and confirm the custom 404 page appears.

## Server Variables and Event Handlers

`app.bzg` uses the following main values:

| Name | Value or parameter | Purpose |
|---|---|---|
| `server` | `http(8000)` | Creates the HTTP and WebSocket server on port `8000`. |
| `path` | HTTP request path | Determines whether the server sends the chat page or the 404 page. |
| `clientId` | Assigned by the server | Identifies a connected WebSocket client. |
| `message` | Text received from a browser | Stores an incoming chat message. |

| Handler | Purpose |
|---|---|
| `server.get` | Sends `public/index.html` for `/` and `public/404.html` for other paths. |
| `server.onConnect` | Logs a connection and sends a welcome message to one client. |
| `server.onData` | Logs the sender and broadcasts `User <clientId>: <message>` to all clients. |
| `server.onDisconnect` | Logs when a client disconnects. |
| `server.run` | Starts the server. |

## Browser Variables and Events

The client in `public/index.html` uses these main values:

| Name | Purpose |
|---|---|
| `wsUrl` | Connects to `ws://localhost:8000`. |
| `socket` | Stores the WebSocket connection. |
| `statusElement` | Displays Connecting, Connected, Disconnected, or Connection error. |
| `messagesElement` | Contains chat messages. |
| `composer` | Processes the message form submission. |
| `messageInput` | Stores the text entered by the user. |
| `sendButton` | Sends messages through the form. |

The browser enables sending only after `socket.onopen`, receives broadcasts through `socket.onmessage`, and disables sending through `socket.onclose`.

## Application Flow

1. The browser requests `/` over HTTP.
2. `server.get` sends `public/index.html`.
3. The page creates a WebSocket connection to `ws://localhost:8000`.
4. `server.onConnect` identifies the client and sends a welcome message.
5. The browser sends submitted text with `socket.send()`.
6. `server.onData` receives the text and broadcasts it using `server.sendAll()`.
7. Both browser tabs display the broadcast through `socket.onmessage`.
8. `server.onDisconnect` logs a closed connection.

## Screenshot Verification

### Bonezegei Version

![Bonezegei version verification](<public/images/bonezegei-version-verification.png>)

The uploaded terminal screenshot displays Bonezegei v1.3.4a. The laboratory requires v1.3.3. Re-run the version check using v1.3.3 before final submission if exact version compliance is enforced.

### Package Installation and Server Startup

![Package installation and server startup](<public/images/package-install-and-server-startup.png>)

The screenshots show `bzg install` reading `package.json` and `bzg run` starting `app.bzg` on port `8000`.

### Multi-Client Chat Broadcast

![Two browser clients demonstrating broadcast messages](<public/images/multi-client-chat-broadcast.png>)

Two browser windows remain connected and display the same system and chat messages. Messages are prefixed with the sender's client ID, confirming that `server.sendAll()` broadcasts to both active clients.

### Server Event Logs

![Terminal logs for HTTP, WebSocket, message, and disconnection events](<public/images/server-terminal-event-logs.png>)

The terminal records HTTP requests, WebSocket client IDs `0` and `1`, received messages, and the disconnection of client `1`. The `/favicon.ico` entries are browser icon requests.

### Custom 404 Page

![Custom 404 page](<public/images/custom-404-page.png>)

Visiting an undefined route sends `public/404.html` and displays a custom **Page not found** page with a link back to the chat page.

## Troubleshooting

- If the server does not start, verify that Bonezegei is installed and run `bzg install`.
- If port `8000` is occupied, stop the existing process before running `bzg run`.
- If the browser cannot connect, confirm that the terminal server is running.
- If messages do not appear in both tabs, confirm that both tabs display **Connected** and send a non-empty message.

## License

This project is released under the MIT License. See [LICENSE](LICENSE).
