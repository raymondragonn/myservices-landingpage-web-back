# BackPageMyServices

Small PHP back end for the [PageMyServices](https://github.com/raymondragonn/PageMyServices) landing page. It receives the "book a call" form as JSON and emails the lead details with PHPMailer over SMTP.

**Category:** Personal · Freelance services landing page (back end)
**Status:** Completed
**Stack:** PHP · PHPMailer 6 · Composer

## Features

- Single `POST` endpoint (`index.php`) that accepts JSON and returns a JSON status.
- Validates the required fields: `name`, `email`, `findus`, `budget`, `goalWeb`; optional `actualWeb` and `anyelse`.
- Builds an HTML email with the lead details (escaped with `htmlspecialchars`) and sends it through SMTP with PHPMailer.
- CORS headers so the Angular front end can call it from another origin.

## Getting started

Requirements: PHP 7.4+ and Composer, served by Apache/Nginx or `php -S`.

```bash
composer install
php -S localhost:8000
```

Set the environment variables `SMTP_USER` (Gmail address, also the recipient) and `SMTP_PASS` (Gmail app password), e.g. `SMTP_USER=... SMTP_PASS=... php -S localhost:8000` or `SetEnv` in Apache, then point the front end's `apiLocal` to this endpoint.

```bash
curl -X POST http://localhost:8000/index.php \
  -H "Content-Type: application/json" \
  -d '{"name":"Test","email":"test@example.com","findus":"Web","budget":"1000","goalWeb":"New site"}'
```

## Project structure

```
index.php               # entry point: POST only, JSON in/out
servicesController.php  # validates the request
servicesModel.php       # builds and sends the email with PHPMailer
vendor/                 # Composer dependencies
```
