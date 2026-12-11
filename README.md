# Private Knowledge Vault

A backend-focused application built with Go, currently under development. This project is an exploration of backend architecture, HTTP request handling, middleware, and WebSocket communication, with the goal of building a reusable foundation for a knowledge management application.

## Tech Stack

- **Language:** Go 1.25
- **HTTP Server:** Go `net/http`
- **WebSockets:** Gorilla WebSocket
- **Architecture:** Modular handlers, routes and middleware

## Current Implementation

### 1. HTTP Server and Routing
- Configured an HTTP server using Go's standard `net/http` package.
- Organized request handling into separate handler and route packages.
- Implemented basic HTTP endpoints.

### 2. Middleware
- Implemented two custom middleware layers.
- Explored request pre-processing and post-processing.
- Added logging around handler execution.

### 3. WebSocket Communication
- Integrated Gorilla WebSocket.
- Implemented HTTP-to-WebSocket connection upgrading.
- Established a persistent client-server connection.
- Implemented text message reading and server responses.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Basic health check response |
| GET | `/hello` | Returns a greeting response |
| GET | `/ws` | WebSocket connection endpoint |

## Project Structure

```text
private-knowledge-vault/
│
├── handlers/
│   ├── health.go
│   └── websocket.go
│
├── routes/
│   └── routes.go
│
├── main.go
├── go.mod
└── go.sum
```

## Getting Started

### Prerequisites
- Go 1.25 or later
- Git

### Clone the repository

```bash
git clone https://github.com/Kashish-Malhotra/private-knowledge-vault.git
cd private-knowledge-vault
```

### Download dependencies

```bash
go mod download
```

### Run the application

```bash
go run .
```

The server starts on:

```text
http://localhost:8080
```

## Testing the Endpoints

### Health Check

```bash
curl http://localhost:8080/health
```

### Hello Endpoint

```bash
curl http://localhost:8080/hello
```

### WebSocket

Open your browser's developer console and run:

```javascript
const ws = new WebSocket("ws://localhost:8080/ws");

ws.onopen = () => {
    console.log("Connected");
    ws.send("Hello from client");
};

ws.onmessage = (event) => {
    console.log("Server:", event.data);
};
```

The server responds with:

```text
Hello, WebSocket!
```

## Development Status

This project is actively being developed. The current focus is on understanding and implementing core backend components before expanding into the actual knowledge management functionality.

Authentication, database integration and additional application features are planned for future development.

---

**Author:** Kashish Malhotra

**GitHub:** [Kashish-Malhotra](https://github.com/Kashish-Malhotra)
