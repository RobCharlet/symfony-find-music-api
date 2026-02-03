# Plan : Base API Symfony 8 — Architecture DDD-CQRS

## Vision fonctionnelle complète

| Fonctionnalité | Description |
|----------------|-------------|
| Multi-utilisateur | JWT auth (email + mot de passe) |
| Collection | Albums privés par utilisateur, CRUD manuel |
| Album | Oeuvre musicale (title, artist, releaseYear, genre, label, coverUrl) — pas de format |
| ExternalReference | Références externes par plateforme (Discogs, Spotify, Tidal, Apple Music) avec metadata spécifique |
| Partage | Lien unique pour partager sa collection |
| Recherche | Full-text + filtres (genre, artiste, année) |
| Historique d'écoute | Marquer un album écouté avec date |
| Notes / favoris | Note 1-5 + marquage favori |
| Tags personnels | Tags libres ("chill", "road trip", "matin") |
| Import Discogs | Synchro avec l'API Discogs (plus tard) |
| Reco IA | Questionnaire IA pour recommander un disque (architecture à préparer, détails à définir) |
| Client | API-first, type de client pas encore décidé |

## Scope première étape

**Socle technique + CRUD Album + ExternalReference CQRS + User/JWT**. On avance étape par étape.

## Décisions techniques

| Sujet | Choix |
|-------|-------|
| Bounded contexts | `Collection` (Album, ExternalReference) + `Identity` (User/Auth) |
| Entité principale | `Album` = oeuvre musicale (sans format) |
| ExternalReference | Entité liée à Album (OneToMany), porte le lien vers une plateforme + metadata spécifique |
| Propriétés Album | title, artist, releaseYear, genre?, label?, coverUrl? |
| Propriétés ExternalReference | platform (enum), externalId, metadata (JSON nullable) |
| Relation Album ↔ ExternalReference | Album 1 --- N ExternalReference, contrainte unique (album_uuid, platform, external_id) |
| Format physique | Stocké dans metadata d'ExternalReference (ex: Discogs → {format: "Vinyl"}) |
| PlatformEnum | discogs, spotify, tidal, apple_music |
| SGBD | PostgreSQL 16 |
| Docker | Oui (PHP-FPM + PostgreSQL + Nginx) |
| Tests | PHPUnit dès le départ |
| Auth | JWT via LexikJWTAuthenticationBundle |
| Handlers Messenger | `#[AsMessageHandler]` (attributs PHP) |
| Commands | Static factory methods (`withData()`, `withUuid()`) |

---

## Étape 1 — Docker ✅

**Fichiers créés :**
- `compose.yaml` — services : `php` (8.4-fpm), `database` (postgres:16-alpine), `nginx` (alpine)
- `compose.override.yaml`

---

## Étape 2 — Dépendances Composer ✅

```bash
composer require symfony/orm-pack symfony/messenger symfony/serializer-pack symfony/validator symfony/uid
composer require symfony/security-bundle lexik/jwt-authentication-bundle
composer require --dev symfony/phpunit-bridge
```

---

## Étape 3 — Structure DDD + Configuration framework ✅

### Arborescence

