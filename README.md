# Simple Java HTTP Server

A minimal HTTP server written in Java using `ServerSocket`.
It listens on port **8080** and responds with the current date.

## 🚀 Features

* Basic HTTP/1.1 response handling
* Uses Java `ServerSocket` and `Socket`
* Returns the current server time
* Lightweight and easy to understand (good for learning networking fundamentals)

## 📂 Project Structure

```
src/
 └── server/
     └── SimpleHttpServer.java
```

## ⚙️ How It Works

1. The server starts on port `8080`
2. It waits for client connections
3. When a client connects:

   * Sends back an HTTP response
   * Displays the request headers in the console

## 🧪 How to Run

### Using Eclipse

1. Open the project in Eclipse
2. Run `SimpleHttpServer.java`
3. Open your browser and go to:

```
http://localhost:8080
```

### Using Command Line

```bash
javac server/SimpleHttpServer.java
java server.SimpleHttpServer
```

## ⚠️ Notes

* This is a basic implementation (not production-ready)
* No request parsing or routing
* Handles one request at a time
* Intended for learning purposes

## 🛠️ Possible Improvements

* Handle multiple clients (multithreading)
* Parse HTTP methods (GET, POST)
* Serve HTML files
* Add proper headers (Content-Type, Content-Length)
* Improve error handling

## 🧠 Learning Concepts

* Networking in Java
* TCP sockets
* HTTP protocol basics
* Input/Output streams

## 📜 License

This project is open-source and free to use.
