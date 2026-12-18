<p align="center">
  <img src="images/Logo.jpg" alt="Flour To Pastry logo" width="180">
</p>

<h1 align="center">Flour To Pastry</h1>

<p align="center">
  <em>It's not just a cake, it's Flour To Pastry.</em><br>
  A website for a home bakery: browse the menu of cakes and pastries, place an order and create an account.
</p>

---

## Preview

![Home page](https://raw.githubusercontent.com/Nafi62742/Flour_To_Pastry/dev/screenshots/home.png)

| Menu | Order |
| --- | --- |
| ![Menu page](https://raw.githubusercontent.com/Nafi62742/Flour_To_Pastry/dev/screenshots/menu.png) | ![Order page](https://raw.githubusercontent.com/Nafi62742/Flour_To_Pastry/dev/screenshots/orders.png) |

| Registration | Profile |
| --- | --- |
| ![Registration page](https://raw.githubusercontent.com/Nafi62742/Flour_To_Pastry/dev/screenshots/registration.png) | ![Profile page](https://raw.githubusercontent.com/Nafi62742/Flour_To_Pastry/dev/screenshots/profile.png) |

| About |
| --- |
| ![About page](https://raw.githubusercontent.com/Nafi62742/Flour_To_Pastry/dev/screenshots/about.png) |

## Pages

| Page | What it shows |
| --- | --- |
| [Home](Home.html) | Landing page with a cake slider. Clicking a thumbnail changes the cake and the background color. |
| [Menu](Menu.html) | Cakes, Wedding Cakes and Pastries with prices, plus a carousel of customer reviews. |
| [Orders](Orders.html) | The order form. |
| [Registration](Registration.html) | The sign-up form. |
| [Profile](Profile.html) | The user's profile card. |
| [Details](Details.html) | Cake and cart details. |
| [About](About.html) | About the bakery and the team. |
| [Services](Services.html), [Contacts](Contacts.html) | Older pages that aren't linked from the main menu. |

Every page uses a mobile-friendly layout with a toggle menu.

## Built with

- HTML5 and CSS3, with one stylesheet per page in [`css/`](css)
- [Bootstrap 5](https://getbootstrap.com/) for layout and the review carousel
- Plain JavaScript for the home page slider and the mobile menu
- MySQL / MariaDB schema in [`flour_to_pastry.sql`](flour_to_pastry.sql)

## Project structure

```
Flour_To_Pastry/
├── *.html               # site pages (start at Home.html)
├── css/                 # page styles, Bootstrap and icon fonts
├── js/                  # Bootstrap bundle
├── images/              # logo, cake photos, social icons
├── videos/              # CHEESECAKE.mp4
├── flour_to_pastry.sql  # database schema and sample data
└── Flour_To_Pastry.zip  # earlier PHP + MySQL version of the site
```

## Running it

The pages are static, so no build step is needed:

1. Clone the repository.
   ```bash
   git clone https://github.com/Nafi62742/Flour_To_Pastry.git
   ```
2. Open `Home.html` in a browser.

## Database

`flour_to_pastry.sql` creates the `flour_to_pastry` database with these tables: `cakeinfo`, `type2cake` and `type3cake` (menu items), `userdata` (customers), `admin` and `loginstatus`.

The HTML pages don't read from it yet. The PHP version that does (`Connect.php`, `Menu.php`, login and registration) is in `Flour_To_Pastry.zip` and was built for XAMPP. To try it, import the SQL file in phpMyAdmin and serve the extracted PHP files from `htdocs`.

## Team

- Swapneel Biswas
- Nafi Ahmed
