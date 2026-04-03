# Architecture Decision Records

This document records the most significant architectural decisions made during the design and development of the YOVI platform. Each decision follows the ADR (Architecture Decision Record) format to provide context, rationale, and consequences.

---

## ADR-001: Game Modes Available to the User

**Date**: 2026-01-27 📅

**Status**: Implemented ✅

**Deciders**: Development Team

**Context**:
The GameY engine supports multiple game modes. We need to decide which mode to implement first in the web interface. The three options are: User vs Bot, local User vs User (same device), and online User vs User (different devices). Time and resources are limited for this iteration. The architecture should be extensible to support additional modes in the future.

**Decision**:
We will **start with User vs Bot mode** as the first implementation, while designing the architecture with extensibility for future modes. The architecture will separate game mode logic from core game rules, allowing new modes to be added by:

* Defining new mode types in the webapp UI
* Extending the game engine to support mode-specific rules
* Keeping mode state separate from core game state

**Alternatives considered**:

* **Local multiplayer first**: Rejected - would require twice the UI work and state management
* **Online multiplayer first**: Rejected - would require complex synchronization across browsers
* **Configuration-driven modes**: Considered but deferred - adds complexity for current requirements

**Consequences**:

✅ Positive:
* Faster working prototype: bot mode requires only one human player
* Simpler frontend logic: no need to handle turn switching between two humans
* Aligns with existing backend: the GameY service already has bot logic ready to expose via HTTP
* Easier testing: one human player flow is straightforward for E2E tests
* New game modes can be added later without modifying core game logic

❌ Negative / Risks:
* Incomplete feature set at launch: some users may expect local or online multiplayer
* Refactoring later: UI components built for bot mode will need modifications for multiplayer

**Mitigation**: Focus on PvM mode first but design components with future extension in mind.

---

## ADR-002: MongoDB for User Data Persistence

**Date**: 2026-02-11 📅

**Status**: Implemented ✅

**Deciders**: Development Team

**Context**:
The users microservice needs persistent storage for user profiles, authentication data, and game history. We need a database that integrates well with our Node.js/Express backend and Docker Compose setup.

**Decision**:
We will use **MongoDB** for user data persistence, managed via **Mongoose ODM**. The schema accommodates:

* User profiles (`username`, `email`, `password`)
* Game results (`username`, `opponent`, `result`, `score`, `date`)

**Alternatives considered**:

* **PostgreSQL**: Rejected - schema changes for evolving requirements would be slower
* **MySQL / MariaDB**: Rejected - similar concerns and less JSON-native
* **SQLite**: Rejected - not suitable for concurrent access in a microservice
* **In-memory storage**: Rejected - data must persist across restarts

**Consequences**:

✅ Positive:
* Native JSON support: user data stores exactly as received from API
* Docker-friendly: official image works out of the box with docker-compose
* Schema flexibility: fields can be added without migrations
* Excellent integration with Node.js via Mongoose
* Supports aggregation pipelines for ranking and statistics

❌ Negative / Risks:
* No built-in relational joins (handled in application code)
* If highly relational data is needed in the future, migration to SQL may be required

**Mitigation**: Use atomic operations for critical updates (e.g., game statistics).

---

## ADR-003: Five-Service Microservices Architecture

**Date**: 2026-01-15 📅 — **Updated**: 2026-02-24 📅

**Status**: Implemented ✅

**Deciders**: Development Team

**Context**:
The lab assignment requires a web application in TypeScript and a game engine in Rust — technologies that cannot run in the same process. As the project evolved, user management and authentication were identified as distinct responsibilities that benefit from separation. The addition of an API gateway further clarified the need for a fifth dedicated service.

**Decision**:
We implement a **microservices architecture** with five independent services:

* `webapp/` — React + TypeScript frontend (port 80)
* `users/` — Node.js + Express user management service (port 3000)
* `authentication/` — Node.js + Express JWT authentication service (port 5000)
* `gateway/` — Node.js + Express API gateway (port 8080)
* `gamey/` — Rust game engine service (port 4000)

All services communicate via REST APIs and are orchestrated with Docker Compose. Additionally, **Prometheus** (port 9090) and **Grafana** (port 9091) provide monitoring.

> **Note**: This ADR supersedes the original ADR-003 which described a three-service architecture (`webapp`, `users`, `gamey`). The authentication service and gateway were added as the project scaled and security requirements became clearer.

**Alternatives considered**:

