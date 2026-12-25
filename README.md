# SIPELITA Backend

REST API for a Kementerian Lingkungan Hidup (Indonesia) system where provincial and regency environment offices submit environmental performance reports, and the ministry data center reviews, scores, and ranks them.

**My role:** backend developer
**Frontend:** [sipelita-frontend](https://github.com/Nazirii/sipelita-frontend)

## Problem

Each regional office submits several documents and data tables every year. The ministry has to check them, score them through several stages, and keep track of which office passed which stage.

## Features

- Registration with an office code, activated by an administrator
- Four roles: admin, data center (`pusdatin`), province, and regency/city
- Upload of PDF documents, data tables, and environmental quality indices
- Document review with approve or reject and notes
- Excel score import and generated Excel templates
- Stage order and deadlines enforced by the API
- Activity log and yearly ranking

## Architecture

```mermaid
flowchart LR
  U[Admin, Pusdatin, regional office] --> FE[Next.js frontend]
  FE -->|REST, bearer token| API[Laravel API]
  API --> MW[Middleware] --> C[Controllers] --> S[Services]
  S --> DB[(Database)]
  C --> FS[(File storage)]
```

Scoring stages, data model, and design notes: [docs/architecture.md](docs/architecture.md)

## Tech stack

| Tool | Use |
|---|---|
| PHP 8.2+, Laravel 12 | API |
| Laravel Sanctum | Token authentication |
| spatie/simple-excel, PhpSpreadsheet | Excel import and template generation |

## Run locally

Requires PHP 8.2+ with `pdo_sqlite`, `zip`, `gd`, `mbstring`, `dom`, and Composer.

```bash
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate --seed
php artisan db:seed --class=SimpleTestingDataSeeder   # demo accounts, local use only
php artisan serve
```

The API runs at `http://localhost:8000/api`. Demo accounts and their passwords are defined in `database/seeders/SimpleTestingDataSeeder.php`.

## Project structure

```
app/Http/Controllers   Admin, Auth, Dinas, Pusdatin
app/Http/Middleware    role, document state, stage order, deadline
app/Services           scoring, parsing, validation, ranking
database/              migrations and seeders
routes/api.php         API routes
```

## Limitations

- No automated tests for the scoring logic yet.
- Excel files are parsed during the upload request, not in a background queue.
- Deadline auto-finalization is not complete.
