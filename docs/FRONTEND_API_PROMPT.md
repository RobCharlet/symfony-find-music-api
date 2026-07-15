# Find Music API — Frontend Integration Guide

> **Self-contained reference for building any frontend client.**
> No backend knowledge required. All you need is here.

---

## 1. Project Overview

**Find Music** is a music collection management REST API. Users register, authenticate via JWT, and manage their personal album collections with external platform references (Discogs, Spotify, etc.).

- **Base URL**: Configurable (e.g. `https://api.findmusic.example.com`)
- **Content-Type**: All requests and responses use `application/json` unless noted otherwise
- **Error Content-Type**: `application/problem+json`
- **UUIDs**: All resource identifiers are UUID v4 strings
- **Dates**: ISO 8601 format (`2025-03-18T14:30:00+00:00`)

---

## 2. Authentication

### Login

```
POST /api/login_check
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "securepassword"
}
```

**Success (200)**:
```json
{
  "token": "eyJhbGciOi...",
  "refresh_token": "abc123def456..."
}
```

- `token` — JWT access token, valid for **24 hours**
- `refresh_token` — long-lived token for obtaining new access tokens

**Rate limit**: 3 attempts per 15 minutes. Exceeds → `429 Too Many Requests`.

### Refresh Token

```
POST /api/token/refresh
Content-Type: application/json

{
  "refresh_token": "abc123def456..."
}
```

**Success (200)**: Returns a new `{ token, refresh_token }` pair.

### Register (Public)

```
POST /api/register
Content-Type: application/json

{
  "email": "newuser@example.com",
  "password": "min8chars"
}
```

**Success (201)**: Empty body, `Location` header with the new user's URL.

### Using the Token

All authenticated endpoints require:

```
Authorization: Bearer <token>
```

### Public Endpoints (No Token Required)

| Path                | Description         |
|---------------------|---------------------|
| `POST /api/login_check`  | Login         |
| `POST /api/register`     | Registration  |
| `POST /api/token/refresh` | Refresh token |
| `GET /api/doc.json`      | OpenAPI spec  |
| `GET /api/doc`           | Swagger UI    |
| `GET /api/health`        | Healthcheck   |

---

## 3. Data Models

### Album

```json
{
  "uuid": "550e8400-e29b-41d4-a716-446655440000",
  "ownerUuid": "660e8400-e29b-41d4-a716-446655440001",
  "title": "OK Computer",
  "artist": "Radiohead",
  "format": "CD",
  "genre": "Alternative Rock",
  "releaseYear": 1997,
  "label": "Parlophone",
  "coverUrl": "https://example.com/cover.jpg",
  "isFavorite": false,
  "createdAt": "2025-01-15T10:30:00+00:00",
  "updatedAt": "2025-02-20T14:00:00+00:00",
  "externalReferences": [
    {
      "uuid": "770e8400-e29b-41d4-a716-446655440002",
      "albumUuid": "550e8400-e29b-41d4-a716-446655440000",
      "platform": "discogs",
      "externalId": "12345",
      "metadata": { "catno": "CDNODATA 02" }
    }
  ]
}
```

| Field              | Type               | Notes                                      |
|--------------------|--------------------|---------------------------------------------|
| `uuid`             | string (UUID)      | Read-only                                   |
| `ownerUuid`        | string (UUID)      | Read-only, set from auth context            |
| `title`            | string             | Required, max 255 chars                     |
| `artist`           | string             | Required, max 255 chars                     |
| `format`           | string             | **Required**, max 255 chars (e.g. "Vinyl", "CD", "Digital") |
| `genre`            | string \| null     | Optional, max 100 chars                     |
| `releaseYear`      | integer \| null    | Optional, range: 1900–2100                  |
| `label`            | string \| null     | Optional, max 255 chars                     |
| `coverUrl`         | string \| null     | Optional, must be a valid URL with TLD      |
| `isFavorite`       | boolean            | Optional, defaults to `false`               |
| `createdAt`        | string (ISO 8601)  | Read-only                                   |
| `updatedAt`        | string (ISO 8601)  | Read-only                                   |
| `externalReferences` | array            | Nested external references (read-only here) |

### External Reference

```json
{
  "uuid": "770e8400-e29b-41d4-a716-446655440002",
  "albumUuid": "550e8400-e29b-41d4-a716-446655440000",
  "platform": "discogs",
  "externalId": "12345",
  "metadata": { "catno": "CDNODATA 02" }
}
```

| Field       | Type            | Notes                                        |
|-------------|-----------------|----------------------------------------------|
| `uuid`      | string (UUID)   | Read-only                                    |
| `albumUuid` | string (UUID)   | Required on create, must be a valid UUID     |
| `platform`  | string (enum)   | Required — see Platform values below         |
| `externalId`| string          | Required, max 255 chars                      |
| `metadata`  | object \| null  | Optional, arbitrary key-value pairs          |

