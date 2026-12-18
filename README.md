# Beginner Laravel Artisan commands

Run these from the Laravel project folder. Use `php artisan list` to see the commands available in your installed Laravel version.

| Command | What it does |
| --- | --- |
| `php artisan serve` | Starts a local development server. |
| `php artisan route:list` | Shows routes, methods, and controllers. |
| `php artisan migrate:status` | Shows which migrations have run. |
| `php artisan migrate` | Runs pending migrations. Check your database first. |
| `php artisan db:show` | Shows an overview of the configured database. |
| `php artisan tinker` | Opens an interactive Laravel shell. Be careful with live data. |
| `php artisan config:clear` | Clears cached configuration after changing `.env`. |
| `php artisan test` | Runs your project's tests. |

For this repository, start with [SETUP.md](SETUP.md). It uses SQLite and a local log mailer. Then try `php artisan db:show` and `php artisan demo:count`.
