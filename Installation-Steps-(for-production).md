Production checklist for a ΣEM instance. Start from a working install (see
[Installation (development)](Installation-Steps-(for-dev)) for the requirements).

## 1. Environment

```ini
APP_ENV=production
APP_DEBUG=false
APP_URL=https://erp.example.com
QUEUE_CONNECTION=redis      # or database
```

Configure the mail server (`MAIL_*`, or later from **Your company › Email settings**) before
creating users: new accounts must verify their e-mail address.

## 2. Install

```bash
composer install --no-dev --optimize-autoloader
npm ci && npm run build
php artisan key:generate          # first install only
php artisan migrate --force
php artisan db:seed --class=PermissionTableSeeder    # first install only
php artisan db:seed --class=CreateAdminUserSeeder    # first install only
php artisan storage:link
```

`CreateAdminUserSeeder` creates `contact@wem-project.org` / `password`: **change the e-mail
and the password immediately.**

## 3. Caches

```bash
php artisan config:cache
php artisan view:cache
```

> [!CAUTION]
> **Never run `php artisan route:cache`**, nor `php artisan optimize` (which caches the
> routes too). Localised routes (`/fr/…`, `/en/…`) are resolved at runtime: a route cache
> freezes them on a single language and every other URL returns a 404.
> If it happened, run `php artisan route:clear`.

## 4. Queue worker

Status updates, notifications and e-mails go through the queue: a worker must run
permanently.

**Linux (Supervisor)** — `/etc/supervisor/conf.d/wem-worker.conf`:

```ini
[program:wem-worker]
command=php /var/www/html/artisan queue:work --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
numprocs=2
```

**Windows**: run the same command as a service (for example with NSSM).

Check regularly that `php artisan queue:failed` is empty: a failed job is a feature that
silently stopped working.

## 5. Scheduler

Backups, e-invoicing synchronisation, GDPR purge and automatic e-mail reports are scheduled
tasks. Run the scheduler every minute:

**Linux (cron)**:

```
* * * * * php /var/www/html/artisan schedule:run >> /dev/null 2>&1
```

**Windows**: a Task Scheduler task running `php artisan schedule:run` every minute.

## 6. Backups

Backups use `spatie/laravel-backup` (database + `storage/app`), scheduled every night once the
scheduler runs. Set `BACKUP_NOTIFICATION_EMAIL` to be alerted when the last backup is too old.

```bash
php artisan backup:run      # immediate backup
php artisan backup:list     # list the backups
```

> [!IMPORTANT]
> Test a restore at least once on a copy: a backup that was never restored is not a backup.

## 7. Updating an instance

```bash
php artisan down
php artisan backup:run
git pull
composer install --no-dev --optimize-autoloader
npm ci && npm run build
php artisan migrate --pretend     # read the SQL first
php artisan migrate --force
php artisan optimize:clear
php artisan config:cache
php artisan view:cache
php artisan queue:restart         # workers reload the new code
php artisan up
```

Read the release notes before updating: some releases need a one-off command after the
migration. Upgrading from 2.x to **3.0** (AdminLTE 4): see
[docs/upgrade-3.0.md](https://github.com/SMEWebify/WebErpMesv2/blob/WEM-2.0/docs/upgrade-3.0.md).

## Monitoring

`php artisan wem:diagnostics` checks the environment. Laravel Pulse (`/pulse`) shows slow
requests, queues and exceptions.
