# Personal Finance Information System

A server-rendered PHP application for recording and reviewing personal income and expenses. Users can sign in, add transactions to meaningful categories, and keep a chronological overview of their financial activity. Administrators have a separate panel for managing user access and maintaining the category list.

## Features

### User dashboard

- Email and password login

- Session-based authentication and role-aware redirects

- Add income or expense transactions with a date, amount, type, and category

- Category options filtered according to the selected transaction type

- Personal transaction history ordered by date

- Account logout

### Admin panel

- View all registered users and their account status

- Activate or deactivate user accounts

- Add income and expense categories

- Delete categories

- Separate access control for administrator accounts

## Tech stack

- PHP

- MySQL or MariaDB

- PDO with prepared statements

- HTML and CSS

- PHP sessions for authentication

The project follows a simple MVC-like layout: request and database handlers live in `model/`, page templates live in `view/`, and public styles and images live in `public/`.

## Project structure

```
.
├── index.php                  # Login entry point
├── model/                     # Authentication and database handlers
│   ├── add_category.php
│   ├── add_transaction.php
│   ├── check_user.php
│   ├── delete_category.php
│   ├── logout.php
│   └── toggle_user_status.php
├── view/
│   ├── admin.php              # Administrator panel
│   ├── dashboard.php          # User dashboard and transaction history
│   └── register.php           # Registration form UI
├── public/
│   ├── css/                  # Page-specific stylesheets
│   └── pictures/             # Image assets
└── .gitignore
```

## Local setup

1. Clone the repository:

   ```bash
   git clone https://github.com/jelena-pavkovic/web-information-system.git
   cd web-information-system
   ```

1. Create a MySQL or MariaDB database and prepare the tables used by the application:
  - `korisnik`
  - `kategorija`
  - `transakcija`

1. Create a local `config.php` file in the project root. It must define a PDO connection in the `$pdo` variable. The file is intentionally ignored by Git because it contains local database credentials.

   A minimal example is:

   ```php
   <?php
   $pdo = new PDO(
       'mysql:host=localhost;dbname=your_database;charset=utf8mb4',
       'your_username',
       'your_password',
       [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]
   );
   ```

1. Run the application with Apache/XAMPP or PHP's built-in server:

   ```bash
   php -S localhost:8000
   ```

1. Open [http://localhost:8000](http://localhost:8000) in your browser.

## Current scope

This repository contains the login flow, authenticated dashboard, transaction entry, transaction listing, and administrator tools. The registration page is present as a form interface, but its server-side registration handler is not currently included in the repository.

Password hashing, CSRF protection, database migrations, and reporting or chart views would be sensible next steps for a production-ready version.
