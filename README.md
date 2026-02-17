Spring Boot WebSocket Chat

A simple real-time chat application built using Spring Boot and WebSocket. This project demonstrates how to configure WebSockets in a Spring Boot backend and enable real-time message exchange between connected clients.

## Overview

This is a basic chat application using Spring Boot’s WebSocket integration. WebSockets provide full-duplex communication between client and server, allowing the server to push messages in real time without repeated HTTP requests.

## Features

✔ Real-time messaging between connected clients
✔ Uses Spring Boot WebSocket and STOMP for messaging
✔ Simple frontend to interact with the chat server

## Technologies Used

Java

Spring Boot

Spring WebSocket

STOMP messaging protocol

HTML, CSS, JavaScript

⚙️ Requirements

Before running the project, make sure you have the following installed:

Java JDK 11+

Maven 3.x

📥 Installation

Clone the repository

git clone https://github.com/r0han-Mat/springboot-websocket-chat.git


Navigate into the project

cd springboot-websocket-chat


Build the project

mvn clean install


Run the application

mvn spring-boot:run


Or run the packaged jar:

java -jar target/*.jar

💬 Usage

Open your browser and go to:

http://localhost:8080


Enter a username and join the chat.

Open multiple tabs/windows to simulate real-time chatting between users.

Messages you send from one client should appear instantly in others.

## Project Structure
├── src
│   ├── main
│   │   ├── java
│   │   │   └── (Spring Boot backend + WebSocket config/controller)
│   │   └── resources
│   │       └── static (frontend files: HTML/JS/CSS)
├── pom.xml
├── mvnw
├── mvnw.cmd
└── .gitignore

## Contributing

Contributions are welcome! If you find bugs or have ideas for improvements:

Fork the repo

Create a new branch (git checkout -b feature)

Make your changes

Submit a pull request

## License

This project has no license specified—feel free to adapt and modify it as needed.
