# CLAUDE.md

> **Read This First.** These rules are binding. Assume PRs will be auto-checked against them. If something is unclear: **stop and ask** before writing code.

## Solo Developer Context

- This is **not** an enterprise-level project (yet).
- Prefer simple, direct solutions over architecture theater.
- Shipping value now is more important than speculative perfection.

### Default Approach

- **Always assume this is a POC** unless explicitly told otherwise.
- Start with the most obvious implementation that works.
- Keep scope tight and easy to review.

### What NOT to do

- Do not build for imaginary future requirements.
- Do not introduce patterns unless the current problem requires them.
- Do not over-engineer error handling for unlikely edge cases.
- Do not optimize prematurely.
- Do not add configuration for rarely changing behavior.

---

## Very Important: Before Any Commit

Run these commands and fix failures before committing:

- `composer validate --strict`
- `symfony console lint:yaml config/`
- `symfony console lint:container`
- `symfony php bin/phpunit`
- `./vendor/bin/php-cs-fixer fix`
- `vendor/bin/phpstan analyse --memory-limit 256M`

If a required command is missing or fails for environment reasons: stop and ask.

---

## Project Overview

We are building a **Symfony 8 API** (PHP 8.4+) with DDD/CQRS structure and two bounded contexts:

- `Collection` (Album, ExternalReference)
- `User` (User/Auth)

Goal: maintain clear domain boundaries, predictable APIs, and fast iteration.

---

## Red Alert Rules (Break = Block)

1. **Zero-Duplication Doctrine**: if a utility exists, use or extend it.
2. **Mandatory Repo Crawl Before Typing**: search first (`rg`) before implementing.
3. **Scope-Laser Mode**: edit only files needed for the ticket.
4. **One Purpose / One Function**: split “and also...” behavior.
5. **Atomic Commits**: one logical change per commit.
6. **DRY or Die Tryin'**: no copy-paste branches of existing logic.
7. **Expand, Don’t Explode**: extend existing modules before creating new abstractions.
8. **Simplicity Tax**: if a diff takes >30s to understand, simplify it.
9. **Comment Quota**: if code needs a paragraph, improve the code first.
10. **Kill Dead Code**: remove unused flags, paths, and stale TODOs.
11. **Performance Is a Feature**: do not ship avoidable regressions.
12. **Linter = Law**: no merge with lint/test failures.
13. **Context > Cleverness**: readability beats “smart” code.
14. **Fail Fast, Loud, Early**: reject invalid inputs early.
15. **Docs or It Didn’t Ship**: public APIs need concise PHPDoc.

---

## Runtime & Toolchain

- **Runtime:** PHP 8.4+
- **Framework:** Symfony 8
- **Dependency manager:** Composer only
- **Database/ORM:** Doctrine ORM + Doctrine Migrations
- **Auth:** LexikJWTAuthenticationBundle (JWT TTL : 86400s / 24h)
- **API Doc:** NelmioApiDocBundle — spec disponible sur `GET /api/doc.json` (public)
- **Testing:** PHPUnit 12
- **Architecture:** DDD + CQRS with Messenger

---

## Architecture Rules

- Keep layers explicit: `Domain`, `App`, `Infra`, `UI`.
- Domain layer must not depend on Symfony or Doctrine.
- App layer orchestrates use cases (commands/queries + handlers).
- Infra layer implements repositories/adapters.
- UI layer handles HTTP/API concerns only.
- Cross-context references should be by ID/value object, not rich object graphs.

---

## Directory Map (Follow These Conventions)

- `src/Collection/`: Collection bounded context
- `src/User/`: User bounded context
- `src/Shared/`: shared cross-context technical code
- `src/*/App/Command*`: write use cases
- `src/*/App/Query*`: read use cases
- `src/*/Domain/`: entities, value objects, domain services, interfaces
- `src/*/Infra/`: Doctrine/security/adapters/resources
- `src/*/UI/Controller`: HTTP controllers
- `src/*/UI/EventListener`: context-level exception listeners
- `config/`: framework and package config
- `migrations/`: Doctrine migrations
- `tests/`: automated tests

Do not edit generated/cache/build artifacts.

---

## Messaging, Validation, Persistence

- Use Messenger buses consistently for CQRS flow.
- Validate input at boundary (request DTO/command creation).
- Keep transactions in the application/infra boundary, never in controllers.
- Do not access persistence directly from UI/controller layer.
- Prefer explicit repository interfaces in Domain and concrete adapters in Infra.

---

## API & Error Handling

- Controllers stay thin: parse input, call use case, map output.
- Use `$request->toArray()` for JSON payload parsing (not `json_decode` manually).
- Controllers extract auth context via a private `getUserAuthorization()` helper returning `[$userUuid, $isAdmin]`.
- Ownership checks happen in command/query handlers, not in controllers.
- `OwnershipForbiddenException` (Domain) → `403` via bounded-context `ExceptionListener`.
- Return predictable JSON error shapes.
- Use bounded-context listeners for business errors.
- Keep `Shared` global listener as technical fallback only.

