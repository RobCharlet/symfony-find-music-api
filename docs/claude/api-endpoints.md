# API Endpoints

> Référence complète des routes. Consulté à la demande par Claude — pas injecté dans chaque prompt.

## Shared context

| Method | Path          | Auth     | Description       |
|--------|---------------|----------|-------------------|
| `GET`  | `/api/health` | Public   | Service healthcheck |

## User context

| Method   | Path                    | Auth           | Description              |
|----------|-------------------------|----------------|--------------------------|
| `POST`   | `/api/login_check`      | Public         | JWT login                |
| `POST`   | `/api/register`         | Public         | Self-registration        |
| `POST`   | `/api/users`            | `ROLE_ADMIN`   | Admin user creation      |
| `GET`    | `/api/users/me`         | Authenticated  | Current user identity    |
| `GET`    | `/api/users/{uuid}`     | Authenticated  | Find user                |
| `PUT`    | `/api/users/{uuid}`     | Authenticated  | Update user              |
| `DELETE` | `/api/users/{uuid}`     | Authenticated  | Delete user              |

## Collection context

| Method   | Path                                         | Auth          | Description                     |
|----------|----------------------------------------------|---------------|---------------------------------|
| `POST`   | `/api/albums`                                | Authenticated | Add album                       |
| `GET`    | `/api/albums/{uuid}`                         | Authenticated | Find album                      |
| `PUT`    | `/api/albums/{uuid}`                         | Authenticated | Update album                    |
| `DELETE` | `/api/albums/{uuid}`                         | Authenticated | Delete album                    |
| `GET`    | `/api/collections/owner/{uuid}`              | Authenticated | Find albums by owner (supports `?search=` via `websearch_to_tsquery`) |
| `GET`    | `/api/collections/owner/{uuid}/stats`        | Authenticated | Collection statistics by owner  |
| `GET`    | `/api/collections/owner/{uuid}/export`       | Authenticated | Export collection (JSON/CSV)    |
| `POST`   | `/api/external-references`                   | Authenticated | Add external reference          |
| `GET`    | `/api/external-references/{uuid}`            | Authenticated | Find external reference         |
| `PUT`    | `/api/external-references/{uuid}`            | Authenticated | Update external reference       |
| `DELETE` | `/api/external-references/{uuid}`            | Authenticated | Delete external reference       |
| `GET`    | `/api/external-references/album/{albumUuid}` | Authenticated | Find external refs by album     |
| `POST`   | `/api/collections/import/discogs`            | Authenticated | Import albums from Discogs CSV  |