# Real-Time Chat Application Wiki

Welcome to the **Real-Time Chat Application** wiki! This repository contains the source code for a WebSocket-based real-time messaging application designed for scalability and reliability. Below, you'll find details about the project, setup instructions, and key features.

---

## Overview
The Real-Time Chat Application is a Java-based open-source project using **Spring Boot**, **WebSockets**, and **Redis** to provide seamless real-time messaging capabilities. The application supports:

- **Instant Messaging**: Real-time, bi-directional communication.
- **Message Persistence**: Redis is used for caching and message storage.
- **User Status Updates**: Track and display user availability.
- **Group Chats**: Support for group-based conversations.
- **Scalable Deployment**: Container orchestration ready with Docker and Kubernetes support.

---

## Features
- **Spring Boot WebSocket Integration**: Enables real-time communication.
- **Redis Backing**: Provides a lightweight and fast persistence layer.
- **Extensible Architecture**: Built with scalability and modularity in mind.
- **User-Friendly Interface**: A simple and responsive UI for web-based chat.
- **Open-Source**: Licensed under the [[GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.html)](https://www.gnu.org/licenses/gpl-3.0.html).

---

## Getting Started

### Prerequisites
Ensure the following are installed on your machine:
- **Java 17 or later**
- **Maven 3.8+**
- **Redis Server**
- **Docker (Optional)**

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/cloudnativeplayground/real-time-chat-application.git
   cd real-time-chat-application
   ```
2. Build the project:
   ```bash
   mvn clean install
   ```
3. Run the application:
   ```bash
   mvn spring-boot:run
   ```
4. Access the application at `http://localhost:8080`.

---

## Architecture

The application follows a modular design for easy extension and maintenance:
- **WebSocket Layer**: Handles real-time communication.
- **Redis Layer**: Provides caching and persistence for chat messages.
- **REST Layer**: Exposes RESTful APIs for auxiliary functionalities.
- **UI Layer**: Frontend served via static resources.

![Architecture Diagram](https://via.placeholder.com/800x400.png?text=Architecture+Diagram)

---

## Contributing

We welcome contributions from the community! To contribute:
1. Fork the repository.
2. Create a new branch for your feature or fix.
3. Submit a pull request with a detailed description.

For more details, see our [[Contributing Guidelines](https://chatgpt.com/c/6784b9ff-66b0-8013-bfe9-1995a6f5ae78#)](#).

---

## License

This project is licensed under the [[GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.html)](https://www.gnu.org/licenses/gpl-3.0.html).

---

## Maintainer
**Aditya Pratap Bhuyan**  
- [[LinkedIn Profile](https://linkedin.com/in/adityabhuyan)](https://linkedin.com/in/adityabhuyan)

---

## Useful Links
- [[Repository](https://github.com/cloudnativeplayground/real-time-chat-application)](https://github.com/cloudnativeplayground/real-time-chat-application)
- [[Issues](https://github.com/cloudnativeplayground/real-time-chat-application/issues)](https://github.com/cloudnativeplayground/real-time-chat-application/issues)
- [[Pull Requests](https://github.com/cloudnativeplayground/real-time-chat-application/pulls)](https://github.com/cloudnativeplayground/real-time-chat-application/pulls)