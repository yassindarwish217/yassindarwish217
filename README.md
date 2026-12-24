## Hi, I'm Yassin Darwish 👋

Engineering student at the **German University in Cairo (GUC)**. I like software that has to keep its state straight: an order seen by four different people, a board game where every turn follows the rules, and chat messages that survive a dropped connection.

- 🔭 **Currently:** building full-stack and desktop projects and learning something new with each one
- 🌍 **Languages:** Arabic (native), English (fluent), German and French (basic)
- 📫 **Reach me:** [LinkedIn](https://www.linkedin.com/in/yassin-darwish-19500b408/)

### 🎮 Doorway Derby

<a href="https://github.com/yassindarwish217/doorway-derby"><img src="https://raw.githubusercontent.com/yassindarwish217/doorway-derby/main/docs/media/gameplay.gif" alt="The first turns of a Doorway Derby match against the computer" width="640"></a>

A two-player race through a monster factory, with three game modes and Easy, Medium and Hard computer opponents.<br>
**[⬇️ Download v1.1.0 for macOS](https://github.com/yassindarwish217/doorway-derby/releases/download/v1.1.0/DoorwayDerby-1.1.0-macOS-arm64.dmg)** · [See the code](https://github.com/yassindarwish217/doorway-derby)

### 🛠️ Tech

**Languages:** Java · C# · Python · JavaScript · SQL · C<br>
**Web / Backend:** ASP.NET Core · FastAPI · WebSockets · SQL Server (stored procedures)<br>
**Desktop / Testing:** JavaFX · Maven · JUnit · xUnit<br>
**Tools:** Git · GitHub · Docker

### ⭐ Featured Projects

| Project | What it is | Stack |
| --- | --- | --- |
| [Doorway Derby](https://github.com/yassindarwish217/doorway-derby) | JavaFX board game rebuilt from a course project. One deterministic engine runs the rules for the UI, three computer opponents and a headless balance simulator. **518 tests** with an 85% coverage gate, packaged as a macOS app | Java, JavaFX, Maven, JUnit |
| [Dawra](https://github.com/yassindarwish217/dawra-marketplace) | Cairo delivery marketplace with **four roles** (customer, store, rider, admin) in English and Arabic, light and dark, with 16 demo restaurants. SQL Server stored procedures split each checkout by store, each store accepts or rejects its part, a background worker dispatches riders and auto-cancels unanswered orders, and pages update live. **144 xUnit tests**, including one where 50 customers buy the last 10 portions at the same moment and exactly 10 get them; runs anywhere with Docker | C#, ASP.NET Core, SQL Server, Docker, xUnit |

### 🤝 Team Projects

| Project | What I did | Stack |
| --- | --- | --- |
| [Real-time messaging (CSEN503)](https://github.com/youssefabotaleb20/csen503-chat) | Four-person chat app. I built the WebSocket protocol and reconnect logic: unsent messages are kept and retried, missed ones are recovered by sequence number, and IDs stop duplicates. The team's **50-client load test delivered all 980 messages** | Python, FastAPI, WebSockets, JavaScript |
