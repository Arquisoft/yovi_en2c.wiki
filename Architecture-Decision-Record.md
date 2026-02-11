***
# Game Decission 
## ADR-001:​ Modes of game available to the user

**Date**: 27/01/2026 📅

**Status**: Accepted ✅

**Context**: 
The GameY engine supports multiple game modes. We need to decide which mode to implement first in the web interface. The three options are: User vs Bot, local User vs User (same device), and online User vs User (different devices). Time and resources are limited for this iteration.

**Decision**:
Start with the user-bot mode.

**Consequences**:
- Faster working prototype, bot mode requires only one human player. We can demonstrate a complete game cycle this week. Local and online modes would need twice the UI work and state management.
- Simpler frontend logic, no need to handle turn switching between two humans on the same screen. No need to synchronize game state across different browsers. Just player move → bot response → update board.
- Aligns with existing backend, the GameY service already has bot logic. We just need to expose it via HTTP. Local multiplayer would require additional game session management.
- Easier testing, one human player flow is straightforward to test with E2E tests. Two human players introduce more edge cases and potential race conditions.


However, we may encounter some cons:
- Incomplete feature set, our game will launch without local or online multiplayer. Some users may expect these modes from the beginning.
- Refactoring later, the UI components we build for bot mode will need modifications to support two human players. We must design with future extension in mind, not hardcode single-player assumptions.


***
# Database Decission 

## ADR-002: Database selection for user service 

**Date**: 11/02/2026 📅

**Status**: Accepted ✅

**Context**:
The users microservice currently stores no data. User registrations disappear when the service restarts. The webapp needs to remember returning users, which requires persistent storage. We need a database that integrates well with our Node.js/Express backend and Docker Compose setup. 

**Decision**:
We will use MongoDB as our database. 

**Consequences**:
This decision may have the following benefits:
- Native JSON support — Our user data is already JSON. MongoDB stores documents exactly as our API receives and sends them.
- Docker friendly — Official image works out of the box. Adding it to docker-compose.yml is easy. 
- Schema flexibility — We don't know how user data will evolve. Maybe game history, preferences, or statistics. MongoDB lets us add fields without migrations or downtime.
- Fast onboarding — Various team members have used MongoDB before. 
- Lightweight — Runs smoothly on development laptops. No need for powerful hardware.

At this moment we don have encounter any problem with this decision, but if we need highly relational data in the future, we might have to migrate to a SQL database.

We have considered other altenartives as MySQL, SQLite or MariaSQL, but we have decided that MongoDB is the best.

***

# Gateway Decisions

## ADR-001:Use a AWS to deploy the system ​
_to be implemente (issue #5 )_



