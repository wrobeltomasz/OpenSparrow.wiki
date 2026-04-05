# Installation Guide

OpenSparrow can be installed in two ways: using **Docker** (recommended for speed and consistency) or **Manual Setup** on a standard PHP/PostgreSQL server.

---

## Option 1: Docker (Recommended)
This method is the fastest and ensures that your environment matches the project requirements perfectly.

### Prerequisites
* [Docker](https://docs.docker.com/get-docker/)
* [Docker Compose](https://docs.docker.com/compose/install/)

### Setup Steps
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/wrobeltomasz/open-sparrow.git](https://github.com/wrobeltomasz/open-sparrow.git)
   cd open-sparrow

Launch the environment:

Bash
docker-compose up -d
Access the app:
Open your browser and go to http://localhost:8080.

The Docker setup automatically configures the PHP 8.2-FPM container, Nginx server, and a PostgreSQL 16 database.

## Option 2: Manual Installation (Standard Server)
Use this method if you are deploying to a traditional VPS or shared hosting that supports PostgreSQL.

Prerequisites
PHP: version 8.2 or higher.

PHP Extensions: php-pgsql, php-pdo_pgsql, php-json.

Database: PostgreSQL 14 or higher.

Web Server: Nginx or Apache.

Setup Steps
Copy Files:
Upload all project files to your web server's root directory (e.g., /var/www/html).

Database Setup:

Create a new PostgreSQL database (e.g., opensparrow_db).

Import the initial schema (if provided in /sql folder) or ensure the user has permissions to create tables.

Configuration:

Navigate to includes/db.php.

Update the connection string with your database credentials:

PHP
$host = "your_host";
$port = "5432";
$dbname = "opensparrow_db";
$user = "your_user";
$password = "your_password";
Permissions:
Ensure the includes/ folder is writable by the web server (to allow the Admin Panel to update schema.json).

Default Login
Once installed, use the following credentials to access the panel:

Username: admin
Password: admin (Please change this immediately after your first login!)

Troubleshooting
Database Connection Error: Verify that your PostgreSQL service is running and that the credentials in db.php (Manual) or .env (Docker) are correct.
Permission Denied: If the UI doesn't save changes, check if the server has write access to includes/schema.json.

