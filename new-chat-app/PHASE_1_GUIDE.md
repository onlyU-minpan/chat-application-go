# Phase 1: Core Server Logic & HTTP Basics

This guide focuses on building the engine of your chat application: the HTTP server. Since you are new to HTTP, we will start with the concepts.

## Part 1: Understanding HTTP (HyperText Transfer Protocol)

HTTP is a text-based protocol. When a browser (client) wants a webpage, it sends a block of text to the server. The server processes it and sends a block of text back.

### 1. The HTTP Request
This is what the client sends to your server. It has three parts:

1.  **Request Line**: Contains the **Method**, **Path**, and **HTTP Version**.
    *   *Example*: `GET /index.html HTTP/1.1`
    *   **Method**: What action to perform (`GET` to retrieve, `POST` to send data).
    *   **Path**: The resource address (e.g., `/login`, `/css/styles.css`).
2.  **Headers**: Key-Value pairs providing more info.
    *   *Example*: `Host: localhost:9000`
    *   *Example*: `Content-Length: 25` (Size of the body in bytes).
3.  **Body** (Optional): Data sent with the request (used in `POST` requests, like login credentials).
    *   Separated from headers by a **blank line** (`\r\n`).

**Raw Request Example:**
```http
POST /login HTTP/1.1
Host: localhost:9000
Content-Type: application/x-www-form-urlencoded
Content-Length: 13

user=me&pw=123
```

### 2. The HTTP Response
This is what your server sends back. It also has three parts:

1.  **Status Line**: **HTTP Version**, **Status Code**, and **Reason Phrase**.
    *   *Example*: `HTTP/1.1 200 OK` (Success)
    *   *Example*: `HTTP/1.1 404 Not Found` (Resource doesn't exist)
2.  **Headers**: Metadata about the response.
    *   *Example*: `Content-Type: text/html` (Telling the browser it's receiving HTML).
3.  **Body**: The actual content (HTML code, image data, JSON).

**Raw Response Example:**
```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 20

<h1>Hello World</h1>
```

---

## Part 2: Implementation Guide

We will implement the files in `daemon/` to handle these raw text messages.

### Step 1: The Request Object (`daemon/request.py`)

**Goal**: Create a class that takes raw bytes from the socket and parses them into easy-to-use attributes.

**Tasks**:
1.  Define a class `Request`.
2.  In `__init__`, it should accept the raw request data (bytes or string).
3.  **Parsing Logic**:
    *   Split the data into **Header Section** and **Body Section** using the double newline `\r\n\r\n`.
    *   Split the **Header Section** into lines.
    *   **Line 1**: Parse the `method`, `path`, and `version`.
    *   **Remaining Lines**: Parse headers into a dictionary (e.g., `self.headers['Content-Length']`).
    *   Store the **Body** in `self.body`.

### Step 2: The Response Object (`daemon/response.py`)

**Goal**: Create a class that helps you build the raw response string easily.

**Tasks**:
1.  Define a class `Response`.
2.  It should allow setting the `code` (e.g., 200), `headers` (dict), and `body` (bytes or string).
3.  Implement a method (e.g., `to_bytes()` or `__bytes__`) that constructs the final message:
    *   Start with `HTTP/1.1 {code} {reason}\r\n`.
    *   Loop through headers and add `Key: Value\r\n`.
    *   Add the blank line `\r\n`.
    *   Append the `body`.

### Step 3: The HTTP Adapter (`daemon/httpadapter.py`)

**Goal**: This is the "manager" that sits between the raw network socket and your logic.

**Tasks**:
1.  Define class `HttpAdapter`.
2.  Implement a method `handle_request(request_obj)`.
    *   This method will eventually look at `request_obj.path` and decide what to do (e.g., if path is `/index.html`, read that file).
    *   For now, just return a simple "Hello" `Response` object to test.

### Step 4: The Backend Server (`daemon/backend.py`)

**Goal**: The main loop that waits for connections.

**Tasks**:
1.  Import `socket` and `threading`.
2.  Create a function `create_backend(ip, port)`.
3.  **Socket Setup**:
    *   `server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)`
    *   `server_socket.bind((ip, port))`
    *   `server_socket.listen(5)`
4.  **Accept Loop**:
    *   Use a `while True` loop.
    *   Call `client_socket, addr = server_socket.accept()`.
    *   **Crucial**: Read data from `client_socket` (e.g., `data = client_socket.recv(1024)`).
    *   Pass this data to your `Request` class.
    *   Pass the `Request` object to `HttpAdapter`.
    *   Get the `Response` object back, convert it to bytes, and send it back via `client_socket.sendall()`.
    *   Close the `client_socket`.

### Next Steps
Once you have these 4 files set up, you can run `start_backend.py` (which calls `daemon/backend.py`) and try to visit your server in a browser.
