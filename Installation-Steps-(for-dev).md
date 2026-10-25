## Requirements

| | |
|---|---|
| PHP | **8.4** or later, with the usual Laravel extensions (`mbstring`, `xml`, `curl`, `pdo_mysql`, `bcmath`, `intl`, `gd`, `fileinfo`) plus `zip`, `soap`, and `ldap` if you sign users in through an LDAP directory |
| Composer | 2.x |
| Node.js | 20 or later (front end built with Vite and React) |
| Database | MySQL 8 / MariaDB |
| Redis | recommended for cache, sessions and queues |

> [!TIP]
> `php artisan wem:diagnostics` checks the environment (PHP version, extensions, `APP_KEY`,
> writable folders, Redis, database, broadcasting) and tells you what is missing.

## Option 1 — Docker

```bash
git clone https://github.com/SMEWebify/WebErpMesv2.git
cd WebErpMesv2
docker compose up --build
```

Then open http://localhost:45060.

## Option 2 — Local install

### 1. Clone the repository

```bash
git clone https://github.com/SMEWebify/WebErpMesv2.git
cd WebErpMesv2
cp .env.example .env
```

### 2. Install the dependencies

```bash
composer install
npm install
```

### 3. Configure `.env`

Create an empty database, then set at least:

```ini
APP_URL=http://localhost:8000
DB_DATABASE=wem
DB_USERNAME=root
DB_PASSWORD=
```

Redis (`REDIS_HOST`…), mail (`MAIL_*`) and the optional modules (LDAP, AI, e-invoicing
platform…) are described in the comments of `.env.example`.

### 4. Generate the key, create the tables and the demo data

```bash
php artisan key:generate
php artisan migrate --seed
```

`--seed` creates the permissions, the **Admin** role, the methods reference data and an
administrator account:

- e-mail `contact@wem-project.org`
- password `password` — **change it** on any instance reachable from a network.

### 5. Run

```bash
npm run dev          # Vite dev server (keep it running)
php artisan serve    # http://localhost:8000
php artisan queue:work   # status updates, notifications, e-mails
```

Sign in, then follow the **Setting up your instance** guide (see [Home](Home)): company,
default VAT and unit, task workflow statuses, revenue target.

> [!WARNING]
> Without a **default VAT** and a **default unit**, no line can be added to a quote, order
> or purchase order.

## Tests

```bash
php artisan test     # PHPUnit (back end)
npm test             # Vitest (front end)
```

## Writing or updating a user guide

Guides live in `resources/guides/<slug>/` (`guide.md`, optional `guide.en.md`, screenshots
in `img/`) and are shown by the application in its **Guides** menu. Screenshots are taken
with the Playwright scenarios of `tools/training/scenarios/`, run against a **local**
instance, and `tools/training/export-wiki.mjs` publishes them to this wiki.
