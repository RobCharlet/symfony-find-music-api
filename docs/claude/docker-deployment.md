# Docker & Deployment

- **Dev:** `compose.yaml` — PostgreSQL only (managed by Doctrine bundle). Run with `docker compose up -d`.
- **Prod:** `docker-compose.prod.yml` — full stack (app + nginx + db). Run with `docker compose -f docker-compose.prod.yml up -d`.

## Docker files

- `Dockerfile` — PHP 8.4-FPM, OPcache, Composer install (no-dev)
- `docker/nginx/Dockerfile` — nginx 1.27-alpine reverse proxy
- `docker/nginx/default.conf` — FastCGI proxy to `app:9000`
- `docker/php/conf.d/zz-app.ini` — PHP runtime config (OPcache, memory)
- `docker/php/pool.d/zz-healthcheck.conf` — FPM ping/pong healthcheck

## Prod commands

```bash
# Build images
docker compose -f docker-compose.prod.yml build

# Start stack
docker compose -f docker-compose.prod.yml up -d

# Run migrations
docker compose -f docker-compose.prod.yml exec app php bin/console doctrine:migrations:migrate --no-interaction
```

## Secrets management

- **Symfony Vault:** `APP_SECRET` and `JWT_PASSPHRASE` are stored in encrypted Symfony Vault files (`config/secrets/{env}/`). Decrypt keys (`*.decrypt.private.php`) are excluded from git and Docker images.
- **Database password:** mounted via Docker secrets — see `.env.example` for variable reference.
- **CI:** the test vault is decrypted at runtime using `SYMFONY_DECRYPTION_SECRET` (GitHub Actions secret).