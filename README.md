# CharityHub

A fundraising platform for running charity campaigns: publish campaigns, take donations through Stripe or PayMob, schedule volunteers for shifts, publish impact reports, and issue donor certificates that can be verified by QR link.

Built with Laravel and Filament as a university software project.

## Features

- Campaign pages with progress tracking and a live progress bar (Livewire)
- Donations with Stripe Checkout and PayMob, plus recurring donation records
- Donor certificates as PDF (DomPDF) with a public verification link at `/certificates/verify/{token}`
- Volunteer registration, shifts and shift sign-ups
- Impact reports with photos and a map
- Admin panel (Filament v3) for campaigns, donations, users, volunteers, shifts and impact reports
- Role-based access: admin, donor, volunteer
- Email thank-you on donation, queued as a job
- Auth scaffolding from Laravel Breeze (register, login, email verification, password reset, profile)

## Tech

Laravel 12, PHP 8.2+, Filament v3, Livewire v3, MySQL, TailwindCSS + Vite, Stripe PHP SDK, DomPDF.

## Setup

Requirements: PHP 8.2+ with the usual Laravel extensions, Composer, Node 20+, MySQL.

```
composer install
cp .env.example .env
php artisan key:generate
```

Set the database and gateway values in `.env`:

- `DB_*` for MySQL (the example file assumes `charityhub`, user `root`)
- `STRIPE_KEY`, `STRIPE_SECRET`, `STRIPE_WEBHOOK_SECRET` for Stripe
- `PAYMOB_API_KEY`, `PAYMOB_INTEGRATION_ID`, `PAYMOB_IFRAME_ID` for PayMob
- `MAIL_*` for the thank-you emails

Payments are optional for local work: with no gateway keys set, PayMob returns a "not configured" error and the rest of the site works.

Then create the schema, seed demo data and build the front-end assets:

```
php artisan migrate:fresh --seed
php artisan storage:link
npm install
npm run build
```

The Filament admin assets are published by `composer install` (via `filament:upgrade`). If the admin panel loads without styling, run `php artisan filament:assets`.

## Run

```
php artisan serve
```

Open http://localhost:8000 .

| URL | What it is |
|---|---|
| `/` | redirects to the campaign list |
| `/campaigns` | public campaign listing |
| `/campaigns/{slug}` | campaign page with the donation form |
| `/admin` | Filament admin panel |
| `/certificates/verify/{token}` | donor certificate verification |

Emails and certificate generation run through the queue. For local development `QUEUE_CONNECTION=sync` runs them inline; otherwise start a worker:

```
php artisan queue:work --tries=3
```

## Seeded accounts

`php artisan db:seed` creates demo accounts, all with the password `password`:

| Role | Email |
|---|---|
| Admin | `admin@charityhub.com` |
| Donor | `ahmed@example.com` |
| Volunteer | `mariam@example.com` |

These are demo accounts for local use only. Change them before any real deployment.

## Tests

```
php artisan test
```

Feature tests cover the donation flow, recurring donations, certificate generation, volunteer scheduling, and the auth and profile flows.

## Project structure

```
app/Filament/       admin panel resources and pages
app/Services/       payment service and the Stripe and PayMob gateways
app/Listeners/      donation side effects: raised amount, transaction log, thank-you mail
app/Models/         campaigns, donations, volunteers, shifts, impact reports, certificates
database/migrations schema
database/seeders/   demo data
resources/views/    Blade templates
routes/web.php      public, auth and webhook routes
```
