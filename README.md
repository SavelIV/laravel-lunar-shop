# Laravel-Lunar Shopping Cart

This is an example of e-commerce shopping cart built on Laravel using [Lunar Laravel E-Commerce](https://docs.lunarphp.com).

The working project is hosted on [Laravel-Lunar Shop](https://laravel-lunar.saviv.site).

# Requirements
>PHP >= 8.2
>
>MySQL 8.0+ / PostgreSQL 9.4+
>
>exif PHP extension (on most systems it will be installed by default)
>
>intl PHP extension (on most systems it will be installed by default)
>
>bcmath PHP extension (on most systems it will be installed by default)
>
>GD PHP extension (used for image manipulation)

# Installation
```bash
cp .env.example .env
```
>create database "demostore" and fill .env file with your database credentials
```bash
php artisan lunar:install
```
> run asked migrations
>
> input asked lunar admin credentials

```bash
php artisan db:seed
```
```bash
php artisan storage:link
```
```bash
php artisan serve
```

The project will be available to `http://127.0.0.1:8000` in your browser.

####  Log into Lunar panel:

Once the project is prepared, the Lunar panel will start and available to `http://127.0.0.1:8000/lunar`. 

