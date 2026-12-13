Yassin Darwish

I’m a Computer Engineering student interested in how software manages state, from marketplace orders and board-game turns to messages that need to survive a dropped connection.

## Dawra · Local delivery marketplace

**C# · ASP.NET Core · SQL Server**

One order looks different to a customer, a restaurant, a rider, and an admin. I built Dawra around those four views and used SQL Server stored procedures for operations such as placing orders and assigning deliveries.

[![Dawra home page showing the marketplace and four role entry points](https://raw.githubusercontent.com/yassindarwish217/dawra-marketplace/main/docs/screenshots/homepage.jpg)](https://github.com/yassindarwish217/dawra-marketplace)

[Explore the project and setup](https://github.com/yassindarwish217/dawra-marketplace) · [Follow the checkout code](https://github.com/yassindarwish217/dawra-marketplace/blob/main/Features/Customer/Shop.cs)

## DoorDasH · JavaFX board game

The Java engine owns movement, energy, and turn order. JavaFX shows how each roll or card changed the board, and CSV files define the cards and special cells.

[See the game and run it](https://github.com/yassindarwish217/DoorDash-Game) · [Read the board engine](https://github.com/yassindarwish217/DoorDash-Game/blob/main/src/game/engine/Board.java)

## CSEN503 · Real-time messaging system

**Python · FastAPI · WebSocket · HTTP/SSE · SQLite · JavaScript**

Our four-person team built a browser-based chat app with private and group conversations. I implemented the custom WebSocket protocol and its reconnect logic. When a connection drops, the browser keeps unsent and unacknowledged messages locally. After reconnecting, it requests missed messages using the last sequence number it received and retries pending messages with their original IDs. The server uses those IDs to prevent duplicate delivery.

I also fixed silent disconnect detection for both WebSocket and HTTP/SSE. In a local browser outage test, the dashboard removed the disconnected clients in about 5 and 8 seconds, respectively, and each recovered its missed messages once, in order. The team’s separate 50-client load test delivered all 980 expected message copies.

[Explore the team repository](https://github.com/youssefabotaleb20/csen503-chat) · [Read the WebSocket protocol spec](https://github.com/youssefabotaleb20/csen503-chat/blob/main/docs/protocol-spec.md) · [See my reliability fixes](https://github.com/youssefabotaleb20/csen503-chat/commit/e4dca460b8a1cbdce6655d006e71ca7cbb88e0de)

[LinkedIn](https://www.linkedin.com/in/yassin-darwish-19500b408/)
