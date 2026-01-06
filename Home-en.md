<div align="center">

# entity-derive

> One macro to rule them all

[![English](https://img.shields.io/badge/🇬🇧_English-blue?style=for-the-badge)](#)
[![Русский](https://img.shields.io/badge/🇷🇺_Русский-gray?style=for-the-badge)](Home-ru)
[![한국어](https://img.shields.io/badge/🇰🇷_한국어-gray?style=for-the-badge)](Home-ko)

</div>

---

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
- `UserRepository` — Async CRUD trait + SQL implementation
- `UserQuery` — Type-safe filtering struct
- `UserEvent` — `Created`, `Updated`, `Deleted` events
- `UserHooks` — Lifecycle hooks trait
- `UserCommand` — CQRS command enum
- `UserCommandHandler` — Async command handler trait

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

## Documentation

| Topic | Description |
|-------|-------------|
| [[Attributes-en\|Attributes]] | Complete attribute reference |
| [[Filtering-en\|Filtering]] | Type-safe query filtering |
| [[Relations-en\|Relations]] | `belongs_to` and `has_many` |
| [[Events-en\|Events]] | Lifecycle events |
| [[Hooks-en\|Hooks]] | Before/after hooks |
| [[Commands-en\|Commands]] | CQRS pattern |
| [[Custom-SQL-en\|Custom SQL]] | Complex queries |
| [[Examples-en\|Examples]] | Real-world use cases |

---

<div align="center">

[![Crates.io](https://img.shields.io/crates/v/entity-derive.svg?style=flat-square)](https://crates.io/crates/entity-derive)
[![Documentation](https://img.shields.io/docsrs/entity-derive?style=flat-square)](https://docs.rs/entity-derive)
[![License](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](https://github.com/RAprogramm/entity-derive/blob/main/LICENSES/MIT.txt)

</div>
