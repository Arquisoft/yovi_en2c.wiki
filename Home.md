# 🎮 Yovi en2c

Welcome to the **Yovi en2c** wiki! This is the hub where you'll find all project documentation, from architecture to meeting notes. We are an enthusiastic team developing an abstract strategy game as part of the Software Architecture (ASW) course at the University of Oviedo.

## 🌟 What is Yovi en2c?

**Yovi en2c** is a web platform to play **Game Y**, an abstract turn-based strategy game on a triangular board. The goal is to connect the three sides of the board before your opponent.

*   **🌐 Play now:** [https://yovi.13.63.89.84.sslip.io](https://yovi.13.63.89.84.sslip.io)
*   **🐙 Source code:** [GitHub - Arquisoft/yovi_en2c](https://github.com/Arquisoft/yovi_en2c)

## 👩‍💻 Contributors

The team that makes this possible:

| Name | GitHub | Email |
| :--- | :--- | :--- |
| Ana Pérez Bango | [@AnaPB8](https://github.com/AnaPB8) | [UO294100@uniovi.es](mailto:UO294100@uniovi.es) |
| Adriana García Suárez | [@Adrigarsu](https://github.com/Adrigarsu) | [UO300042@uniovi.es](mailto:UO300042@uniovi.es) |

And the register of all the [Team meetings](https://github.com/Arquisoft/yovi_en2c/wiki/Meetings)

**Thanks to** [Luisa Natalia Rodriguez Torres](https://github.com/Uo300047@uniovi.es) & [David Cabo Stroup](https://github.com/David-Cabo) for their contributions in the early development of the project! 🙌

## ✨ Key Features

*   **👤 User system:** Register and log in with JWT authentication.
*   **🤖 AI opponent:** Fight a bot with **5 difficulty levels** (Expert mode uses Monte Carlo!).
*   **🎲 Variable board:** Choose board size before each match.
*   **📜 History & Ranking:** Review past games and check the leaderboard.
*   **🌍 Internationalization (i18n):** Interface available in **Spanish and English**.
*   **🤝 Interoperability:** A public REST API for external bots to compete against each other.
*   **📊 Monitoring:** Track performance with **Prometheus and Grafana**.

## 🏛️ Microservices Architecture (At a glance)

The system is built as a set of independent services, orchestrated with Docker and an NGINX reverse proxy.

*   **🎨 `webapp` (Frontend):** React + TypeScript with Vite.
*   **👥 `users` (Backend - Node.js):** Manages users and their histories in MongoDB.
*   **🔑 `authentication` (Backend - Node.js):** Dedicated JWT token generation and validation.
*   **🚪 `gateway` (Backend - Node.js):** The application's doorkeeper. Routes frontend traffic to internal services.
*   **🧠 `gamey` (Game engine - Rust):** The brain of the operation. Implements all game logic and AI bots. The fastest and most robust service!
*   **🤝 `botapi` (Backend - Node.js):** The interoperability interface. Allows external bots to communicate with our `gamey` engine.

**Want the details?** Start with the [Architecture Decision Record (ADR)](Architecture-Decision-Record) and our [Development Wiki](https://github.com/Arquisoft/yovi_en2c/wiki).

## 🚀 Getting Started

1.  **Play online:** Go to [our deployment](https://yovi.13.63.89.84.sslip.io), register, and try the game.
2.  **Explore the wiki:** Use the left sidebar to navigate guides, meeting notes, and technical docs.
3.  **Run locally (development mode):**
    ```bash
    git clone https://github.com/Arquisoft/yovi_en2c.git
    cd yovi_en2c
    # Create your .env file with the required environment variables
    docker-compose up --build