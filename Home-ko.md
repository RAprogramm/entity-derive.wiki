<div align="center">

# entity-derive

> 하나의 매크로로 모든 것을 지배하다

[![English](https://img.shields.io/badge/🇬🇧_English-gray?style=for-the-badge)](Home-en)
[![Русский](https://img.shields.io/badge/🇷🇺_Русский-gray?style=for-the-badge)](Home-ru)
[![한국어](https://img.shields.io/badge/🇰🇷_한국어-white?style=for-the-badge)](#)

</div>

---

**entity-derive**는 단일 엔티티 정의에서 완전한 도메인 레이어 보일러플레이트를 생성하는 Rust 절차적 매크로입니다 — DTO, 리포지토리, 매퍼, SQL, 이벤트, 훅, CQRS 커맨드를 생성합니다.

## entity-derive를 사용하는 이유

| 문제점 | 해결책 |
|--------|--------|
| 엔티티당 200줄 이상의 보일러플레이트 | 속성으로 ~15줄 |
| 수동 DTO 동기화 | 자동 타입 안전 생성 |
| 민감한 데이터 노출 | `#[field(skip)]`으로 제외 보장 |
| 부분 업데이트 복잡성 | `Option<T>` 자동 래핑 |
| SQL 바인딩 오류 | 항상 동기화됨 |
| 수동 감사 로깅 | `#[entity(events)]`로 이벤트 생성 |
| 분산된 검증 로직 | `#[entity(hooks)]`로 생명주기 중앙화 |
| 일반적인 CRUD 명명 | `#[command(...)]`로 도메인 언어 사용 |

## 빠른 예제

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

**생성되는 코드:**
- `CreateUserRequest` — POST 요청용 DTO
- `UpdateUserRequest` — PATCH용 DTO (모든 필드 선택적)
- `UserResponse` — API 응답용 DTO (민감한 데이터 제외)
- `UserRepository` — 비동기 CRUD 트레이트 + SQL 구현
- `UserQuery` — 타입 안전 필터링 구조체
- `UserEvent` — `Created`, `Updated`, `Deleted` 이벤트
- `UserHooks` — 생명주기 훅 트레이트
- `UserCommand` — CQRS 커맨드 열거형
- `UserCommandHandler` — 비동기 커맨드 핸들러 트레이트

## 설치

```toml
[dependencies]
entity-derive = { version = "0.3", features = ["postgres"] }
uuid = { version = "1", features = ["v4", "v7"] }
chrono = { version = "0.4", features = ["serde"] }
serde = { version = "1", features = ["derive"] }
async-trait = "0.1"
sqlx = { version = "0.8", features = ["runtime-tokio", "postgres"] }
```

## 문서

| 주제 | 설명 |
|------|------|
| [[Attributes-ko\|속성]] | 전체 속성 참조 |
| [[Filtering-ko\|필터링]] | 타입 안전 쿼리 필터링 |
| [[Relations-ko\|관계]] | `belongs_to`와 `has_many` |
| [[Events-ko\|이벤트]] | 생명주기 이벤트 |
| [[Hooks-ko\|훅]] | Before/after 훅 |
| [[Commands-ko\|커맨드]] | CQRS 패턴 |
| [[Custom-SQL-ko\|커스텀 SQL]] | 복잡한 쿼리 |
| [[Examples-ko\|예제]] | 실제 사용 사례 |

---

<div align="center">

[![Crates.io](https://img.shields.io/crates/v/entity-derive.svg?style=flat-square)](https://crates.io/crates/entity-derive)
[![Documentation](https://img.shields.io/docsrs/entity-derive?style=flat-square)](https://docs.rs/entity-derive)
[![License](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](https://github.com/RAprogramm/entity-derive/blob/main/LICENSES/MIT.txt)

</div>
