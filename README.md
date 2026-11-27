# Laravel Login with GitHub

A Laravel application that lets users sign in with their GitHub account through OAuth, using Laravel Socialite alongside the standard Laravel Breeze email and password login.

## Features

- "Sign in with GitHub" via Laravel Socialite (OAuth redirect and callback)
- Creates the user on first login or updates the existing user, matched by GitHub ID
- GitHub token stored on the user record for later API calls
- Standard Breeze authentication kept alongside: register, login, password reset, email verification
- Protected dashboard for signed-in users

## Tech stack

PHP, Laravel 8, Laravel Socialite, Laravel Breeze, Blade, Tailwind CSS, Alpine.js, MySQL

## Getting started

```bash
git clone https://github.com/shoaibleghari123/laravel-login-with-github.git
cd laravel-login-with-github
composer install
cp .env.example .env
php artisan key:generate
# set your database credentials in .env, then:
php artisan migrate
npm install && npm run dev
php artisan serve
```

Create a GitHub OAuth app (GitHub → Settings → Developer settings → OAuth Apps) and add its keys to `.env`:

```env
GITHUB_CLIENT_ID=your-client-id
GITHUB_CLIENT_SECRET=your-client-secret
```

Set the app's callback URL to `http://your-app-url/auth/callback`, and update the `redirect` value in `config/services.php` to match.

## Author

**Muhammad Shoaib Ahmad**, Senior Software Engineer
[LinkedIn](https://www.linkedin.com/in/mshoaibahmad) · [GitHub](https://github.com/shoaibleghari123)
