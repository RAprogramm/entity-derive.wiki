<div align="center">

# entity-derive

> Один макрос, чтобы править всеми

[![English](https://img.shields.io/badge/🇬🇧_English-gray?style=for-the-badge)](Home-en)
[![Русский](https://img.shields.io/badge/🇷🇺_Русский-red?style=for-the-badge)](#)
[![한국어](https://img.shields.io/badge/🇰🇷_한국어-gray?style=for-the-badge)](Home-ko)

</div>

---

**entity-derive** — процедурный макрос Rust, который генерирует полный слой домена из одного определения сущности: DTO, репозитории, мапперы, SQL, события, хуки и CQRS-команды.

## Зачем entity-derive?

| Проблема | Решение |
|----------|---------|
| 200+ строк шаблонного кода на сущность | ~15 строк с атрибутами |
| Ручная синхронизация DTO | Автоматическая типобезопасная генерация |
| Утечка конфиденциальных данных | `#[field(skip)]` гарантирует исключение |
| Сложность частичных обновлений | Автоматическая обёртка в `Option<T>` |
| Ошибки в SQL-биндингах | Всегда синхронизированы |
| Ручное ведение журнала аудита | `#[entity(events)]` генерирует события |
| Разбросанная логика валидации | `#[entity(hooks)]` централизует жизненный цикл |
| Универсальные CRUD-имена | `#[command(...)]` для доменного языка |

## Быстрый пример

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

**Генерируется:**
- `CreateUserRequest` — DTO для POST-запросов
- `UpdateUserRequest` — DTO для PATCH (все поля опциональны)
- `UserResponse` — DTO для API-ответов (без конфиденциальных данных)
- `UserRepository` — Асинхронный CRUD-трейт + SQL-реализация
- `UserQuery` — Типобезопасная структура фильтрации
- `UserEvent` — События `Created`, `Updated`, `Deleted`
- `UserHooks` — Трейт хуков жизненного цикла
- `UserCommand` — CQRS-перечисление команд
- `UserCommandHandler` — Асинхронный трейт обработчика команд

## Установка

```toml
[dependencies]
entity-derive = { version = "0.3", features = ["postgres"] }
uuid = { version = "1", features = ["v4", "v7"] }
chrono = { version = "0.4", features = ["serde"] }
serde = { version = "1", features = ["derive"] }
async-trait = "0.1"
sqlx = { version = "0.8", features = ["runtime-tokio", "postgres"] }
```

## Документация

| Тема | Описание |
|------|----------|
| [[Attributes-ru\|Атрибуты]] | Полный справочник атрибутов |
| [[Filtering-ru\|Фильтрация]] | Типобезопасная фильтрация запросов |
| [[Relations-ru\|Связи]] | `belongs_to` и `has_many` |
| [[Events-ru\|События]] | События жизненного цикла |
| [[Hooks-ru\|Хуки]] | Before/after хуки |
| [[Commands-ru\|Команды]] | CQRS-паттерн |
| [[Custom-SQL-ru\|Свой SQL]] | Сложные запросы |
| [[Examples-ru\|Примеры]] | Реальные сценарии использования |

---

<div align="center">

[![Crates.io](https://img.shields.io/crates/v/entity-derive.svg?style=flat-square)](https://crates.io/crates/entity-derive)
[![Documentation](https://img.shields.io/docsrs/entity-derive?style=flat-square)](https://docs.rs/entity-derive)
[![License](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](https://github.com/RAprogramm/entity-derive/blob/main/LICENSES/MIT.txt)

</div>
