# Flour To Pastry: going live plan

Dec 18, 2026 · @Racer007

## Where the project stands

The live site is static HTML and connects to no database; the MySQL version exists only as PHP files that were in `Flour_To_Pastry.zip`.

- **Pages:** 9 HTML pages (Home, Menu, Orders, Registration, Profile, Details, About, Services, Contacts) styled with Bootstrap and one CSS file per page.
- **Database:** `flour_to_pastry.sql`, a MariaDB dump with tables `admin`, `cakeinfo`, `type2cake`, `type3cake`, `userdata` and `loginstatus`.
- **PHP version:** `Connect.php`, `Menu.php`, `Login.php`, `LoginSql.php`, `Registration.php`, `RegSql.php`, `Logout.php` and more. It targets XAMPP (`localhost`, user `root`, no password).
- **Broken today:** `Registration.html` posts to a `Connect.php` that is not in the main folder, and `Orders.html` posts nowhere.
- **Menu photos:** Strawberry and Chocolate have real photos; the other 7 cakes show a placeholder until real photos exist.

## Hosting options

Recommended: option 1, PHP + MySQL on shared hosting, because most of the code already exists and only needs fixing.

| Option | Where it runs | Cost | Effort | Main trade-off |
| --- | --- | --- | --- | --- |
| 1. PHP + MySQL on a PHP host | InfinityFree (free) or shared hosting such as Hostinger or Namecheap | Free, or about $2–4 a month | Low: reuse the PHP files | Free hosts are slow and limited |
| 2. Static site + database service | GitHub Pages, Netlify or Vercel + Supabase or Firebase | Free | Medium: rewrite data code in JavaScript | Moves off MySQL; access rules must be set correctly |
| 3. Own backend + hosted MySQL | Node/Express or PHP on Render or Railway + MySQL on Railway or Aiven | Free tiers, then paid | High | Free plans sleep when idle or keep shrinking |

With option 1, going live means importing the SQL in the host’s phpMyAdmin, uploading the files and changing the four connection lines in `Connect.php`. XAMPP runs the same setup on your PC for testing.

## Database changes for dynamic data

One `cakes` table drives the whole menu, so adding a cake in the database adds it to the site with its photo.

| Table | Columns | Replaces | Used by |
| --- | --- | --- | --- |
| `cakes` | `id`, `name`, `category` (Cakes, Wedding Cake, Pastries), `price`, `details`, `image` | `cakeinfo`, `type2cake`, `type3cake` | `Menu.php`: one loop builds every section |
| `orders` | `id`, `user_id`, `cake_id`, `quantity`, `delivery_date`, `address`, `status`, `created_at` | Nothing: orders are not saved today | `Orders.php` |
| `users` | `id`, `name`, `email`, `phone`, `password_hash` | `userdata` | Registration and login |
| `admin` | `id`, `name`, `password_hash` | `admin` (plain-text password) | Admin page |

`loginstatus` can be dropped: PHP sessions already track who is logged in.

An **admin page** lets the shop add, edit and delete cakes and upload their photos to `images/`. The “Add new” button on the About page can open it.

## Security fixes before going live

The current PHP code can be broken into from the login form, so these fixes come before any upload.

- **Prepared statements:** use `mysqli_prepare` everywhere instead of putting form input straight into SQL (stops SQL injection).
- **Hashed passwords:** store `password_hash()` output and check with `password_verify()`; no plain-text passwords.
- **Clean SQL dump:** replace the real emails, phone numbers and admin password in `flour_to_pastry.sql` with fake test data before importing or pushing to GitHub.
- **Secrets out of git:** keep live database credentials in a config file listed in `.gitignore`.
- **HTTPS:** turn on the host’s free certificate.
- **Code bugs to fix:**
  - `RegSql.php` inserts into a `lastName` column that does not exist and uses unset variables.
  - `LoginSql.php` queries a `Name` column that `loginstatus` lacks, and its UPDATE is missing an `AND`.
  - The menu links to `Regostration.php` (typo) and to a `Details.php` that does not exist.
  - `Logout.php` is empty.

## Rollout steps

Eight steps take the site from the static pages to a live, database-driven shop.

- [ ] Restore the PHP files from the zip into the project and remove the duplicate `.html` pages
- [ ] Install XAMPP, import a cleaned `flour_to_pastry.sql` and confirm the site runs on `localhost`
- [ ] Create the `cakes`, `orders` and `users` tables and move the existing cake rows into `cakes`
- [ ] Rewrite `Menu.php` to build the menu from `cakes`, including each cake’s image
- [ ] Fix registration, login and logout with prepared statements and hashed passwords
- [ ] Make `Orders.php` save orders, and build the admin page for cakes and photos
- [ ] Pick a host, import the database, upload the files and update `Connect.php`
- [ ] Turn on HTTPS and test sign-up, login, the menu and an order on the live site