---

## Authentication & Roles

- **JWT stateless auth** via LexikJWTAuthenticationBundle.
- Login: `POST /api/login_check` with `{ "email": "…", "password": "…" }`.
- Two roles: `ROLE_USER` (default on self-registration), `ROLE_ADMIN`.
- Public endpoints (no token required): `/api/login_check`, `/api/register`, `/api/doc.json`, `/api/health`.
- Admin-only: `POST /api/users` (create user with custom roles).
- All other `/api/*` routes require `IS_AUTHENTICATED_FULLY`.
- Registration vs admin creation are separate flows:
  - `RegistrationController` — public, assigns `ROLE_USER`.
  - `UserController::createUser` — requires `ROLE_ADMIN`, accepts custom `roles`.
  - Both use `CreateUserCommand` with factory methods (`forSelfRegistration`, `forAdminCreation`).

---

## API Endpoints

### Shared context

| Method | Path          | Auth     | Description       |
|--------|---------------|----------|-------------------|
| `GET`  | `/api/health` | Public   | Service healthcheck |

### User context

| Method   | Path                    | Auth           | Description              |
|----------|-------------------------|----------------|--------------------------|
| `POST`   | `/api/login_check`      | Public         | JWT login                |
| `POST`   | `/api/register`         | Public         | Self-registration        |
| `POST`   | `/api/users`            | `ROLE_ADMIN`   | Admin user creation      |
| `GET`    | `/api/users/me`         | Authenticated  | Current user identity    |
| `GET`    | `/api/users/{uuid}`     | Authenticated  | Find user                |
| `PUT`    | `/api/users/{uuid}`     | Authenticated  | Update user              |
| `DELETE` | `/api/users/{uuid}`     | Authenticated  | Delete user              |

### Collection context

| Method   | Path                                         | Auth          | Description                     |
|----------|----------------------------------------------|---------------|---------------------------------|
| `POST`   | `/api/albums`                                | Authenticated | Add album                       |
| `GET`    | `/api/albums/{uuid}`                         | Authenticated | Find album                      |
| `PUT`    | `/api/albums/{uuid}`                         | Authenticated | Update album                    |
| `DELETE` | `/api/albums/{uuid}`                         | Authenticated | Delete album                    |
| `GET`    | `/api/albums/owner/{uuid}`                   | Authenticated | Find albums by owner            |
| `POST`   | `/api/external-references`                   | Authenticated | Add external reference          |
| `GET`    | `/api/external-references/{uuid}`            | Authenticated | Find external reference         |
| `PUT`    | `/api/external-references/{uuid}`            | Authenticated | Update external reference       |
| `DELETE` | `/api/external-references/{uuid}`            | Authenticated | Delete external reference       |
| `GET`    | `/api/external-references/album/{albumUuid}` | Authenticated | Find external refs by album     |

---

## Testing Rules

- Prioritize use-case tests (command/query handlers) and API behavior tests.
- Add regression tests for every bug fix.
- Keep fixtures/factories readable and deterministic.
- Avoid brittle tests coupled to implementation details.
- Use realistic data in tests (real artist names, album titles, labels), not generic English placeholders like "Test Artist" or "Test Album".

---

## Ticket Management

- Active tickets live in `ROADMAP.md`.
- When a ticket is done, move it from `ROADMAP.md` to `ROADMAP_DONE.md` with a `Date de complétion` field.

---

## Coding Conventions

- PSR-12 code style
- Strict typing: Currently not enforced (codebase does not use `declare(strict_types=1);`)
- Small methods, explicit naming, no hidden side effects.
- Prefer value objects for constrained domain data.
- Avoid static mutable state.
- Keep constructor injection straightforward.

---

## Practical Command Cheat Sheet

> **Important:** Always use `symfony php` / `symfony console` (Symfony CLI) instead of `bin/phpunit` / `bin/console` directly. The Symfony CLI auto-exposes Docker environment variables (e.g. dynamic PostgreSQL port), which are required for DB-dependent commands and tests.

```bash
# Install/update dependencies
composer install
composer update

# Run tests
symfony php bin/phpunit

# Code quality
./vendor/bin/php-cs-fixer fix
vendor/bin/phpstan analyse --memory-limit 256M

# Symfony lint/debug helpers
symfony console lint:yaml config/
symfony console lint:container
symfony console debug:router
symfony console debug:container
symfony console debug:autowiring
symfony console debug:messenger

# Cache
symfony console cache:clear

# Migrations
symfony console doctrine:migrations:status
symfony console doctrine:migrations:migrate
```

---

## Agent Behavior

- Before writing code, search the repository with `rg` to find existing implementations.
- Reuse existing utilities, helpers, and patterns already present in the codebase.
- If a change is likely to exceed ~200 lines or touch more than ~5 files, stop and request `Need-Human-Approval`.
- If requirements are unclear or ambiguous, ask clarifying questions before coding.
- **Always check context7 documentation before proposing any configuration or API usage for external libraries/tools** (PHPStan, Symfony bundles, etc.).
