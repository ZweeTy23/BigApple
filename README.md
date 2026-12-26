# BigApple

Online menu and operations system for a food business with several branches. Built with Laravel 13, Livewire 4 and PHP 8.3.

## Features

**Customers**
- Public menu with product modal and options
- Shopping cart with live counter
- Guided "build your own pasta" wizard

**Admin panel** (`/admin`, login required)
- Dashboard
- Products and orders management
- Operations: cash shifts, expenses, supplies, employees and attendance
- Roles per user and per branch (general admin and local branch managers)

## Data model

Categories, products and product options, branches, orders and order items, cash shifts, expenses, supplies, employees and attendance records. Schema lives in `database/migrations`.

## Stack

| Layer | Technology |
|---|---|
| Backend | Laravel 13, PHP 8.3 |
| UI | Livewire 4, Blade |
| Database | Configurable through `.env` |

## Run locally

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
npm install && npm run dev
php artisan serve
```

Then open `http://127.0.0.1:8000`. The admin login is at `/admin/login`.

## Test

```bash
php artisan test
```