```
src/
├── Collection/
│   ├── Domain/
│   │   ├── Album.php
│   │   ├── ExternalReference.php
│   │   ├── PlatformEnum.php
│   │   ├── Repository/
│   │   │   ├── AlbumReaderInterface.php
│   │   │   ├── AlbumWriterInterface.php
│   │   │   ├── ExternalReferenceReaderInterface.php
│   │   │   └── ExternalReferenceWriterInterface.php
│   │   ├── UuidGeneratorInterface.php
│   │   └── Exception/
│   │       ├── AlbumNotFoundException.php
│   │       ├── ExternalReferenceNotFoundException.php
│   │       └── ValidatorException.php
│   ├── App/
│   │   ├── Command/
│   │   │   ├── AddAlbumCommand.php
│   │   │   ├── UpdateAlbumCommand.php
│   │   │   ├── DeleteAlbumCommand.php
│   │   │   ├── AddExternalReferenceCommand.php
│   │   │   ├── UpdateExternalReferenceCommand.php
│   │   │   └── DeleteExternalReferenceCommand.php
│   │   ├── CommandHandler/
│   │   │   ├── AddAlbumCommandHandler.php
│   │   │   ├── UpdateAlbumCommandHandler.php
│   │   │   ├── DeleteAlbumCommandHandler.php
│   │   │   ├── AddExternalReferenceCommandHandler.php
│   │   │   ├── UpdateExternalReferenceCommandHandler.php
│   │   │   └── DeleteExternalReferenceCommandHandler.php
│   │   ├── Query/
│   │   │   ├── FindAlbumQuery.php
│   │   │   ├── FindAlbumsByOwnerQuery.php
│   │   │   └── FindExternalReferencesByAlbumQuery.php
│   │   └── QueryHandler/
│   │       ├── FindAlbumQueryHandler.php
│   │       ├── FindAlbumsByOwnerQueryHandler.php
│   │       └── FindExternalReferencesByAlbumQueryHandler.php
│   ├── Infra/
│   │   ├── Repository/DoctrineORM/
│   │   │   ├── AlbumReader.php
│   │   │   ├── AlbumWriter.php
│   │   │   ├── ExternalReferenceReader.php
│   │   │   └── ExternalReferenceWriter.php
│   │   ├── Resources/config/
│   │   │   ├── doctrine-mapping/
│   │   │   │   ├── Album.orm.xml
│   │   │   │   └── ExternalReference.orm.xml
│   │   │   └── validation/
│   │   │       ├── command/
│   │   │       │   ├── AddAlbumCommand.yml
│   │   │       │   ├── UpdateAlbumCommand.yml
│   │   │       │   ├── DeleteAlbumCommand.yml
│   │   │       │   ├── AddExternalReferenceCommand.yml
│   │   │       │   ├── UpdateExternalReferenceCommand.yml
│   │   │       │   └── DeleteExternalReferenceCommand.yml
│   │   │       └── query/
│   │   │           ├── FindAlbumQuery.yml
│   │   │           ├── FindAlbumsByOwnerQuery.yml
│   │   │           └── FindExternalReferencesByAlbumQuery.yml
│   │   └── UuidGenerator.php
│   └── UI/
│       ├── Controller/
│       │   ├── AlbumController.php
│       │   └── ExternalReferenceController.php
│       ├── RestNormalizer/
│       │   ├── AlbumNormalizer.php
│       │   └── ExternalReferenceNormalizer.php
│       └── EventListener/
│           └── ExceptionListener.php
│
├── Identity/
│   ├── Domain/
│   │   ├── User.php
│   │   └── Exception/
│   │       └── UserNotFoundException.php
│   ├── App/
│   │   ├── Command/
│   │   │   └── RegisterUserCommand.php
│   │   └── CommandHandler/
│   │       └── RegisterUserCommandHandler.php
│   ├── Infra/
│   │   ├── Repository/DoctrineORM/
│   │   │   └── UserRepository.php
│   │   └── Resources/config/doctrine-mapping/
│   │       └── User.orm.xml
│   └── UI/
│       └── Controller/
│           └── AuthController.php
│
└── Kernel.php
```

### Configuration framework ✅

- `config/packages/messenger.yaml` : command_bus + query_bus avec middleware validation
- `config/packages/doctrine.yaml` : auto_mapping true, mapping XML Collection
- `config/services.yaml` : autowire + autoconfigure, resource `App\`
- `config/packages/security.yaml` : JWT stateless (à intégrer avec Identity)
- `config/packages/validator.yaml` : mapping paths vers validation YAML

---

## Étape 4 — Domain

### Collection/Domain

**`Album.php`** — `final class`, constructeur :
- `Uuid $uuid` (readonly), `Uuid $ownerUuid` (readonly, référence cross-context vers User)
- `string $title`, `string $artist`, `int $releaseYear`
- `?string $genre`, `?string $label`, `?string $coverUrl`
- `DateTimeImmutable $createdAt`, `DateTimeImmutable $updatedAt`
- Getters + `update(title, artist, releaseYear, genre, label, coverUrl)`
- Pas de référence à ExternalReference (relation unidirectionnelle, DDD pur)

**`ExternalReference.php`** — `class`, constructeur :
- `Uuid $uuid` (readonly), `Album $album` (immuable après création)
- `PlatformEnum $platform`, `string $externalId`, `?array $metadata`
- Getters + `update(platform, externalId, metadata)` — sans `$album` (relation immuable)

**`PlatformEnum.php`** — backed enum : discogs, spotify, tidal, apple_music

**Ports** :
- `AlbumReaderInterface` : `findByUuid(Uuid): Album`, `findAllByOwnerUuid(Uuid): array`
- `AlbumWriterInterface` : `save(Album): void`, `delete(Album): void`
- `ExternalReferenceReaderInterface` : `findByUuid(Uuid): ExternalReference`, `findAllByAlbumUuid(Uuid): array`
- `ExternalReferenceWriterInterface` : `save(ExternalReference): void`, `delete(ExternalReference): void`
- `UuidGeneratorInterface` : `generate(): string`

**Exceptions** : `AlbumNotFoundException`, `ExternalReferenceNotFoundException`, `ValidatorException`

### Identity/Domain

**`User.php`** — `final class` :
- `string $uuid`, `string $email`, `string $hashedPassword`
- Implémente `UserInterface` + `PasswordAuthenticatedUserInterface` de Symfony Security

**Exception** : `UserNotFoundException`

**Vérification :** `php -l` passe sur tous les fichiers

---

## Étape 5 — Application (CQRS)

### Collection — Album Commands
- `AddAlbumCommand` : uuid, ownerUuid, title, artist, releaseYear, genre?, label?, coverUrl? + `withData(Uuid, Uuid, array)`
- `UpdateAlbumCommand` : uuid, title, artist, releaseYear, genre?, label?, coverUrl? + `withData(Uuid, array)`
- `DeleteAlbumCommand` : uuid + `withUuid(Uuid)`

### Collection — Album Handlers (`#[AsMessageHandler]`)
- `AddAlbumCommandHandler(AlbumWriterInterface)` → crée Album, persiste
- `UpdateAlbumCommandHandler(AlbumReaderInterface, AlbumWriterInterface)` → lit, update(), persiste
- `DeleteAlbumCommandHandler(AlbumReaderInterface, AlbumWriterInterface)` → lit, supprime

