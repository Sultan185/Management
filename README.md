# Asset Management Dashboard

An admin panel built with Laravel and Filament for tracking company assets, the categories they belong to, and the procedures carried out on them.

## Features

- **Assets**: register assets and organize them by category
- **Procedures**: log the procedures performed on each asset
- **Barcodes** generated for assets (milon/barcode)
- **Excel export** of table data (pxlrbt/filament-excel)
- **Roles and permissions** with Filament Shield
- **Multi-language admin panel** with a language switcher
- **User management**

## Tech stack

- PHP, Laravel, Laravel Sanctum
- Filament admin panel
- Filament Shield, Filament Excel, Filament Language Switch

## Getting started

```bash
git clone https://github.com/Sultan185/Management.git
cd Management
composer install
npm install
cp .env.example .env
php artisan key:generate
# set DB_* values in .env
php artisan migrate
php artisan make:filament-user
php artisan serve
```

Then open `/admin` and sign in.

---

Built by [Mohamed Ashraf Sultan](https://sultan185.github.io/pro)