* **Three-service architecture (original)**: Rejected in favour of better separation of concerns — mixing auth logic into the users service reduced testability and violated the single responsibility principle
* **Authentication inside users service**: Rejected - coupling user data management with token generation made both harder to test and maintain independently
* **Single monolith**: Rejected - technology constraints (TypeScript + Rust) make this impossible

**Consequences**:

✅ Positive:
* Clear separation of concerns — each service has a single responsibility
* Each service can be developed, tested, and deployed independently
* Authentication logic is isolated and independently testable
* Technology-specific optimizations possible (Rust for performance, Node.js for productivity)

❌ Negative / Risks:
* Increased operational complexity (five services to deploy and monitor)
* More inter-service HTTP calls (e.g., auth service calls users service on login)
* Network latency between services

**Mitigation**: Docker Compose simplifies local development; Prometheus + Grafana provide visibility into inter-service performance.

---

## ADR-004: API Gateway as Single Entry Point

**Date**: 2026-01-20 📅

**Status**: Implemented ✅

**Deciders**: Development Team

**Context**:
With five independent services, external clients (human users and bots) would need to know multiple endpoints. This increases complexity, exposes internal service topology, and makes security harder to manage centrally.

**Decision**:
We implement an **API Gateway** (`gateway/`) as the single entry point for all external requests. The gateway:

* Routes `/game/*` → gamey service (port 4000)
* Routes `/register`, `/login`, `/verify` → authentication service (port 5000)
* Handles CORS centrally
* Forwards errors from internal services to clients
* Hides the internal service topology

Nginx acts as a reverse proxy in front of the gateway, handling SSL termination and routing web traffic to the webapp.

**Alternatives considered**:

* **Direct client-to-service communication**: Rejected - exposes internal services, complicates client logic
* **Load balancer only**: Rejected - doesn't provide path-based routing
* **No gateway**: Rejected - security concerns, CORS complexity

**Consequences**:

✅ Positive:
* Single URL for all clients simplifies access
* Internal services remain hidden from external clients
* Centralized CORS and error handling
* Clean separation between public API and internal topology

❌ Negative / Risks:
* Additional component to deploy and maintain
* Potential single point of failure (mitigated by Docker restart policies)

**Mitigation**: Gateway is stateless and can be scaled horizontally if needed.

---

## ADR-005: Strategy Pattern for AI Bot Behaviors

**Date**: 2026-01-25 📅

**Status**: Implemented ✅

**Deciders**: Development Team

**Context**:
The system must support multiple AI strategies and difficulty levels. New strategies may be added in the future without modifying existing code. The requirement states "more than one strategy" must be available.

**Decision**:
We implement the **Strategy Pattern** in the `gamey` service using Rust traits. Each AI strategy is a separate module implementing the `YBot` trait:

```rust
pub trait YBot: Send + Sync {
    fn name(&self) -> &str;
    fn choose_move(&self, board: &GameY) -> Option<Coordinates>;
}
```

The `YBotRegistry` manages all registered bots and allows dynamic selection by name at runtime. The following strategies are implemented:

| Bot ID | Algorithm | Difficulty |
|--------|-----------|------------|
| `random_bot` | Random valid move | — |
| `heuristic_bot` | Side connection heuristic | Easy |
| `minimax_bot` | Minimax (depth 3) | Medium |
| `alfa_beta_bot` | Minimax with alpha-beta pruning | Hard |
| `monte_carlo_hard` | Monte Carlo Tree Search | Expert |
| `monte_carlo_extreme` | Monte Carlo Tree Search (more iterations) | Extreme |

**Alternatives considered**:

* **Conditional logic** (if/else or match): Rejected - violates Open/Closed principle, hard to extend
* **Configuration flags with hard-coded algorithms**: Rejected - similar concerns
* **Machine learning model**: Rejected - overkill for requirements, unpredictable performance

**Consequences**:

✅ Positive:
* New strategies can be added without modifying core game logic — just implement `YBot` and register in `YBotRegistry`
* Each strategy can be tested independently
* Clean separation between game rules and AI behavior
* `Send + Sync` bounds allow safe use across async Axum handlers

❌ Negative / Risks:
* Slight indirection overhead (negligible in practice)
* More complex bots (minimax, Monte Carlo) can be slow on large boards

**Mitigation**: Performance budget of < 2 seconds per move enforced in tests; depth is configurable per bot.

---

## ADR-006: Dedicated Authentication Microservice

**Date**: 2026-02-24 📅

**Status**: Implemented ✅

**Deciders**: Development Team

**Context**:
Initially, authentication responsibilities (JWT generation, credential validation) were planned as part of the users service. As the project grew it became clear that mixing user data persistence with authentication logic violated the single responsibility principle and made both harder to test. A dedicated authentication service would allow each to evolve independently.

