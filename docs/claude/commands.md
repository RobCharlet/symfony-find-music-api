# Practical Command Cheat Sheet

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
symfony console nelmio:apidoc:dump --no-pretty > /dev/null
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

## Pre-commit check commands

Run these before staging a commit. Fix failures first.

- `composer validate --strict`
- `symfony console lint:yaml config/`
- `symfony console lint:container`
- `symfony console nelmio:apidoc:dump --no-pretty > /dev/null`
- `symfony php bin/phpunit`
- `./vendor/bin/php-cs-fixer fix`
- `vendor/bin/phpstan analyse --memory-limit 256M`