### Collection — Album Queries
- `FindAlbumQuery` : uuid + `withUuid(Uuid)`
- `FindAlbumsByOwnerQuery` : ownerUuid + `withOwnerUuid(Uuid)`
- Handlers retournent `Album` ou `Album[]`

### Collection — ExternalReference Commands
- `AddExternalReferenceCommand` : uuid, albumUuid, platform (string), externalId, metadata? + `withData(Uuid, Uuid, array)`
- `UpdateExternalReferenceCommand` : uuid, platform, externalId, metadata? + `withData(Uuid, array)`
- `DeleteExternalReferenceCommand` : uuid + `withUuid(Uuid)`

### Collection — ExternalReference Handlers (`#[AsMessageHandler]`)
- `AddExternalReferenceCommandHandler(AlbumReaderInterface, ExternalReferenceWriterInterface)` → vérifie album, crée ExternalReference avec `PlatformEnum::from()`, persiste
- `UpdateExternalReferenceCommandHandler(ExternalReferenceReaderInterface, ExternalReferenceWriterInterface)` → lit, update(), persiste
- `DeleteExternalReferenceCommandHandler(ExternalReferenceReaderInterface, ExternalReferenceWriterInterface)` → lit, supprime

### Collection — ExternalReference Queries
- `FindExternalReferencesByAlbumQuery` : albumUuid + `withAlbumUuid(Uuid)`
- Handler retourne `ExternalReference[]`

### Identity — Command
- `RegisterUserCommand` : email, plainPassword (avec contraintes Assert)
- `RegisterUserCommandHandler` → hash password, crée User, persiste

**Vérification :** `bin/console debug:messenger` montre les handlers sur les bons bus

---

## Étape 6 — Infrastructure

### Collection/Infra — Album
- `AlbumReader` : EntityManagerInterface, `findByUuid()` + `findAllByOwnerUuid()`
- `AlbumWriter` : persist+flush / remove+flush
- `Album.orm.xml` : PK uuid, owner_uuid, champs obligatoires + nullable (pas de relation vers ExternalReference — unidirectionnelle)

### Collection/Infra — ExternalReference
- `ExternalReferenceReader` : `findByUuid()` (throws ExternalReferenceNotFoundException) + `findAllByAlbumUuid()`
- `ExternalReferenceWriter` : persist+flush / remove+flush
- `ExternalReference.orm.xml` : PK uuid, ManyToOne album unidirectionnel (FK album_uuid, pas de inversed-by), platform (enumType PlatformEnum), external_id, metadata (json), contrainte unique (album_uuid, platform, external_id)

### Collection/Infra — Validation YAML
- Album : AddAlbumCommand.yml, UpdateAlbumCommand.yml, DeleteAlbumCommand.yml (sans format)
- ExternalReference : AddExternalReferenceCommand.yml (platform Choice[discogs,spotify,tidal,apple_music], externalId NotBlank), UpdateExternalReferenceCommand.yml, DeleteExternalReferenceCommand.yml, FindExternalReferencesByAlbumQuery.yml

### Identity/Infra
- `UserRepository` : find par email (pour le provider Security), find par uuid
- `User.orm.xml` : PK uuid, email (unique), hashed_password

**Vérification :** `bin/console doctrine:mapping:info` affiche Album + ExternalReference + User

---

## Étape 7 — UI

