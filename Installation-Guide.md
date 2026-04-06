OpenSparrow can be installed in two ways: using **Docker** (recommended for speed and consistency) or **Manual Setup** on a standard PHP/PostgreSQL server.

---

## Option 1: Docker (Recommended)
This method is the fastest and ensures that your environment matches the project requirements perfectly.

### Prerequisites
* [Docker](https://docs.docker.com/get-docker/)
* [Docker Compose](https://docs.docker.com/compose/install/)

### Setup Steps
1. **Clone the repository:**
git clone https://github.com/wrobeltomasz/open-sparrow.git
cd open-sparrow

2. **Launch the environment:**
docker-compose up -d

3. **Access the app:**
Open your browser and go to `http://localhost:8080`.

*The Docker setup automatically configures the PHP 8.2-FPM container, Nginx server, and a PostgreSQL 16 database.*

**Note for Linux users**
If you get a permission denied error while running docker compose, ensure you have sudo privileges or that your user is added to the docker group.

`sudo docker compose up -d --build`

---

## Option 2: Manual Installation (Standard Server)
Use this method if you are deploying to a traditional VPS or shared hosting that supports PostgreSQL.

### Prerequisites
* **PHP:** version 8.2 or higher.
* **PHP Extensions:** `php-pgsql`, `php-pdo_pgsql`, `php-json`.
* **Database:** PostgreSQL 14 or higher.
* **Web Server:** Nginx or Apache.

### Setup Steps
1. **Copy Files:**
Upload all project files to your web server's root directory (e.g., `/var/www/html`).

2. **Database Setup:**
* Create a new PostgreSQL database (e.g., `opensparrow_db`).
* Ensure your database user has permissions to create and modify tables.

3. **Configuration:**
* Navigate to `includes/db.php`.
* Update the connection variables with your database credentials:
  ```
  $host = "your_host";
  $port = "5432";
  $dbname = "opensparrow_db";
  $user = "your_user";
  $password = "your_password";
  ```

4. **Permissions:**
Ensure the `includes/` folder is writable by the web server to allow the Admin Panel to update configuration files like `schema.json`.

---

## Default Login
Once installed, use the following credentials to access the panel:
* **Username:** `admin`
* **Password:** `admin` 

**CRITICAL:** Please change the default password immediately after your first successful login!

---

## Troubleshooting
* **Database Connection Error:** Verify that your PostgreSQL service is running and that the credentials in `db.php` (Manual) or the environment variables (Docker) are correct.
* **Permission Denied:** If the UI doesn't save changes in the Admin Panel, check if the server has write access to the `includes/` directory and `includes/schema.json` file.
* **Blank Page:** Check your PHP error logs. Ensure that all required extensions (`php-pgsql`) are installed and enable