# KRA eTIMS Invoicing System (Laravel)

A Laravel invoicing application integrating with the **Kenya Revenue Authority (KRA) eTIMS API**
for electronic tax-compliance workflows — based on production experience building
real-time eTIMS integration serving 2,000+ users.

## Features

- Invoice creation with line items, tax calculation and PDF generation
- Real-time submission of invoices to the KRA eTIMS API
- Audit trail for every submission (request/response logging, status tracking)
- Role-based access control for finance and operations users
- MySQL reporting queries optimised for multiple internal user types

## Tech stack

- **Backend:** PHP 8, Laravel, REST API design
- **Database:** MySQL (normalised schema, indexed reporting queries)
- **Integration:** KRA eTIMS API (authentication, payload mapping, error handling, retries)

## How it works

1. A user creates an invoice in the Laravel application.
2. The invoice payload is mapped to the eTIMS schema and validated.
3. The system submits it to the KRA eTIMS API and stores the response.
4. Submission status and audit history are available for finance reporting.

## Setup

```bash
git clone https://github.com/rehmanalira/laravel-etims-invoicing.git
cd laravel-etims-invoicing
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

Configure your eTIMS credentials in `.env` before submitting invoices.

## Author

Muhammad Abdur Rehman — Full Stack Developer (PHP/Laravel/Vue.js/React.js/TypeScript)
[LinkedIn](https://www.linkedin.com/in/rehmanalira) · [GitHub](https://github.com/rehmanalira)
