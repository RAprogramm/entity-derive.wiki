# entity-derive

> One macro to rule them all

**entity-derive** is a Rust procedural macro that generates complete domain layer boilerplate from a single entity definition — DTOs, repositories, mappers, SQL, events, hooks, and CQRS commands.

## Why entity-derive?

| Problem | Solution |
|---------|----------|
| 200+ lines of boilerplate per entity | ~15 lines with attributes |
| Manual DTO synchronization | Automatic type-safe generation |
| Sensitive data leaks | `#[field(skip)]` guarantees exclusion |
| Partial update complexity | Auto-wrapping in `Option<T>` |
| SQL binding errors | Always synchronized |
| Manual audit logging | `#[entity(events)]` generates events |
| Scattered validation logic | `#[entity(hooks)]` centralizes lifecycle |
| Generic CRUD naming | `#[command(...)]` for domain language |

## Quick Example

```rust
use entity_derive::Entity;

#[derive(Entity)]
#[entity(table = "users", schema = "core", hooks, events)]
#[command(Register)]
#[command(Deactivate, requires_id)]
pub struct User {
    #[id]
    pub id: Uuid,

    #[field(create, update, response)]
    #[filter]
    pub name: String,

    #[field(create, response)]
    #[filter(like)]
    pub email: String,

    #[field(skip)]
    pub password_hash: String,

    #[field(response)]
    #[auto]
    #[filter(range)]
    pub created_at: DateTime<Utc>,
}
```

**Generated:**
- `CreateUserRequest` — DTO for POST requests
- `UpdateUserRequest` — DTO for PATCH (all fields optional)
- `UserResponse` — DTO for API responses (no sensitive data)
- `UserRow` — Database row mapping
- `InsertableUser` — For INSERT operations
- `UserRepository` — Async CRUD trait
- `impl UserRepository for PgPool` — SQL implementation
- `UserQuery` — Type-safe filtering struct
- `UserEvent` — `Created`, `Updated`, `Deleted` events
- `UserHooks` — Lifecycle hooks trait
- `RegisterUser`, `DeactivateUser` — Command structs
- `UserCommand` — Command enum
- `UserCommandHandler` — Async command handler trait
- 6+ `From` implementations — Type conversions

## Installation

```toml
[dependencies]
entity-derive = { version = "0.3", features = ["postgres"] }
uuid = { version = "1", features = ["v4", "v7"] }
chrono = { version = "0.4", features = ["serde"] }
serde = { version = "1", features = ["derive"] }
async-trait = "0.1"
sqlx = { version = "0.8", features = ["runtime-tokio", "postgres"] }
```

### Available Features

| Feature | Description |
|---------|-------------|
| `postgres` | PostgreSQL support via sqlx (stable) |
| `clickhouse` | ClickHouse support (planned) |
| `mongodb` | MongoDB support (planned) |
| `api` | OpenAPI schema generation via utoipa |
| `validate` | Validation derives via validator |

## Learn More

**Getting Started**
- [[Attributes]] — Complete attribute reference
- [[Examples]] — Real-world use cases

**Features**
- [[Filtering]] — Type-safe query filtering
- [[Relations]] — `belongs_to` and `has_many`
- [[Events]] — Lifecycle events for audit logging
- [[Hooks]] — Before/after lifecycle hooks
- [[Commands]] — CQRS command pattern

**Advanced**
- [[Custom SQL]] — When you need complex queries
- [[Web Frameworks]] — Integration with Axum & Actix
- [[Best Practices]] — Tips for production use

## Requirements

- Rust 1.75+ (MSRV)
- PostgreSQL (via sqlx)

## License

[MIT License](https://github.com/RAprogramm/entity-derive/blob/main/LICENSES/MIT.txt)
