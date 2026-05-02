# Placement Portal (DBMS project)

This is a simple **College Placement Management System** website that runs on **localhost** using **PHP + MySQL**.

## Folder structure

- `public/` – all website pages (put this into XAMPP `htdocs`)
- `app/` – DB config, DB connection, queries (`repo.php`)
- `database/` – optional `schema.sql` (demo only; you can ignore if you already have tables)

## Setup (XAMPP)

1. Install XAMPP and start **Apache** and **MySQL**
2. Copy this project into:
   - `C:\xampp\htdocs\dbms_project` (recommended)
3. Create `app/config.php`:
   - copy `app/config.sample.php` → `app/config.php`
   - set your DB name/user/password
4. If you want the provided demo DB:
   - import `database/schema.sql` in phpMyAdmin
5. Open in browser:
   - `http://localhost/dbms_project/public/`

## Connecting to *your existing* database

If your tables/columns already exist and differ from the demo schema:

- Edit **only** `app/repo.php`
  - update table names
  - update column names
  - keep the function names the same (pages call these functions)

## Demo login (only if you imported `schema.sql`)

- Student: `student@demo.com`
- Admin: `admin@demo.com`
- Company: `company@demo.com`
- Password: `Password@123`