**Platform enum values**: `discogs`, `spotify`, `tidal`, `apple_music`

### User

```json
{
  "uuid": "660e8400-e29b-41d4-a716-446655440001",
  "email": "user@example.com"
}
```

> Roles are **not** exposed in the API response. Only `uuid` and `email` are returned.

### Paginated Response

All paginated endpoints wrap results in this structure:

```json
{
  "data": [ /* array of resources */ ],
  "pagination": {
    "currentPage": 1,
    "maxPerPage": 50,
    "totalItems": 142,
    "totalPages": 3,
    "hasNextPage": true,
    "hasPreviousPage": false
  }
}
```

### Import Report

```json
{
  "total": 50,
  "imported": 45,
  "skipped": 3,
  "errors": [
    { "line": 12, "message": "Missing required field: title" },
    { "line": 37, "message": "Invalid release year" }
  ]
}
```

---

## 4. Endpoint Reference

### User Endpoints

#### Register (Public)

```
POST /api/register
```

| Field      | Type   | Required | Constraints                  |
|------------|--------|----------|------------------------------|
| `email`    | string | Yes      | Valid email                  |
| `password` | string | Yes      | 8–180 chars                  |

**Response**: `201 Created` + `Location` header. Empty body.

#### Get Current User

```
GET /api/users/me
Authorization: Bearer <token>
```

**Response (200)**: User object `{ uuid, email }`.

#### Get User by UUID

```
GET /api/users/{uuid}
Authorization: Bearer <token>
```

**Response (200)**: User object.

#### Update User

```
PUT /api/users/{uuid}
Authorization: Bearer <token>
```

| Field             | Type          | Required | Constraints              |
|-------------------|---------------|----------|--------------------------|
| `email`           | string        | No       | Valid email if provided   |
| `password`        | string        | No       | Max 180 chars             |
| `currentPassword` | string        | No       | **Required when changing own password** (non-admin) |
| `roles`           | string[]      | No       | Admin-only field          |

**Response**: `204 No Content`.

> Non-admin users must provide `currentPassword` to change their password.

#### Delete User

```
DELETE /api/users/{uuid}
Authorization: Bearer <token>
```

**Response**: `204 No Content`.

#### Admin: Create User

```
POST /api/users
Authorization: Bearer <token>  (ROLE_ADMIN required)
```

| Field      | Type     | Required | Constraints                  |
|------------|----------|----------|------------------------------|
| `email`    | string   | Yes      | Valid email                  |
| `password` | string   | Yes      | 8–180 chars                  |
| `roles`    | string[] | No       | Defaults to `["ROLE_USER"]`  |

**Response**: `201 Created` + `Location` header. Empty body.

---

### Album Endpoints

All album endpoints require authentication.

#### Create Album

```
POST /api/albums
Authorization: Bearer <token>
```

| Field        | Type           | Required | Constraints                     |
|--------------|----------------|----------|---------------------------------|
| `title`      | string         | Yes      | Max 255 chars                   |
| `artist`     | string         | Yes      | Max 255 chars                   |
| `format`     | string         | Yes      | Max 255 chars                   |
| `genre`      | string \| null | No       | Max 100 chars                   |
| `releaseYear`| integer \| null| No       | 1900–2100                       |
| `label`      | string \| null | No       | Max 255 chars                   |
| `coverUrl`   | string \| null | No       | Valid URL with TLD              |
| `isFavorite` | boolean        | No       | Defaults to `false`             |

**Response**: `201 Created` + `Location` header. Empty body.

#### Get Album

```
GET /api/albums/{uuid}
Authorization: Bearer <token>
```

**Response (200)**: Full Album object with nested `externalReferences`.

#### Update Album

```
PUT /api/albums/{uuid}
Authorization: Bearer <token>
```

Same fields as Create Album (including `isFavorite`). All fields apply on update (title, artist, format remain required).

**Response**: `204 No Content`.

> Only the album owner (or admin) can update.

#### Delete Album

```
DELETE /api/albums/{uuid}
Authorization: Bearer <token>
```

**Response**: `204 No Content`.

#### List Albums by Owner

```
GET /api/collections/owner/{ownerUuid}?page=1&limit=50&sort_by=title&sort_order=ASC&genre=Rock&isFavorite=true&search=coltrane
Authorization: Bearer <token>
```

**Query Parameters**:

