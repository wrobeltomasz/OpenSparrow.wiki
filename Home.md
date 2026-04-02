# Welcome to the OpenSparrow Wiki!

![Banner](https://github.com/user-attachments/assets/16150549-81c2-449d-ab04-eb914e2cdb0c)


**OpenSparrow** is a lightweight, modern, and self-hosted Open Source & Admin Panel. It is designed for speed, simplicity, and easy customization without the bloat of heavy front-end frameworks or code.

## Tech Stack

We strictly follow a "Vanilla" philosophy to keep the project incredibly fast and easy to maintain:
* **Backend:** PHP 8.2 (No heavy frameworks)
* **Frontend:** Vanilla JavaScript & CSS3 (No Bootstrap, Tailwind, or React)
* **Database:** PostgreSQL 14 or higher
* **Infrastructure:** Docker & Docker Compose (Alpine Linux based)

---

## Quick Start (Docker)

The easiest way to get OpenSparrow running is via Docker.

**1. Clone the repository:**
```bash
git clone [https://github.com/wrobeltomasz/open-sparrow.git](https://github.com/wrobeltomasz/open-sparrow.git)
cd open-sparrow
```
**2. Start the containers:**

```bash
docker-compose up -d
```
**3. Access the application:**

Open your browser and navigate to http://localhost:8080 (or the port you configured).

**Documentation**
_(Note: These pages will be added soon)_

* Installation Guide - Detailed setup instructions.

* Configuration - How to connect to your database and set up environments.

* Dashboard Widgets - How to configure your admin dashboard and statistics.

* Contributing - Want to help? Read our Vanilla coding guidelines!

Thank you for using and supporting OpenSparrow! If you find a bug or have a feature request, please use our Issue Tracker.