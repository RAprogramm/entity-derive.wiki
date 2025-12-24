# Attributes Reference

Complete guide to all attributes supported by `entity-derive`.

## Entity-Level Attributes

Applied to the struct with `#[entity(...)]`:

```rust
#[derive(Entity)]
#[entity(
    table = "users",
    schema = "core",
    sql = "full",
    dialect = "postgres",
    uuid = "v7"
)]
pub struct User { /* ... */ }
```

### `table` (required)

Database table name.

```rust
#[entity(table = "users")]           // → FROM users
#[entity(table = "user_profiles")]   // → FROM user_profiles
```

### `schema` (optional)

Database schema. Default: `"public"`.

```rust
#[entity(table = "users")]                    // → FROM public.users
#[entity(table = "users", schema = "core")]   // → FROM core.users
#[entity(table = "users", schema = "auth")]   // → FROM auth.users
```

### `sql` (optional)

SQL generation level. Default: `"full"`.

| Value | Repository Trait | PgPool Implementation | Use Case |
|-------|-----------------|----------------------|----------|
| `"full"` | Yes | Yes | Standard CRUD entities |
| `"trait"` | Yes | No | Custom queries (joins, CTEs) |
| `"none"` | No | No | DTOs only, no database |

```rust
// Full automation (default)
#[entity(table = "users", sql = "full")]

// Only trait, implement SQL yourself
#[entity(table = "users", sql = "trait")]

// No database layer at all
#[entity(table = "users", sql = "none")]
```

### `dialect` (optional)

Database dialect for SQL generation. Default: `"postgres"`.

| Dialect | Aliases | Client Type | Status |
|---------|---------|-------------|--------|
| `"postgres"` | `"pg"`, `"postgresql"` | `sqlx::PgPool` | Stable |
| `"clickhouse"` | `"ch"` | `clickhouse::Client` | Planned |
| `"mongodb"` | `"mongo"` | `mongodb::Client` | Planned |

```rust
#[entity(table = "users", dialect = "postgres")]    // PostgreSQL
#[entity(table = "events", dialect = "clickhouse")] // ClickHouse (planned)
#[entity(table = "docs", dialect = "mongodb")]      // MongoDB (planned)
```

### `uuid` (optional)

UUID version for auto-generated primary keys. Default: `"v7"`.

| Version | Method | Properties |
|---------|--------|------------|
| `"v7"` | `Uuid::now_v7()` | Time-ordered, sortable (recommended) |
| `"v4"` | `Uuid::new_v4()` | Random, widely compatible |

```rust
#[entity(table = "users", uuid = "v7")]     // Time-ordered (default)
#[entity(table = "sessions", uuid = "v4")]  // Random UUID
```

**Why UUID v7?**
- Time-ordered: natural sorting by creation time
- Better database index performance
- No coordination required (unlike sequences)
- Globally unique across distributed systems

**When to use UUID v4:**
- Legacy system compatibility
- Security through randomness
- When time-ordering is not needed

---

## Field-Level Attributes

Applied to individual fields.

### `#[id]`

Marks the primary key field.

**Behavior:**
- Auto-generates UUID (v7 by default, configurable with `uuid` attribute)
- Always included in `Response` DTO
- Excluded from `CreateRequest` and `UpdateRequest`

```rust
#[id]
pub id: Uuid,
```

**Generated code:**
```rust
// In From<CreateUserRequest> for User:
id: Uuid::now_v7(),  // or Uuid::new_v4() if uuid = "v4"
```

### `#[auto]`

Marks auto-generated fields (timestamps, sequences).

**Behavior:**
- Gets `Default::default()` in `From<CreateRequest>`
- Excluded from `CreateRequest` and `UpdateRequest`
- Can be included in `Response` with `#[field(response)]`

```rust
#[auto]
#[field(response)]
pub created_at: DateTime<Utc>,

#[auto]
#[field(response)]
pub updated_at: DateTime<Utc>,
```

**Generated code:**
```rust
// In From<CreateUserRequest> for User:
created_at: Default::default(),
updated_at: Default::default(),
```

### `#[field(...)]`

Controls DTO inclusion. Combine multiple options:

```rust
#[field(create)]                    // Only in CreateRequest
#[field(update)]                    // Only in UpdateRequest
#[field(response)]                  // Only in Response
#[field(create, response)]          // In Create and Response
#[field(create, update, response)]  // In all three
#[field(skip)]                      // Excluded from all DTOs
```

#### `create`

Include field in `CreateRequest` DTO.

```rust
#[field(create)]
pub email: String,

// Generated:
pub struct CreateUserRequest {
    pub email: String,
}
```

#### `update`

Include field in `UpdateRequest` DTO.

**Important:** Non-optional fields are automatically wrapped in `Option<T>` for partial updates.

```rust
#[field(update)]
pub name: String,  // Not Option

#[field(update)]
pub bio: Option<String>,  // Already Option

// Generated:
pub struct UpdateUserRequest {
    pub name: Option<String>,      // Wrapped automatically
    pub bio: Option<String>,       // Stays as-is
}
```

#### `response`

Include field in `Response` DTO.

```rust
#[field(response)]
pub email: String,

// Generated:
pub struct UserResponse {
    pub id: Uuid,        // Always included (has #[id])
    pub email: String,   // Included
}
```

#### `skip`

Exclude field from **all** DTOs. Use for sensitive data.

```rust
#[field(skip)]
pub password_hash: String,

#[field(skip)]
pub internal_notes: String,
```

**Important:** `skip` overrides all other field options. The field will only exist in:
- Original entity struct
- `Row` struct (for database reads)
- `Insertable` struct (for database writes)

---

## Complete Example

```rust
#[derive(Entity)]
#[entity(
    table = "posts",
    schema = "blog",
    sql = "full",
    dialect = "postgres",
    uuid = "v7"
)]
pub struct Post {
    #[id]
    pub id: Uuid,

    #[field(create, update, response)]
    pub title: String,

    #[field(create, update, response)]
    pub content: String,

    #[field(create, response)]  // Set on create, visible, not updatable
    pub author_id: Uuid,

    #[field(response)]
    pub view_count: i64,  // Read-only, managed by database

    #[field(skip)]
    pub moderation_notes: String,  // Internal only

    #[auto]
    #[field(response)]
    pub created_at: DateTime<Utc>,

    #[auto]
    #[field(response)]
    pub updated_at: DateTime<Utc>,
}
```

---

## Decision Matrix

| I want to... | Attributes |
|-------------|------------|
| Auto-generate primary key | `#[id]` |
| Use random UUID | `uuid = "v4"` on entity |
| Use time-ordered UUID | `uuid = "v7"` (default) |
| Accept in POST body | `#[field(create)]` |
| Accept in PATCH body | `#[field(update)]` |
| Return in API response | `#[field(response)]` |
| Accept and return | `#[field(create, update, response)]` |
| Hide from all APIs | `#[field(skip)]` |
| Auto-generate timestamp | `#[auto]` + `#[field(response)]` |
| Read-only (DB managed) | `#[field(response)]` only |
| Write-only (no return) | `#[field(create)]` only |
| Custom SQL queries | `sql = "trait"` |
| DTOs only, no DB | `sql = "none"` |
