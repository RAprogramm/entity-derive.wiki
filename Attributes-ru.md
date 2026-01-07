# Справочник атрибутов

[![English](https://img.shields.io/badge/🇬🇧_English-gray?style=for-the-badge)](Attributes-en)
[![Русский](https://img.shields.io/badge/🇷🇺_Русский-blue?style=for-the-badge)](#)
[![한국어](https://img.shields.io/badge/🇰🇷_한국어-gray?style=for-the-badge)](Attributes-ko)

---

Полное руководство по всем атрибутам, поддерживаемым `entity-derive`.

## Атрибуты уровня сущности

Применяются к структуре с помощью `#[entity(...)]`:

```rust
#[derive(Entity)]
#[entity(
    table = "users",
    schema = "core",
    sql = "full",
    dialect = "postgres",
    uuid = "v7",
    soft_delete,
    returning = "full",
    error = "AppError",
    events,
    hooks,
    commands,
    transactions
)]
pub struct User { /* ... */ }
```

### Краткий справочник

| Атрибут | Обязательный | По умолчанию | Описание |
|---------|--------------|--------------|----------|
| `table` | Да | — | Имя таблицы БД |
| `schema` | Нет | `"public"` | Схема БД |
| `sql` | Нет | `"full"` | Уровень генерации SQL |
| `dialect` | Нет | `"postgres"` | Диалект БД |
| `uuid` | Нет | `"v7"` | Версия UUID для генерации ID |
| `soft_delete` | Нет | `false` | Включить мягкое удаление |
| `returning` | Нет | `"full"` | Режим RETURNING |
| `error` | Нет | `sqlx::Error` | Пользовательский тип ошибки |
| `events` | Нет | `false` | Генерировать события жизненного цикла |
| `hooks` | Нет | `false` | Генерировать трейт хуков |
| `commands` | Нет | `false` | Включить паттерн CQRS-команд |
| `transactions` | Нет | `false` | Генерировать адаптер для транзакций |

---

### `table` (обязательный)

Имя таблицы базы данных.

```rust
#[entity(table = "users")]           // → FROM users
#[entity(table = "user_profiles")]   // → FROM user_profiles
```

### `schema` (опциональный)

Схема базы данных. По умолчанию: `"public"`.

```rust
#[entity(table = "users")]                    // → FROM public.users
#[entity(table = "users", schema = "core")]   // → FROM core.users
#[entity(table = "users", schema = "auth")]   // → FROM auth.users
```

### `sql` (опциональный)

Уровень генерации SQL. По умолчанию: `"full"`.

| Значение | Repository Trait | Реализация PgPool | Применение |
|----------|-----------------|-------------------|------------|
| `"full"` | Да | Да | Стандартные CRUD-сущности |
| `"trait"` | Да | Нет | Пользовательские запросы (joins, CTE) |
| `"none"` | Нет | Нет | Только DTO, без БД |

```rust
#[entity(table = "users", sql = "full")]   // Полная автоматизация (по умолчанию)
#[entity(table = "users", sql = "trait")]  // Только трейт, SQL реализуете сами
#[entity(table = "users", sql = "none")]   // Нет слоя БД вообще
```

### `dialect` (опциональный)

Диалект БД для генерации SQL. По умолчанию: `"postgres"`.

| Диалект | Алиасы | Тип клиента | Статус |
|---------|--------|-------------|--------|
| `"postgres"` | `"pg"`, `"postgresql"` | `sqlx::PgPool` | Стабильно |
| `"clickhouse"` | `"ch"` | `clickhouse::Client` | Планируется |
| `"mongodb"` | `"mongo"` | `mongodb::Client` | Планируется |

### `uuid` (опциональный)

Версия UUID для автоматически генерируемых первичных ключей. По умолчанию: `"v7"`.

| Версия | Метод | Свойства |
|--------|-------|----------|
| `"v7"` | `Uuid::now_v7()` | Упорядочен по времени, сортируемый (рекомендуется) |
| `"v4"` | `Uuid::new_v4()` | Случайный, широко совместимый |

```rust
#[entity(table = "users", uuid = "v7")]     // Упорядоченный по времени (по умолчанию)
#[entity(table = "sessions", uuid = "v4")]  // Случайный UUID
```

**Почему UUID v7?**
- Упорядочен по времени: естественная сортировка по времени создания
- Лучшая производительность индексов БД
- Не требует координации (в отличие от sequences)
- Глобально уникален в распределённых системах

### `soft_delete` (опциональный)

Включает мягкое удаление для пометки записей как удалённых вместо их удаления.

```rust
#[derive(Entity)]
#[entity(table = "documents", soft_delete)]
pub struct Document {
    #[id]
    pub id: Uuid,

    #[field(create, response)]
    pub title: String,

    #[field(skip)]
    pub deleted_at: Option<DateTime<Utc>>,  // Обязательное поле
}
```

**Генерируемые методы:**
- `delete()` — Устанавливает `deleted_at = NOW()` вместо DELETE
- `hard_delete()` — Окончательно удаляет запись
- `restore()` — Устанавливает `deleted_at = NULL`
- `find_by_id()` / `list()` — Автоматически фильтрует удалённые записи
- `find_by_id_with_deleted()` / `list_with_deleted()` — Включает удалённые записи

### `returning` (опциональный)

Управляет тем, какие данные возвращаются после INSERT/UPDATE. По умолчанию: `"full"`.

| Режим | SQL-клауза | Применение |
|-------|------------|------------|
| `"full"` | `RETURNING *` | Получить все поля включая сгенерированные БД (по умолчанию) |
| `"id"` | `RETURNING id` | Подтвердить вставку, вернуть готовую сущность |
| `"none"` | (без RETURNING) | Fire-and-forget, самый быстрый вариант |
| `"col1, col2"` | `RETURNING col1, col2` | Вернуть определённые колонки |

```rust
#[entity(table = "logs", returning = "none")]              // Самый быстрый
#[entity(table = "users", returning = "full")]             // Получить сгенерированные БД значения
#[entity(table = "events", returning = "id, created_at")]  // Пользовательские колонки
```

### `error` (опциональный)

Пользовательский тип ошибки для репозитория. По умолчанию: `sqlx::Error`.

```rust
#[derive(Debug)]
pub enum AppError {
    Database(sqlx::Error),
    NotFound,
    Validation(String),
}

impl std::error::Error for AppError {}
impl std::fmt::Display for AppError { /* ... */ }

// Обязательно: преобразование из sqlx::Error
impl From<sqlx::Error> for AppError {
    fn from(err: sqlx::Error) -> Self {
        AppError::Database(err)
    }
}

#[derive(Entity)]
#[entity(table = "users", error = "AppError")]
pub struct User { /* ... */ }

// Сгенерированный репозиторий использует AppError:
// impl UserRepository for PgPool {
//     type Error = AppError;
//     ...
// }
```

### `events` (опциональный)

Генерирует enum событий жизненного цикла. Подробнее см. [[Events-ru|События]].

```rust
#[entity(table = "orders", events)]
```

**Генерируется:**
```rust
pub enum OrderEvent {
    Created(Order),
    Updated { id: Uuid, changes: UpdateOrderRequest },
    Deleted(Uuid),
}
```

### `hooks` (опциональный)

Генерирует трейт хуков жизненного цикла. Подробнее см. [[Hooks-ru|Хуки]].

```rust
#[entity(table = "users", hooks)]
```

**Генерируется:**
```rust
#[async_trait]
pub trait UserHooks: Send + Sync {
    type Error: std::error::Error + Send + Sync;

    async fn before_create(&self, dto: &mut CreateUserRequest) -> Result<(), Self::Error>;
    async fn after_create(&self, entity: &User) -> Result<(), Self::Error>;
    async fn before_update(&self, id: &Uuid, dto: &mut UpdateUserRequest) -> Result<(), Self::Error>;
    async fn after_update(&self, entity: &User) -> Result<(), Self::Error>;
    async fn before_delete(&self, id: &Uuid) -> Result<(), Self::Error>;
    async fn after_delete(&self, id: &Uuid) -> Result<(), Self::Error>;
}
```

### `commands` (опциональный)

Включает паттерн CQRS-команд. Подробнее см. [[Commands-ru|Команды]].

```rust
#[entity(table = "users", commands)]
#[command(Register)]
#[command(Deactivate, requires_id)]
```

### `transactions` (опциональный)

Генерирует адаптер репозитория для типобезопасных транзакций с несколькими сущностями.

```rust
#[derive(Entity)]
#[entity(table = "accounts", transactions)]
pub struct Account {
    #[id]
    pub id: Uuid,

    #[field(create, update, response)]
    pub balance: i64,
}
```

**Генерируется:**
- `AccountTransactionRepo<'t>` — Адаптер репозитория для контекста транзакции
- Трейт `TransactionWithAccount` с методом `with_accounts()`

**Использование:**
```rust
use entity_core::prelude::*;

async fn transfer(pool: &PgPool, from: Uuid, to: Uuid, amount: i64) -> Result<(), AppError> {
    Transaction::new(pool)
        .with_accounts()
        .run(|mut ctx| async move {
            let from_acc = ctx.accounts().find_by_id(from).await?
                .ok_or(AppError::NotFound)?;

            ctx.accounts().update(from, UpdateAccountRequest {
                balance: Some(from_acc.balance - amount),
            }).await?;

            ctx.accounts().update(to, UpdateAccountRequest {
                balance: Some(to_acc.balance + amount),
            }).await?;

            Ok(())
        })
        .await
}
```

**Методы транзакции:**
- `create(dto)` — Создать сущность в транзакции
- `find_by_id(id)` — Найти сущность по ID
- `update(id, dto)` — Обновить сущность
- `delete(id)` — Удалить сущность (учитывает `soft_delete`)
- `list(limit, offset)` — Список сущностей

**Особенности:**
- Автоматический откат при ошибке или панике
- Типобезопасный паттерн builder
- Полная поддержка CRUD в транзакции

---

## Атрибуты уровня поля

Применяются к отдельным полям.

### `#[id]`

Отмечает поле первичного ключа.

**Поведение:**
- Автоматически генерирует UUID (v7 по умолчанию, настраивается атрибутом `uuid`)
- Всегда включается в `Response` DTO
- Исключается из `CreateRequest` и `UpdateRequest`

```rust
#[id]
pub id: Uuid,
```

### `#[auto]`

Отмечает автоматически генерируемые поля (timestamps, sequences).

**Поведение:**
- Получает `Default::default()` в `From<CreateRequest>`
- Исключается из `CreateRequest` и `UpdateRequest`
- Может включаться в `Response` с `#[field(response)]`

```rust
#[auto]
#[field(response)]
pub created_at: DateTime<Utc>,
```

### `#[field(...)]`

Управляет включением в DTO. Комбинируйте несколько опций:

```rust
#[field(create)]                    // Только в CreateRequest
#[field(update)]                    // Только в UpdateRequest
#[field(response)]                  // Только в Response
#[field(create, response)]          // В Create и Response
#[field(create, update, response)]  // Во всех трёх
#[field(skip)]                      // Исключено из всех DTO
```

#### `create`

Включает поле в `CreateRequest` DTO.

```rust
#[field(create)]
pub email: String,

// Генерируется:
pub struct CreateUserRequest {
    pub email: String,
}
```

#### `update`

Включает поле в `UpdateRequest` DTO.

**Важно:** Необязательные поля автоматически оборачиваются в `Option<T>` для частичных обновлений.

```rust
#[field(update)]
pub name: String,  // Не Option

// Генерируется:
pub struct UpdateUserRequest {
    pub name: Option<String>,  // Обёрнуто автоматически
}
```

#### `response`

Включает поле в `Response` DTO.

```rust
#[field(response)]
pub email: String,

// Генерируется:
pub struct UserResponse {
    pub id: Uuid,        // Всегда включено (имеет #[id])
    pub email: String,   // Включено
}
```

#### `skip`

Исключает поле из **всех** DTO. Используйте для конфиденциальных данных.

```rust
#[field(skip)]
pub password_hash: String,
```

**Важно:** `skip` перекрывает все другие опции поля. Поле будет существовать только в:
- Оригинальной структуре сущности
- Структуре `Row` (для чтения из БД)
- Структуре `Insertable` (для записи в БД)

### `#[filter]` / `#[filter(...)]`

Генерирует поля фильтрации запросов. Подробнее см. [[Filtering-ru|Фильтрация]].

```rust
#[filter]              // Точное совпадение: WHERE field = $n
#[filter(eq)]          // То же самое
#[filter(like)]        // Совпадение по шаблону: WHERE field ILIKE $n
#[filter(range)]       // Диапазон: WHERE field >= $n AND field <= $m
```

### `#[belongs_to(Entity)]`

Связь по внешнему ключу. Подробнее см. [[Relations-ru|Связи]].

```rust
#[belongs_to(User)]
pub user_id: Uuid,
```

**Генерируется:** метод `find_user()` в репозитории.

### `#[has_many(Entity)]`

Связь один-ко-многим (на уровне сущности). Подробнее см. [[Relations-ru|Связи]].

```rust
#[has_many(Post)]
pub struct User { /* ... */ }
```

**Генерируется:** метод `find_posts()` в репозитории.

### `#[projection(Name: fields)]`

Генерирует структуру частичного представления (на уровне сущности).

```rust
#[projection(Public: id, name, avatar)]
#[projection(Admin: id, name, email, role)]
pub struct User { /* ... */ }
```

**Генерируется:**
- `UserPublic { id, name, avatar }`
- `UserAdmin { id, name, email, role }`
- Реализации `From<User>`
- Методы `find_by_id_public()`, `find_by_id_admin()`

---

## Атрибуты команд

Применяются на уровне сущности с помощью `#[command(...)]`.

### Краткий справочник

| Синтаксис | Эффект |
|-----------|--------|
| `#[command(Name)]` | Использует все поля `#[field(create)]` |
| `#[command(Name: field1, field2)]` | Использует только указанные поля (добавляет `requires_id`) |
| `#[command(Name, requires_id)]` | Добавляет поле ID, без других полей |
| `#[command(Name, source = "create")]` | Явно использовать create-поля (по умолчанию) |
| `#[command(Name, source = "update")]` | Использовать update-поля (опциональные, добавляет `requires_id`) |
| `#[command(Name, source = "none")]` | Без полей payload |
| `#[command(Name, payload = "Type")]` | Использует пользовательскую структуру payload |
| `#[command(Name, result = "Type")]` | Использует пользовательский тип результата |
| `#[command(Name, kind = "create")]` | Подсказка: создаёт сущность (по умолчанию) |
| `#[command(Name, kind = "update")]` | Подсказка: изменяет сущность |
| `#[command(Name, kind = "delete")]` | Подсказка: удаляет сущность (возвращает `()`) |
| `#[command(Name, kind = "custom")]` | Подсказка: пользовательская операция |

Подробнее см. [[Commands-ru|Команды]].

---

## Полный пример

```rust
#[derive(Entity)]
#[entity(
    table = "posts",
    schema = "blog",
    sql = "full",
    dialect = "postgres",
    uuid = "v7",
    soft_delete,
    returning = "full",
    events,
    hooks,
    commands
)]
#[has_many(Comment)]
#[projection(Summary: id, title, author_id, created_at)]
#[command(Publish)]
#[command(Archive, requires_id)]
pub struct Post {
    #[id]
    pub id: Uuid,

    #[field(create, update, response)]
    #[filter(like)]
    pub title: String,

    #[field(create, update, response)]
    pub content: String,

    #[field(create, response)]
    #[belongs_to(User)]
    #[filter]
    pub author_id: Uuid,

    #[field(update, response)]
    pub published: bool,

    #[field(response)]
    #[filter(range)]
    pub view_count: i64,

    #[field(skip)]
    pub moderation_notes: String,

    #[field(skip)]
    pub deleted_at: Option<DateTime<Utc>>,

    #[auto]
    #[field(response)]
    #[filter(range)]
    pub created_at: DateTime<Utc>,

    #[auto]
    #[field(response)]
    pub updated_at: DateTime<Utc>,
}
```

---

## Матрица решений

| Я хочу... | Атрибуты |
|-----------|----------|
| Автогенерировать первичный ключ | `#[id]` |
| Использовать случайный UUID | `uuid = "v4"` на сущности |
| Использовать упорядоченный по времени UUID | `uuid = "v7"` (по умолчанию) |
| Принимать в теле POST | `#[field(create)]` |
| Принимать в теле PATCH | `#[field(update)]` |
| Возвращать в ответе API | `#[field(response)]` |
| Принимать и возвращать | `#[field(create, update, response)]` |
| Скрыть от всех API | `#[field(skip)]` |
| Автогенерировать timestamp | `#[auto]` + `#[field(response)]` |
| Только для чтения (управляет БД) | только `#[field(response)]` |
| Только для записи (без возврата) | только `#[field(create)]` |
| Пользовательские SQL-запросы | `sql = "trait"` |
| Только DTO, без БД | `sql = "none"` |
| Мягкое удаление записей | `soft_delete` на сущности |
| Пользовательский тип ошибки | `error = "MyError"` на сущности |
| Фильтровать по точному значению | `#[filter]` на поле |
| Фильтровать по шаблону | `#[filter(like)]` на поле |
| Фильтровать по диапазону | `#[filter(range)]` на поле |
| Отслеживать изменения сущности | `events` на сущности |
| Выполнять код при жизненном цикле | `hooks` на сущности |
| Использовать доменные команды | `commands` на сущности + `#[command(...)]` |
| Использовать транзакции с несколькими сущностями | `transactions` на сущности |
| Определить связь | `#[belongs_to(Entity)]` или `#[has_many(Entity)]` |
| Частичное представление сущности | `#[projection(Name: fields)]` |
