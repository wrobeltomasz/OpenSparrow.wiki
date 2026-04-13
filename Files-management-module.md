OpenSparrow features a highly secure, centralized, and lightweight file management system. True to our core philosophy, this module delivers enterprise-grade capabilities—like polymorphic relations, tagging, and advanced security—using **zero external frontend or backend frameworks**. No heavy libraries, just pure PHP 8.x and Vanilla JavaScript.

## Key Features

* **Universal Attachments (Polymorphic Relations):** Attach files to any record in the system. Whether it's a Client, an Invoice, or a Task, files can be seamlessly linked using `related_table` and `related_id`.
* **Smart Tagging System:** Organize files effortlessly. Uploaded files can be tagged (e.g., `Invoice`, `Contract`, `Report`) using native PostgreSQL array types, allowing for lightning-fast filtering and searching.
* **Vanilla JS Uploads:** A fast, asynchronous upload experience built entirely with native browser APIs (`fetch` and `FormData`). No Dropzone.js or jQuery required.
* **Auto-Thumbnails:** Built-in thumbnail generation for images using the PHP GD library to save bandwidth and improve UI responsiveness.
* **Advanced Search & Filtering:** Instantly filter files by type (PDF, Image, Spreadsheet), search by name, or filter by custom tags.

## Security Architecture

Security is built into the foundation of the Files Module. We handle user uploads with extreme caution to prevent common web vulnerabilities:

* **Path Traversal Prevention:** All physical file requests are verified using strict `realpath()` checks to ensure files never escape the designated `/storage` directory.
* **MIME-Sniffing Protection:** Every file served is accompanied by `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, and strict `Content-Security-Policy` headers to prevent malicious execution in legacy browsers.
* **Safe Filenames (RFC 5987):** Original filenames are safely encoded to support UTF-8 characters and aggressively stripped of potentially dangerous carriage return sequences (`\r`, `\n`) to prevent HTTP Header Injection.
* **XSS Mitigation:** Files capable of carrying malicious payloads (like `SVG` images) are automatically forced to download (`application/octet-stream`) rather than rendering inline.
* **Access Control:** Files are shielded by the proxy script (`file_download.php`). Physical storage directories are completely blocked from direct public web access.

## 🛠 Technical Implementation

### Database Structure
All file metadata is stored in the `app.files` table. The physical files are stored safely on the disk, keeping your database lightweight.

* **`uuid`**: A securely generated unique identifier for public referencing (hides incremental IDs).
* **`storage_path`**: The physical location on the server (e.g., `storage/files/uuid.pdf`).
* **`related_table` & `related_id`**: Links the file to specific records in other tables.
* **`tags`**: A `TEXT[]` array column allowing multiple categorization tags per file.

### Frontend Integration (`files.php` & `edit.php`)
The frontend uses standard HTML5 inputs and asynchronous JavaScript. 
When attaching a file to a record via the inline uploader, the JS automatically injects the context (`related_table` and `related_id`) into the `FormData` payload, ensuring the file is immediately linked to the active record upon a successful `POST` request to `api_files.php`.

### API Endpoints
The module exposes a clean, JSON-based API (`api_files.php`) for all interactions:
* `?action=upload`: Handles multipart form data, validates extensions/sizes, and writes to disk.
* `?action=list`: Returns a paginated, searchable list of files.
* `?action=delete`: Performs a safe "soft delete" of the file record.

## Configuration

To adjust the file module settings (such as maximum upload size or allowed storage paths), simply edit the `includes/files.json` configuration file, or use the built-in UI within the Admin Panel.

```json
{
  "max_file_size_mb": 20,
  "allowed_extensions": ["pdf", "jpg", "png", "doc", "docx", "xls", "xlsx", "zip"],
  "storage_path": "storage/files"
}
```