**Decision**:
We extract authentication into a **separate `authentication/` microservice** responsible exclusively for:

* Validating registration payloads and delegating user creation to the users service
* Authenticating users by querying the users service and verifying credentials
* Generating and validating **JWT tokens** (via `jsonwebtoken`)
* Exposing `/register`, `/login`, and `/verify` endpoints

The users service remains purely a data store — it has no knowledge of JWTs. The authentication service calls the users service internally via HTTP.

**Alternatives considered**:

* **Auth logic inside users service**: Rejected - violates single responsibility, harder to test JWT logic in isolation
* **Auth logic inside gateway**: Rejected - gateway should only route, not implement business logic
* **Third-party auth provider (Auth0, Firebase)**: Rejected - adds external dependency, overkill for project scope

**Consequences**:

✅ Positive:
* Clean separation: users service handles data, auth service handles identity
* JWT logic is independently testable
* Future auth strategies (OAuth, refresh tokens) can be added without touching the users service
* Gateway simply forwards auth requests — no auth logic at the routing layer

❌ Negative / Risks:
* Login requires two HTTP calls: auth → users service (adds ~1–5ms latency)
* One more service to deploy and maintain
* Password is currently compared in plain text in the auth service — bcrypt hashing is a pending improvement

**Mitigation**: Inter-service calls are on Docker's internal network (sub-millisecond latency). Bcrypt is tracked as technical debt (TD-X) to be resolved in a future sprint.

---

## ADR-007: Axum as HTTP Framework for the Rust Game Engine

**Date**: 2026-02-01 📅

**Status**: Implemented ✅

**Deciders**: Development Team

**Context**:
The `gamey` Rust service needs to expose a REST API. Rust has several HTTP framework options. The choice of framework affects ergonomics, async support, compile times, and ecosystem maturity.

**Decision**:
We use **Axum** as the HTTP framework for the game engine, with **Tokio** as the async runtime. The server exposes versioned REST endpoints (`/v1/...`) and uses Axum's extractor pattern for request parsing and shared state (`AppState` with `Arc<YBotRegistry>`).

**Alternatives considered**:

* **Actix-web**: Rejected - more complex, historically used unsafe code, steeper learning curve
* **Warp**: Rejected - less ergonomic API, less active community
* **Rocket**: Rejected - async support was immature at time of decision
* **Raw hyper**: Rejected - too low-level, excessive boilerplate

**Consequences**:

✅ Positive:
* Ergonomic extractor-based API that integrates naturally with Tokio
* Excellent performance for game move calculations
* Type-safe shared state via `State<AppState>` across handlers
* `Send + Sync` requirements on `YBot` trait align naturally with Axum's threading model
* Good testing support via `tower::ServiceExt::oneshot`

❌ Negative / Risks:
* Rust async adds compile-time complexity
* Team needed time to learn Axum's extractor pattern

**Mitigation**: Integration tests use `oneshot` requests against the router directly, without binding to a port.

---

## ADR-008: Custom i18n Implementation in the Frontend

**Date**: 2026-03-01 📅

**Status**: Implemented ✅

**Deciders**: Development Team

**Context**:
The webapp needs to support English and Spanish. We need to decide between a third-party i18n library (like `react-i18next`) and a lightweight custom implementation, considering the scope of the project and the number of strings to translate.

**Decision**:
We implement a **custom i18n solution** using React Context API (`I18nProvider`) with a static `translations.ts` dictionary. Key features:

* Language preference persisted in `localStorage`
* Template variable interpolation via `{variableName}` syntax (e.g., `"home.welcome": "Hello {username}"`)
* Fallback to Spanish if a key is missing in the selected language
* `LanguageToggle` component available on all pages

**Alternatives considered**:

* **react-i18next**: Rejected - adds a dependency and configuration overhead that is disproportionate to the number of strings (< 100 keys)
* **FormatJS / react-intl**: Rejected - same concern; better suited for large-scale applications
* **No i18n**: Rejected - internationalization is a stated quality requirement (QS-07)

**Consequences**:

✅ Positive:
* Zero additional dependencies
* Full control over the implementation
* Simple to add new languages — just add a new key in `translations.ts`
* SonarQube false positives on password-related keys avoided with `// NOSONAR` comments

❌ Negative / Risks:
* No pluralization support (not currently needed)
* No lazy loading of translation files (acceptable given the small dictionary size)
* Manual maintenance of translation keys across both languages

**Mitigation**: TypeScript typing on the `Dict` type catches missing key references at compile time.

---