| Param        | Type    | Default | Values                                              |
|--------------|---------|---------|------------------------------------------------------|
| `page`       | integer | 1       | Min: 1                                               |
| `limit`      | integer | 50      | 1–100                                                |
| `sort_by`    | string  | —       | `title`, `artist`, `genre`, `releaseYear`, `format`, `label` |
| `sort_order` | string  | —       | `ASC`, `DESC`                                        |
| `genre`      | string  | —       | Filter by exact genre                                |
| `isFavorite` | boolean | —       | Filter by favorite status (`true` or `false`)        |
| `search`     | string  | —       | Full-text search on title, artist and label using PostgreSQL `websearch_to_tsquery`. Unlike `to_tsquery` or `plainto_tsquery`, this variant accepts natural language input: quotes for exact phrases (`"blue train"`), minus to exclude (`-live`), OR for alternatives (`vinyl OR cd`). No special syntax required for simple queries — just type words. When provided, results are sorted by relevance (`ts_rank`) instead of `sort_by`/`sort_order`. |

**Response (200)**: Paginated response with Album objects.

#### Collection Statistics

```
GET /api/collections/owner/{ownerUuid}/stats
Authorization: Bearer <token>
```

**Response (200)**:
```json
{
  "stats": {
    "totalAlbums": 42,
    "genres": { "Rock": 15, "Jazz": 8, "Electronic": 12, "Unknown": 7 },
    "formats": { "Vinyl": 20, "CD": 15, "Digital": 7 },
    "releaseYears": { "1995": 3, "2003": 5, "2020": 8, "Unknown": 2 },
    "labels": { "Blue Note": 5, "Ninja Tune": 8, "Sub Pop": 3 }
  }
}
```

> Only the collection owner (or admin) can view stats. Returns `403` for other users.
> Empty genres/release years are grouped under `"Unknown"`.

#### Export Collection

```
GET /api/collections/owner/{ownerUuid}/export?format=json
Authorization: Bearer <token>
```

**Query Parameters**:

| Param    | Type   | Default | Values        |
|----------|--------|---------|---------------|
| `format` | string | `json`  | `json`, `csv` |

**JSON Response (200)**: Streamed JSON with all albums and their external references.
```json
{
  "data": [
    {
      "albumUuid": "...",
      "title": "...",
      "artist": "...",
      "releaseYear": "...",
      "format": "...",
      "genre": "...",
      "label": "...",
      "coverUrl": "...",
      "createdAt": "...",
      "updatedAt": "...",
      "isFavorite": true,
      "externalReferences": [
        { "referenceUuid": "...", "platform": "discogs", "metadata": { ... } }
      ]
    }
  ]
}
```

**CSV Response (200)**: Streamed CSV file (`Content-Type: text/csv`) with columns: `album_uuid`, `title`, `artist`, `release_year`, `format`, `genre`, `label`, `cover_url`, `created_at`, `updated_at`, `is_favorite`, `external_references` (JSON-encoded).

**Errors**:
- `400` — Invalid format (not `json` or `csv`).
- `403` — Not the collection owner (and not admin).

> Only the collection owner (or admin) can export. The response is streamed for large collections.

---

### External Reference Endpoints

All endpoints require authentication.

#### Create External Reference

```
POST /api/external-references
Authorization: Bearer <token>
```

| Field       | Type           | Required | Constraints                              |
|-------------|----------------|----------|------------------------------------------|
| `albumUuid` | string (UUID)  | Yes      | Must be a valid UUID                     |
| `platform`  | string         | Yes      | One of: `discogs`, `spotify`, `tidal`, `apple_music` |
| `externalId`| string         | Yes      | Max 255 chars                            |
| `metadata`  | object \| null | No       | Arbitrary key-value pairs                |

**Response**: `201 Created` + `Location` header. Empty body.

#### Get External Reference

```
GET /api/external-references/{uuid}
Authorization: Bearer <token>
```

**Response (200)**: External Reference object.

#### Update External Reference

```
PUT /api/external-references/{uuid}
Authorization: Bearer <token>
```

| Field       | Type           | Required | Constraints                              |
|-------------|----------------|----------|------------------------------------------|
| `platform`  | string         | Yes      | One of: `discogs`, `spotify`, `tidal`, `apple_music` |
| `externalId`| string         | Yes      |                                          |
| `metadata`  | object \| null | No       | Arbitrary key-value pairs                |

**Response**: `204 No Content`.

#### Delete External Reference

```
DELETE /api/external-references/{uuid}
Authorization: Bearer <token>
```

**Response**: `204 No Content`.

#### List External References by Album

```
GET /api/external-references/album/{albumUuid}
Authorization: Bearer <token>
```

**Response (200)**:
```json
{
  "data": [ /* ExternalReference objects */ ]
}
```

> Not paginated — returns all references for the album.

---

### Import Endpoint

#### Import Discogs CSV

