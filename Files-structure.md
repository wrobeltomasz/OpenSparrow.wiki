## Project File Structure
This page provides a detailed overview of the OpenSparrow directory tree and the purpose of each component. Following our "Vanilla" philosophy, the structure is kept flat and transparent.

## Root Directory
The root contains the main application entry points and environment configuration.

* index.php – The primary entry point. It initializes the Main Data Grid view.

* api.php – The core RESTful API controller. It handles all CRUD operations (List, Insert, Patch, Delete) and fetches data for the Dashboard and Calendar.

* login.php / logout.php – Handles user authentication, session management, and rate-limiting to prevent brute-force attacks.

* dashboard.php – View for the interactive dashboard and statistics widgets.

* calendar.php – Specialized view for date-based events tracking.

* create.php / edit.php – Dynamic forms for adding and modifying database records based on the JSON schema.

* 404.php – Custom "Not Found" error page.

* Dockerfile & docker-compose.yml – Containerization setup (PHP 8.2 FPM + Nginx + PostgreSQL 16).

* phpcs.xml – Configuration for PHP CodeSniffer to enforce PSR-12 coding standards.

## /admin – Admin Engine
This folder contains the "Management Layer" where you configure how OpenSparrow behaves without touching the PHP code. 
[Wiki admin page](https://github.com/wrobeltomasz/open-sparrow/wiki/Admin-Panel-Documentation)

* index.php – The Admin Panel UI.

* api.php – Dedicated API for administrative tasks (Schema editing, System Health, User Management).

* schema.js – Logic for the "No-Code" schema editor.

* health.js – Monitors server status, PHP version, and database connectivity.

* style.css – Specific styling for the administrative interface.

## /assets – Frontend Resources
Divided into logical subdirectories for the Vanilla JS and CSS3 implementation.

### /css
* styles.css – The main stylesheet containing CSS Variables (theming), Grid layouts, and core UI components.

* mobile.css – Media queries and specific overrides for responsive mobile views.

### /js
* app.js – The main JavaScript module that bootstraps the frontend logic.

* grid.js – A lightweight, dependency-free implementation of the Data Grid.

* pagination.js – Handles client-side and server-side paging logic.

* export_csv.js – Logic for generating and downloading CSV files directly from the browser.

## /includes – Backend Core
This directory is protected by .htaccess and contains sensitive logic and configuration.

* db.php – Database abstraction layer using native pg_connect functions.

* api_helpers.php – The "brain" of the application. Contains functions for schema parsing, foreign key mapping, and SQL query building.

* .htaccess – Security file that prevents direct browser access to the includes folder (denying access to JSON config files).

## /templates – Layout System
template.php – The Master Layout. It contains the <head>, global Navigation, and Footer. All other views are injected into this template to maintain a consistent UI/UX.

## /cron – Background Tasks
cron_notifications.php – A script designed to be executed via system CRON. It processes events and prepares system notifications for users.

## /tests – Automated Testing
e2e_test.py – End-to-End test suite written in Python using Selenium. It simulates real user interactions (logging in, creating records) within the Docker environment.

## .github/workflows – CI/CD Pipelines
Our automated quality gates:

* php-lint.yml – Runs PHPCS to ensure PSR-12 compliance.

* vanilla-check.yml – The Vanilla Guard. A custom script that scans the code for forbidden libraries (jQuery, Bootstrap, React, etc.) to ensure the project remains dependency-free.

* e2e-tests.yml – Automatically spins up the Docker environment and runs Selenium tests on every Push/PR.