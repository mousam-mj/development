# Billing & Inventory Management System

Laravel 12 + Vue.js 3 + Vite

## Project Structure

```
project/
│
├── app/
├── bootstrap/
├── config/
├── database/
├── public/
│
├── resources/
│   ├── views/
│   ├── css/
│   └── js/
│       ├── app.js
│       ├── bootstrap.js
│       ├── components/
│       │     └── ExampleComponent.vue
│       └── pages/
│             └── Home.vue
│
├── routes/
│   ├── web.php
│   └── api.php
│
├── storage/
├── tests/
└── vite.config.js
```

## Installation

1. Install dependencies:
```bash
composer install
npm install
```

2. Copy environment file:
```bash
cp .env.example .env
php artisan key:generate
```

3. Configure database in `.env`

4. Run migrations:
```bash
php artisan migrate
```

5. Build assets:
```bash
npm run build
# OR for development:
npm run dev
```

## Development

Start Laravel server:
```bash
php artisan serve
```

Start Vite dev server (in another terminal):
```bash
npm run dev
```

## Features

- ✅ Laravel 12
- ✅ Vue.js 3 with Composition API
- ✅ Vue Router
- ✅ Vite for asset bundling
- ✅ Tailwind CSS
- ✅ API Routes
- ✅ Database Migrations
- ✅ Controllers

## API Endpoints

- `POST /api/login` - Login
- `POST /api/logout` - Logout
- `GET /api/dashboard/stats` - Dashboard statistics
- `GET /api/items` - List items
- `POST /api/items` - Create item
- `GET /api/customers` - List customers
- `POST /api/customers` - Create customer
- `GET /api/bills` - List bills
- `POST /api/bills` - Create bill
# development
