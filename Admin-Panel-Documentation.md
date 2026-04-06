OpenSparrow Administration Panel allows you to configure your frontend application, manage database connections, and build dynamic dashboards without writing a single line of code.

## 1. Technical Requirements & Database Structure
Before configuring the OpenSparrow, ensure your PostgreSQL database meets these core requirements for the system to function correctly:

* Primary Keys (Mandatory): Every table must have a primary key column named id (typically defined as SERIAL or BIGSERIAL). The OpenSparrow relies on this exact column name to edit, delete, and view specific records.

* Foreign Keys (Relationships): To link tables (e.g., assigning a Contact to a Company), use standard PostgreSQL foreign keys. The UI will automatically detect them. The recommended naming convention is table_name_id (e.g., company_id).

* ENUM Types: Custom PostgreSQL ENUM types are fully supported. The OpenSparrow will automatically detect them and render them as dropdown <select> menus in the frontend forms.

* Boolean Types: Boolean columns (true/false) will automatically render as switch toggles in edit forms and dropdown filters in the data grids.

## 2. Schema & Grid Configuration
The Schema tab is the core of your OpenSparrow. It maps directly to your database tables and defines how they are displayed in the frontend Grid.

* Sync DB Tables: Click this button to automatically fetch all tables and columns from your connected database.

* Smart Type Mapping: When syncing columns, the system automatically reads native PostgreSQL data types (e.g., int4, varchar, boolean) and maps them to clean frontend types (Text, Number, Date, Boolean, Enum). You can manually adjust these using the provided dropdown lists.

* Remove Tables: You can safely remove a table from your JSON configuration using the red "Delete Table" button without dropping the actual table from the PostgreSQL database.

* Foreign Keys Search & Display: You can assign multiple display columns to a foreign key (e.g., first_name, last_name). In the frontend grid, these render as advanced searchable input fields, making it easy to find relations among thousands of records.

* Visibility & Ordering: Toggle which columns are visible in the grid and use Up/Down arrows to reorder them.

* Validation Rules (RegExp): You can enforce strict data formats using Regular Expressions. If the user input fails to match the pattern, your custom error message is displayed. 
Useful examples:
> * Email Address: ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+.[a-zA-Z]{2,}$
> * Phone Number (9 to 15 digits, optional +): ^+?[0-9]{9,15}$
> * Postal Code (XX-XXX): ^[0-9]{2}-[0-9]{3}$
> * Website URL (http/https): ^https?://.*$
> * Username (3-16 chars, letters, numbers, underscores): ^[a-zA-Z0-9_]{3,16}$
> * Price / Decimal (optional up to 2 decimal places): ^d+(.d{1,2})?$
> * Date (YYYY-MM-DD): ^d{4}-d{2}-d{2}$
> * Time (24-hour format HH:MM): ^([01]d|2[0-3]):[0-5]d$
> * Strong Password (min 8 chars, 1 uppercase, 1 lowercase, 1 number): ^(?=.*[a-z])(?=.*[A-Z])(?=.*d).{8,}$
> * IPv4 Address: ^(?:[0-9]{1,3}.){3}[0-9]{1,3}$

* Configuring Subtables (One-to-Many Relationships)
* The + Add Subtable feature allows you to display related child records directly within the parent record's detail view (e.g., viewing all "Invoices" under a specific "Client" profile).

* Click + Add Subtable in the Schema editor of your parent table.

* Target Table: The child table you want to display (e.g., invoices).

* Foreign Key Column: The column in the child table that references the parent table's id (e.g., client_id).

## 3. Dashboard Builder
The Dashboard tab allows you to create dynamic analytical views using data from your database.

* Global Settings: Define the main layout grid (using CSS properties like repeat(auto-fit, minmax(300px, 1fr))).

* Stat Cards: Simple metric widgets displaying the total row count of a selected table.

* KPI Cards: Small widgets to display single aggregate numbers based on specific columns (Count, Sum, Average).

* Bar Charts: Visual widgets grouping data by X-Axis and aggregating on Y-Axis.

* Data Lists: Top-N lists displaying recent or specific records directly on the dashboard.

* Advanced Filtering (WHERE Clause)
* You can apply custom SQL filtering to any dashboard widget to restrict the data it processes. Simply enter a valid PostgreSQL condition in the WHERE Clause field.

* Do not include the word "WHERE". Just write the condition.

* Examples: status = 'pending' or price > 100 AND is_active = true.

* Use single quotes for strings (e.g., role = 'admin').

* This allows you to create specific widgets like "Total Pending Orders" or "Top Customers from the UK".

## 4. Calendar Module
The Calendar tab connects date-based columns from your database directly to a visual calendar interface.

* Data Sources: You can overlay multiple tables on a single calendar. Select the source table, the target Date column, and the Title column.

* Color Coding: Assign different colors to different data sources to easily distinguish events.

* Row Data Context: The entire database row is passed to the calendar event, allowing for complex click interactions or dynamic modals.

## 5. Workflows Builder
The Workflows tab enables you to construct multi-step wizards, guiding users through complex data entry processes across multiple related tables.

* Global Settings: Click on the root "workflows.json" item to set the main menu name and menu icon for the frontend.

* Workflow Details: Each workflow requires a Title, a Short Description, and an Icon to be beautifully displayed as a premium card in the frontend grid.

* Steps Setup: Add sequential steps and select a Target Table for each form. You can also provide a dedicated description for each individual step.

* Relational Linking (Foreign Keys): Link child records to parent records effortlessly. Select the Foreign Key column in the current step and map it to a previously completed step ID to automatically establish relationships.

* Multiple Records: Use the "Allow adding multiple records" toggle to let users submit multiple entries in a single step (e.g., adding multiple employees to a company) before proceeding to the next stage.

## 6. Users Management
The Users tab is dedicated to managing access to the frontend OpenSparrow interface.

* Create Users: Add new frontend user accounts by providing a username and a secure password (which is heavily hashed in the database).

* Active Status Toggle: You can instantly revoke or restore a user's login access by toggling their "Active / Inactive" status, without permanently deleting their historical records from the database.

## 7. Database & Security
Manage your core connection and authentication settings.

* Database Configuration: Update your PostgreSQL host, port, database name, username, and password. Changes applied here overwrite the environment configurations instantly.

* Security: Change the master password used to access this Sparrow Admin Panel. Ensure you use a strong password to protect your configuration environment.

## 8. System Health & Backups
Ensure your system is running smoothly and data is safe.

* Initialize System Tables: Found in the Health tab, this critical feature builds the base app.users, app.users_log, and app.users_notifications tables. It must be executed on a fresh installation.

* System Diagnostics: Performs live checks on your PHP version, ZIP extensions, directory write permissions, and database connectivity.

* Export / Import Config: Use the top navigation buttons to download (Export) or upload (Import) a ZIP archive containing all your JSON settings. This is highly recommended for creating backups or migrating your setup to a production server.