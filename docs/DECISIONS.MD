# Technical Decisions

## Decision 001: Use SQLite Instead of PostgreSQL

### Context
The MVP requires a simple relational database.

### Options Considered
- SQLite
- PostgreSQL

### Decision
Use SQLite for the MVP.

### Reasoning
- Requires minimal configuration.
- Does not require a separate database server.
- Sufficient for the current project requirements.

### Trade-offs
Less suitable for high-concurrency write workloads.

### When to Reconsider
When the application requires greater scalability
or concurrent database writes.