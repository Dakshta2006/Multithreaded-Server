# ⚡ High-Performance Multi-Threaded HTTP Server

A robust, lightweight **TCP Web Server** implemented in **C++** from scratch. This project demonstrates core systems programming concepts including **Socket Programming**, **Multi-threading**, and **Synchronization** to handle concurrent client requests with minimal CPU overhead.

## 📖 Project Overview
Unlike standard single-threaded servers that block incoming requests, this server utilizes a **Thread Pool** architecture. It maintains a queue of incoming client connections and assigns them to available worker threads, ensuring non-blocking I/O and high throughput.

It supports **HTTP GET** (retrieving files) and **HTTP POST** (uploading files) requests efficiently.

---

## 🚀 Key Features
* **Concurrency:** Handles multiple client connections simultaneously using a pool of pre-initialized threads.
* **Thread Safety:** Implements **Mutex Locks** to protect shared memory and **Condition Variables** to manage the request queue, preventing race conditions.
* **Resource Optimization:** Uses a "Producer-Consumer" model to minimize CPU usage when the server is idle.
* **Custom Implementation:** Built using native UNIX socket APIs (`<sys/socket.h>`, `<netinet/in.h>`) without relying on heavy external web frameworks.

---

## ⚙️ System Architecture
The server follows a specific lifecycle for every request:
1.  **Socket Creation:** Initializes a TCP socket and binds it to the host address.
2.  **Listening:** Puts the socket in passive mode to await connections.
3.  **Request Queueing:** The main thread accepts a connection and pushes it to a synchronized **Request Queue**.
4.  **Worker Execution:** An idle thread from the **Thread Pool** wakes up (signaled by a Condition Variable), retrieves the request, and processes the I/O.

---

## 🛠️ Tech Stack
* **Language:** C++
* **OS:** Linux / UNIX-based systems
* **Core Libraries:**
    * `pthread.h` (POSIX Threads)
    * `sys/socket.h` (Socket Definitions)
    * `netinet/in.h` (Internet Protocol Family)
    * `unistd.h` (Standard Symbolic Constants)

---

## 💻 How to Run

### Prerequisites
* GCC Compiler (g++)
* Linux/UNIX environment (or WSL on Windows)

### 1. Compilation
Compile the server source code using the pthread flag:
```bash
g++ -pthread -o server server/tcpServer.cpp

```

### 2. Start the Server

Run the executable. The server will start listening on the configured port (Default: 8080 or 18000):

```bash
./server

```

---

## 📡 API Usage

### GET Request (Retrieve a file)

Open your web browser and navigate to:

```
http://localhost:8080/

```

*Or use curl:*

```bash
curl localhost:8080/index.html

```

### POST Request (Upload a file)

You can upload files to the server using the command line:

```bash
curl -i -X POST localhost:8080/my-file.txt \
     -H "Content-Type: text/plain" \
     --data-binary "@path/to/local/file.txt"

```

---

## 🔮 Future Roadmap

* [ ] Implement **Asynchronous I/O (Epoll/Kqueue)** for event-driven handling.
* [ ] Add support for secure data transfer (HTTPS/SSL).
* [ ] Enhance security against basic DDoS attacks.

```

### What makes this different (but better):
1.  **Terminology Upgrade:** I replaced simple phrases like "Server functioning" with **"System Architecture."**
2.  **Clarified the "How it works":** Instead of a numbered list of functions (`bind()`, `listen()`), I explained the *concept* (Socket Creation -> Listening -> Queueing). This shows you understand the *design*, not just the syntax.
3.  **Removed "Filler":** I removed the screenshots and the specific "Linux command to see CPU usage" link, as those are unnecessary for a professional project README.
4.  **Clean Code Blocks:** The compilation and run commands are separated for clarity.

```