```
POST /api/collections/import/discogs
Authorization: Bearer <token>
Content-Type: multipart/form-data
```

| Field  | Type | Required | Constraints                         |
|--------|------|----------|-------------------------------------|
| `file` | file | Yes      | CSV file, max 5 MB, MIME: `text/csv` or `text/plain` |

**Response (200)**: Import Report object.

**Response (400)**: Import failed — may include partial report with errors.

---

### Admin Endpoints

Require `ROLE_ADMIN` authorization.

#### List All Albums

```
GET /api/admin/collections?page=1&limit=50
Authorization: Bearer <token>
```

| Param  | Type    | Default |
|--------|---------|---------|
| `page` | integer | 1       |
| `limit`| integer | 50      |

**Response (200)**: Paginated response with Album objects (all users).

#### List All External References

```
GET /api/admin/external-references?page=1&limit=50
Authorization: Bearer <token>
```

| Param  | Type    | Default |
|--------|---------|---------|
| `page` | integer | 1       |
| `limit`| integer | 50      |

**Response (200)**: Paginated response with External Reference objects (all users).

---

## 5. Error Contract

All errors return `Content-Type: application/problem+json` with this base shape:

```json
{
  "type": "error_type",
  "title": "Human-Readable Title",
  "status": 400,
  "detail": "Specific error message."
}
```

### Error Types

| Type                       | Status | When                                          |
|----------------------------|--------|-----------------------------------------------|
| `invalid_json`             | 400    | Request body is not valid JSON                |
| `validation_error`         | 422    | One or more fields fail validation            |
| `unauthorized`             | 401    | Missing or invalid JWT token                  |
| `forbidden`                | 403    | Insufficient permissions / not resource owner |
| `invalid_current_password` | 403    | Wrong `currentPassword` on self-update        |
| `not_found`                | 404    | Resource does not exist                       |
| `conflict`                 | 409    | Unique constraint violation (e.g. duplicate email) |
| `server_error`             | 500    | Unexpected server error                       |

### Validation Error (422) — Extended Shape

```json
{
  "type": "validation_error",
  "title": "Validation Failed",
  "status": 422,
  "detail": "One or more fields are invalid.",
  "violations": [
    {
      "field": "title",
      "message": "This value should not be blank."
    },
    {
      "field": "releaseYear",
      "message": "This value should be between 1900 and 2100."
    }
  ]
}
```

### Invalid JSON (400)

```json
{
  "type": "invalid_json",
  "title": "Invalid JSON",
  "status": 400,
  "detail": "Syntax error (specific parse error message)."
}
```

### Not Found (404)

```json
{
  "type": "not_found",
  "title": "Not Found",
  "status": 404,
  "detail": "Album not found."
}
```

### Forbidden (403)

```json
{
  "type": "forbidden",
  "title": "Forbidden",
  "status": 403,
  "detail": "Forbidden."
}
```

### Invalid Current Password (403)

```json
{
  "type": "invalid_current_password",
  "title": "Invalid Current Password",
  "status": 403,
  "detail": "Invalid current user's password."
}
```

### Conflict (409)

```json
{
  "type": "conflict",
  "title": "Conflict",
  "status": 409,
  "detail": "A resource with the same unique constraint already exists."
}
```

### Server Error (500)

```json
{
  "type": "server_error",
  "title": "Internal Server Error",
  "status": 500,
  "detail": "An unexpected error occurred."
}
```

---

## 6. Conventions & Implementation Notes

### Ownership Model
- Albums are owned by the user who creates them (`ownerUuid` set from JWT)
- Only the owner (or admin) can update/delete their albums and associated external references
- Attempting to modify another user's resource returns `403 Forbidden`

### Location Headers
- `POST` endpoints that create resources return `201 Created` with a `Location` header pointing to the new resource URL

### Partial Updates
- `PUT` endpoints for users accept partial payloads — only send fields you want to change
- `PUT` endpoints for albums require `title`, `artist`, and `format` (they remain mandatory)
- `PUT` for external references requires `platform` and `externalId`

### Password Changes
- Non-admin users changing their own password must include `currentPassword` in the request
- Admins can update any user without `currentPassword`

### CORS
- Allowed methods: `GET`, `POST`, `PUT`, `DELETE`, `OPTIONS`
- Allowed headers: `Content-Type`, `Authorization`, `X-Request-ID`
- Credentials: not allowed (`Access-Control-Allow-Credentials: false`)
- Preflight cache: 3600 seconds

### Rate Limiting
- Login (`POST /api/login_check`): 3 attempts per 15 minutes per IP
- Exceeding returns `429 Too Many Requests`

### OpenAPI Spec
- Full machine-readable spec available at `GET /api/doc.json`
- Interactive Swagger UI at `GET /api/doc`
