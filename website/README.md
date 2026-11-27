# ST. MICHAEL SENIOR SECONDARY SCHOOL NAAMA-MITYANA

A static school website with direct phone and email contact links.

## Public website

Open `index.html` in a browser or host the project folder on any static web server. The public website uses HTML, CSS and browser-side JavaScript only; it has no visitor message form, file upload control or server-side submission endpoint.

## Optional legacy administrator dashboard

The private dashboard can still view enquiries stored before the public form was removed. It requires PHP and MySQL:

1. Copy this project folder into `C:\xampp\htdocs\` and start Apache and MySQL from the XAMPP Control Panel.
2. In phpMyAdmin, import `database/schema.sql`.
3. Configure the PHP environment variables listed below, then restart Apache.
4. Open `http://localhost/website/admin/login.php` (replace `website` with the folder name you used).

### Server configuration

Set these variables in the environment used by Apache for the administrator dashboard, then restart Apache:

| Variable | Local development default / requirement |
| --- | --- |
| `DB_HOST` | `127.0.0.1` |
| `DB_NAME` | `stmichael_school` |
| `DB_USER` | `root` |
| `DB_PASSWORD` | Your MySQL password (blank only if the local XAMPP root account has no password) |
| `ADMIN_USERNAME` | A new administrator username |
| `ADMIN_PASSWORD_HASH` | A hash generated with PHP `password_hash()` |

Generate a password hash from a terminal with PHP installed:

```text
php -r "echo password_hash('replace-this-with-a-unique-password', PASSWORD_DEFAULT), PHP_EOL;"
```

Set `ADMIN_PASSWORD_HASH` to the generated output, not to the plain-text password. Use a unique password and protect access to the server environment. Do not deploy with an unprotected database account.

## Updating school information

- Replace the photographs in `images/` with school-approved images, keeping the filenames or updating their references in `index.html`.
- The school crest is `images/logo.png`; update its references in `index.html` and the admin pages if it changes.
- Edit the school introduction, approved news, confirmed facilities, contacts and official social links in `index.html`.
- Keep the phone and email links in the contact section and footer in sync when official details change.
- The private administrator dashboard and legacy enquiry database are in `admin/` and `database/`; the public site does not submit new enquiries.

School history, leadership, achievements, admissions dates and individual facilities remain placeholders until verified by the school. The proposed vision and mission statements need school approval. The administrator area currently provides secure sign-in and enquiry viewing; it does not yet provide a content editor or photo-upload interface.
