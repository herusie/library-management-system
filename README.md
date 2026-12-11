# Library Management System

A small library system for one librarian desk: books, students, loans, returns and overdue tracking. Plain PHP and MySQL, no framework, no build step.

![PHP](https://img.shields.io/badge/PHP-8.x-777bb4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479a1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952b3?logo=bootstrap&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-2ea44f)

## What it does

- **Catalog** books with title, author, ISBN, category and total copies. Search and edit them. Upload a cover image.
- **Borrow**: type a student number, pick a book, set the due date. The due date follows the borrow date.
- **Return**: search open loans, mark a book returned, or extend it once by 7 days.
- **Overdue**: loans past their due date show as overdue. Overdue loans cannot be extended.
- **Dashboard**: counts for titles, students holding a book, books on loan and overdue; category totals, current borrowers and recent activity.
- **Students**: every loan hangs on a student number. A student page shows the full loan history.

## Library rules

These live at the top of `config.php`:

| Setting | Value |
| --- | --- |
| `MAX_ACTIVE_LOANS` | 3 books at a time |
| `LOAN_DAYS` | 7 days per loan, and per extension |
| `MAX_EXTENSIONS` | 1 |
| `DUE_SOON_DAYS` | 3 |
| `LIBRARY_NAME` | JRU Library |

## Requirements

- PHP 8.0 or newer with `mysqli` and `fileinfo`
- MySQL 5.7 / 8.0, or MariaDB 10.4+
- Apache, Nginx, or PHP's built-in server
- Optional: Composer and the AWS SDK, only if you store covers in S3

## Setup

1. **Create the database.** Import the schema:

   ```bash
   mysql -u root -p < database.sql
   ```

2. **Add a librarian account.** Passwords are stored as bcrypt hashes, so make one:

   ```bash
   php -r "echo password_hash('change-me', PASSWORD_DEFAULT), PHP_EOL;"
   ```

   ```sql
   INSERT INTO users (username, password_hash) VALUES ('librarian', '<paste the hash>');
   ```

3. **Set the connection.** `config.php` reads these environment variables, with local defaults:

   | Variable | Default |
   | --- | --- |
   | `DB_HOST` | `localhost` |
   | `DB_USER` | `root` |
   | `DB_PASS` | empty |
   | `DB_NAME` | `library` |

4. **Run it.**

   ```bash
   php -S 127.0.0.1:8000
   ```

   Then open `http://127.0.0.1:8000/index.php` and log in at `login.php`.

5. **Covers in S3 (optional).** Set `S3_BUCKET` and `S3_REGION`, install the AWS SDK with Composer, and give the server an IAM role with access to that bucket. Without `S3_BUCKET`, covers go to `uploads/`.

## Files

| File | Purpose |
| --- | --- |
| `index.php` | Public landing page |
| `login.php`, `logout.php` | Session login for librarians |
| `dashboard.php` | Counts, rules, borrowers, activity |
| `books.php`, `add_book.php`, `edit_book.php`, `delete_book.php`, `book_form.php` | Book catalog |
| `borrow.php` | Record a loan |
| `return.php` | Return or extend a loan |
| `student.php` | Loan history for one student |
| `lookup_student.php` | JSON used by the borrow page for live student search and the loan card |
| `upload.php` | Cover upload: local disk or S3 |
| `profile.php` | Change the librarian password |
| `header.php`, `footer.php` | Shared layout, sidebar and flash messages |
| `config.php` | Settings, database connection, session, helpers |
| `database.sql` | Tables: `users`, `students`, `books`, `borrowings` |

## Notes on safety

- Every query that takes input uses a prepared statement.
- Passwords use `password_hash()` and `password_verify()`. The session ID is regenerated on login.
- The session cookie is `HttpOnly` and `SameSite=Lax`.
- Output passes through `e()`, which calls `htmlspecialchars()`.
- Loans use a transaction, and the book row is read with `FOR UPDATE`, so two desks cannot lend the last copy twice.
- Cover uploads: 2 MB limit, real MIME check with `finfo`, JPG/PNG/WEBP only, random file name. S3 links are signed and expire in 15 minutes.

## Known limits

- One role only. Every account is a librarian.
- No CSRF tokens on forms. Add them before you expose this to the internet.
- No fines, no reservations, no barcode scanner.
- The tables are created by hand from `database.sql`. There are no migrations.

## Contributors

<table>
  <tr>
    <td align="center"><a href="https://github.com/herusie"><img src="https://github.com/herusie.png?size=80" width="64" alt="herusie"><br><sub><b>herusie</b><br>Jofel Dadiz</sub></a></td>
    <td align="center"><a href="https://github.com/AngelOsana"><img src="https://github.com/AngelOsana.png?size=80" width="64" alt="AngelOsana"><br><sub><b>AngelOsana</b><br>Angel Osana</sub></a></td>
    <td align="center"><a href="https://github.com/alexsandraduhac2002-lab"><img src="https://github.com/alexsandraduhac2002-lab.png?size=80" width="64" alt="alexsandraduhac2002-lab"><br><sub><b>alexsandraduhac2002-lab</b><br>Alexsandra Duhac</sub></a></td>
  </tr>
</table>
