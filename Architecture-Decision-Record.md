# Architecture Decision Records

This document records the most significant architectural decisions made during the design and development of the YOVI platform. Each decision follows the ADR (Architecture Decision Record) format to provide context, rationale, and consequences.

***
---
## ADR-001: Game modes available to the user

**Date**: 2026-01-27 📅

**Status**: Implemented ✅

**Deciders**: Development Team

**Context**:
The GameY engine supports multiple game modes. We need to decide which mode to implement first in the web interface. The three options are: User vs Bot, local User vs User (same device), and online User vs User (different devices). Time and resources are limited for this iteration. The architecture should be extensible to support additional modes in the future.

**Decision**:
We will **start with User vs Bot mode** as the first implementation, while designing the architecture with extensibility for future modes. The architecture will separate game mode logic from core game rules, allowing new modes to be added by:
- Defining new mode types in the webapp UI
- Extending the game engine to support mode-specific rules
- Keeping mode state separate from core game state

**Alternatives considered**:
- **Local multiplayer first**: Rejected - would require twice the UI work and state management
- **Online multiplayer first**: Rejected - would require complex synchronization across browsers
- **Configuration-driven modes**: Considered but deferred - adds complexity for current requirements

**Consequences**:
### ✅ Positive
- Faster working prototype: bot mode requires only one human player. We can demonstrate a complete game cycle this week.
- Simpler frontend logic: no need to handle turn switching between two humans or synchronize state across browsers.
- Aligns with existing backend: the GameY service already has bot logic ready to expose via HTTP.
- Easier testing: one human player flow is straightforward for E2E tests.
- New game modes can be added later without modifying core game logic.


### ❌ Negative / Risks
- Incomplete feature set at launch: some users may expect local or online multiplayer.
- Refactoring later: UI components built for bot mode will need modifications for multiplayer.
- Slightly more complex initial implementation due to extensibility design.

**Mitigation**: Focus on PvM mode first but design components with future extension in mind, not hardcode single-player assumptions. Ensure extension points are clean.

---
## ADR-002: MongoDB for user data persistence

**Date**: 2026-02-11 📅

**Status**: Implemented ✅

**Deciders**: Development Team

**Context**:
The users microservice currently stores no data. User registrations disappear when the service restarts. The webapp needs to remember returning users, which requires persistent storage. We need a database that integrates well with our Node.js/Express backend and Docker Compose setup. The schema should accommodate user profiles, authentication data, and potentially match history in the future.

**Decision**:
We will use **MongoDB** for user data persistence. The schema will be designed to accommodate:
- User profiles (username, password hash, email)
- Authentication data (tokens, sessions)
- (Future) Match history, preferences, and statistics

**Alternatives considered**:
- **PostgreSQL**: Rejected - schema changes for evolving requirements would be slower
- **MySQL**: Rejected - similar concerns and less JSON-native
- **SQLite**: Rejected - not suitable for concurrent access in a microservice
- **MariaSQL**: Rejected - similar limitations
- **In-memory storage**: Rejected - data must persist

**Consequences**:
### ✅ Positive
- Native JSON support: user data is already JSON, stores exactly as API receives it.
- Docker friendly: official image works out of the box with docker-compose.
- Schema flexibility: can add fields without migrations or downtime.
- Fast onboarding: team members have MongoDB experience.
- Lightweight: runs smoothly on development laptops.
- Excellent integration with Node.js via Mongoose.
- Fast prototyping and iteration on data models.

### ❌ Negative / Risks
- No built-in relations (handled in application code).
- Eventual consistency (not critical for this domain).
- If we need highly relational data in the future, we might have to migrate to a SQL database.

**Mitigation**: Use atomic operations for critical updates (e.g., game statistics).

---
## ADR-003: Three-service microservices architecture

**Date**: 2026-01-15 📅

**Status**: Implemented ✅

**Deciders**: Development Team

**Context**:
The lab assignment requires a web application in TypeScript and a game engine in Rust. These technologies cannot run in the same process. Additionally, user management (registration, history) is a distinct responsibility that could be separated.

**Decision**:
We will implement a **microservices architecture** with three independent services:
- `webapp/` - TypeScript/React frontend
- `users/` - Node.js/Express user management service
- `gamey/` - Rust game engine service

All services will communicate via REST APIs and be orchestrated with an API gateway.

**Consequences**:
### ✅ Positive
- Clear separation of concerns.
- Each service can be developed and tested independently.
- Technology-specific optimizations possible (Rust for performance, Node.js for productivity).

### ❌ Negative / Risks
- Increased operational complexity (multiple services to deploy).
- Network latency between services.

**Mitigation**: docker-compose simplifies local development and deployment.

---
## ADR-004: API Gateway as single entry point

**Date**: 2026-01-20 📅

**Status**: Implemented ✅

**Deciders**: Development Team

**Context**:
With three independent services, external clients (human users and bots) would need to know multiple endpoints. This increases complexity and exposes internal service topology.

**Decision**:
We will implement an **API Gateway** (`gateway/`) as the single entry point for all external requests. The gateway will:
- Route `/` → webapp service (static files)
- Route `/users/*` → users service
- Route `/game/*` → gamey service
- Handle SSL termination
- Provide a security layer

**Alternatives considered**:
- **Direct client-to-service communication**: Rejected - exposes internal services, complicates client logic.
- **Load balancer only**: Rejected - doesn't provide routing based on paths.
- **No gateway**: Rejected - security concerns.

**Consequences**:
### ✅ Positive
- Single URL for all clients simplifies access.
- Internal services remain hidden from external clients.
- Centralized SSL and security policies.

### ❌ Negative / Risks
- Additional component to deploy and maintain.
- Potential performance bottleneck.

**Mitigation**: Gateway is stateless and can be scaled horizontally.

---
## ADR-005: Strategy Pattern for AI bot behaviors

**Date**: 2026-01-25 📅

**Status**: In Progress 🚧

**Deciders**: Development Team

**Context**:
The system must support multiple AI strategies and difficulty levels. New strategies may be added in the future without modifying existing code. The requirement states "more than one strategy" must be available.

**Decision**:
We will implement the **Strategy Pattern** in the `gamey` service. Each AI strategy will be a separate module implementing a common trait (`BotStrategy`). The game engine will select the appropriate strategy based on user input. Initial strategies will include:
- Random move (implemented)
- Heuristic-based (in discussion)
- Minimax (in discussion)

**Alternatives considered**:
- **Conditional logic** (if/else or switch): Rejected - violates Open/Closed principle, hard to extend.
- **Configuration flags with hard-coded algorithms**: Rejected - similar concerns.
- **Machine learning model**: Rejected - overkill for requirements, unpredictable performance.

**Consequences**:
### ✅ Positive
- New strategies can be added without modifying core game logic.
- Each strategy can be tested independently.
- Clear separation of concerns.

### ❌ Negative / Risks
- Slight indirection overhead (negligible).
- Requires understanding of trait/interface design.

**Mitigation**: Well-documented strategy trait and example implementations.




