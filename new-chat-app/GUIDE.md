# Chat Application Implementation Guide

This guide will help you build a chat application backend and frontend, mirroring the structure of the `CO3094-weaprous` project. You have been provided with the directory structure and empty files. Your task is to implement the logic.

## Project Overview

This project is a custom web server and chat application built with Python. It uses low-level socket programming to handle HTTP requests and serves a frontend application.

## Directory Structure

- **`apps/`**: Contains the application logic.
    - `sampleApp.py`: This will contain the specific logic for your chat application (e.g., handling message endpoints).
- **`cert/`**: Directory for SSL/TLS certificates (if you implement HTTPS).
- **`config/`**: Configuration files.
    - `proxy.conf`: Configuration for the proxy server.
- **`daemon/`**: The core server logic.
    - `backend.py`: The main server loop that listens for connections.
    - `httpadapter.py`: Handles parsing of HTTP requests and generation of responses.
    - `request.py`: Defines the `Request` class to store parsed HTTP request data.
    - `response.py`: Defines the `Response` class to construct HTTP responses.
    - `proxy.py`: Logic for the proxy server.
    - `utils.py`: Utility functions.
- **`static/`**: Static assets for the frontend.
    - `css/`, `images/`, `js/`: Folders for styles, images, and scripts.
- **`www/`**: HTML files served by the backend.
    - `index.html`: The main chat interface.
    - `login.html`: The login page.
- **`start_backend.py`**: Entry point to start the backend server.
- **`start_proxy.py`**: Entry point to start the proxy server.

## Implementation Steps

### Phase 1: Core Server Logic (`daemon/`)

1.  **Request and Response (`daemon/request.py`, `daemon/response.py`)**:
    *   Implement a `Request` class to parse raw HTTP data (headers, method, path, body).
    *   Implement a `Response` class to format data into a valid HTTP response string.

2.  **HTTP Adapter (`daemon/httpadapter.py`)**:
    *   Create an `HttpAdapter` class.
    *   Implement methods to read from a socket, parse the request using your `Request` class, and route it to the appropriate handler.

3.  **Backend Server (`daemon/backend.py`)**:
    *   Use Python's `socket` module to create a TCP server.
    *   Bind to an IP and Port (e.g., 127.0.0.1:9000).
    *   Listen for incoming connections.
    *   Accept connections and spawn a new thread (using `threading`) to handle each client via the `HttpAdapter`.

### Phase 2: Application Logic (`apps/`)

1.  **Chat Application (`apps/sampleApp.py`)**:
    *   Define functions to handle specific routes (e.g., `/login`, `/send_message`, `/get_messages`).
    *   These functions should take a `Request` object and return a `Response` object.
    *   Implement simple in-memory storage (or use a file/db) for users and messages.

### Phase 3: Entry Points

1.  **Start Script (`start_backend.py`)**:
    *   Import your backend logic.
    *   Parse command-line arguments (IP, Port).
    *   Initialize and run the server.

### Phase 4: Frontend (`www/` and `static/`)

1.  **HTML/CSS**:
    *   Create a login form in `www/login.html`.
    *   Create the chat UI in `www/index.html` (message list, input field, send button).
    *   Style them using `static/css/styles.css`.

2.  **JavaScript**:
    *   Write JS to fetch data from your backend API.
    *   Use `fetch` or `XMLHttpRequest` to POST messages and GET updates.

## Running the Application

Once implemented, you should be able to run the backend:

```bash
python3 start_backend.py --server-port 9000
```

And then access the application in your browser at `http://127.0.0.1:9000/index.html`.