### Collection/UI — Album
- `AlbumController` (routes protégées JWT) :
  - `POST /api/albums` → 201 + Location header
  - `GET /api/albums/{uuid}` → 200
  - `GET /api/albums/owner/{uuid}` → 200
  - `PUT /api/albums/{uuid}` → 204
  - `DELETE /api/albums/{uuid}` → 204
- `AlbumNormalizer` : uuid, title, artist, genre, releaseYear, label, coverUrl, createdAt, updatedAt (pas d'externalReferences — récupérées via leur propre endpoint)

### Collection/UI — ExternalReference
- `ExternalReferenceController` (routes sous `/api/albums/{albumUuid}/external-references`) :
  - `POST /` → 201 + Location header
  - `GET /` → 200 (liste par album)
  - `PUT /{uuid}` → 204
  - `DELETE /{uuid}` → 204
- `ExternalReferenceNormalizer` : uuid, platform, externalId, metadata

### Collection/UI — ExceptionListener
- `HandlerFailedException` → unwrap : AlbumNotFoundException → 404, ExternalReferenceNotFoundException → 404
- `ValidationFailedException` → 400

### Identity/UI
- `AuthController` (routes publiques) :
  - `POST /api/auth/register` — inscription
  - `POST /api/auth/login` — connexion (géré par LexikJWT, retourne le token)

**Vérification :** `bin/console debug:router` affiche toutes les routes

---

## Étape 8 — PHPUnit

### Tests Album ✅
- `tests/Unit/Collection/App/Command/AddAlbumCommandTest.php`
- `tests/Unit/Collection/App/Command/UpdateAlbumCommandTest.php`
- `tests/Unit/Collection/App/Command/DeleteAlbumCommandTest.php`
- `tests/Unit/Collection/App/CommandHandler/AddAlbumCommandHandlerTest.php`
- `tests/Unit/Collection/App/CommandHandler/UpdateAlbumCommandHandlerTest.php`
- `tests/Unit/Collection/App/CommandHandler/DeleteAlbumCommandHandlerTest.php`
- `tests/Unit/Collection/App/Query/FindAlbumQueryTest.php`
- `tests/Unit/Collection/App/Query/FindAlbumsByOwnerQueryTest.php`
- `tests/Unit/Collection/App/QueryHandler/FindAlbumQueryHandlerTest.php`
- `tests/Unit/Collection/App/QueryHandler/FindAlbumsByOwnerQueryHandlerTest.php`

### Tests ExternalReference (à créer)
- `tests/Unit/Collection/App/Command/AddExternalReferenceCommandTest.php`
- `tests/Unit/Collection/App/Command/UpdateExternalReferenceCommandTest.php`
- `tests/Unit/Collection/App/Command/DeleteExternalReferenceCommandTest.php`
- `tests/Unit/Collection/App/CommandHandler/AddExternalReferenceCommandHandlerTest.php` (+ test AlbumNotFoundException)
- `tests/Unit/Collection/App/CommandHandler/UpdateExternalReferenceCommandHandlerTest.php` (+ test ExternalReferenceNotFoundException)
- `tests/Unit/Collection/App/CommandHandler/DeleteExternalReferenceCommandHandlerTest.php` (+ test ExternalReferenceNotFoundException)
- `tests/Unit/Collection/App/Query/FindExternalReferencesByAlbumQueryTest.php`
- `tests/Unit/Collection/App/QueryHandler/FindExternalReferencesByAlbumQueryHandlerTest.php`

### Tests Domain (à créer)
- `tests/Unit/Collection/Domain/AlbumTest.php` — création + update
- `tests/Unit/Identity/Domain/UserTest.php` — création

**Vérification :** `bin/phpunit` passe

---

## Étape 9 — Migration + Test end-to-end

```bash
# Générer les clés JWT
bin/console lexik:jwt:generate-keypair

# Migrations
bin/console doctrine:migrations:diff
bin/console doctrine:migrations:migrate
```

**Vérification curl :**
1. `POST /api/auth/register` → 201
2. `POST /api/auth/login` → 200 + token JWT
3. `POST /api/albums` (avec Bearer token) → 201
4. `GET /api/albums/{uuid}` → 200
5. `PUT /api/albums/{uuid}` → 204
6. `DELETE /api/albums/{uuid}` → 204
7. `POST /api/albums/{uuid}/external-references` → 201
8. `GET /api/albums/{uuid}/external-references` → 200
9. `PUT /api/albums/{uuid}/external-references/{refUuid}` → 204
10. `DELETE /api/albums/{uuid}/external-references/{refUuid}` → 204
11. `GET /api/albums` (sans token) → 401
12. `GET /api/albums/{uuid-inexistant}` → 404
