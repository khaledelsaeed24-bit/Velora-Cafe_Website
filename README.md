# ☕ VELORA Cafe

**VELORA Cafe** is a full-stack café and coffee shop web application featuring an interactive menu, client-side shopping cart, order management workflow, and a PHP/MySQL user authentication and profile system.

---

## 📖 Project Description

VELORA Cafe delivers a modern, dark-themed digital café experience across multiple interconnected pages. Visitors can explore the brand story and team on the landing page, browse four curated menu categories with full-category modals, manage their cart in real time using `localStorage`, place orders with session-based authentication checks, and manage their user profile.

---

## ✨ Main Features

- **🏠 Landing Page (`html/Home.html`)**
  - Responsive navigation bar with desktop dropdowns, mobile hamburger menu, and dynamic login/profile state.
  - Hero section with animated floating particles and direct order CTA.
  - **Our Story** image slider and brand highlights.
  - **Our Team** responsive grid powered by Bootstrap 5 Grid.
  - Animated statistics counters (`IntersectionObserver`) and smooth anchor scrolling (`js/script.js`).

- **📋 Interactive Menu (`html/Menu.html`)**
  - Four menu categories: **Hot Coffee**, **Cold Coffee**, **Bakery**, and **Dessert**.
  - Category **"View All" Modals** (`#modal-hot`, `#modal-cold`, `#modal-bakery`, `#modal-dessert`) with `Escape` key and backdrop click-to-close support.
  - Favorite heart toggles, per-item quantity selectors, and instant `Add to Cart` feedback.
  - Slide-over **Cart Sidebar** synced via `localStorage` and cross-tab `storage` events with live item count badge and subtotal calculation.

- **🛒 Order & Checkout Flow (`html/Order.html`)**
  - Live order summary displaying total items and total amount (`Rs.`).
  - Dynamic cart item cards with quantity adjustment, item removal, and empty-cart state.
  - **Recommended For You** quick-add section (`Cappuccino`, `Danish Pastry`, `Double Espresso`, `Blueberry Muffin`).
  - Authentication-gated order placement via `php/check_login.php` (redirects guests to login before confirming an order).

- **🔐 Authentication & User Profile (`html/index-login.html`, `html/index-signup.html`, `html/Profile.html`)**
  - User registration with duplicate-email validation and `bcrypt` password hashing (`password_hash`).
  - Secure login with `password_verify` and PHP `$_SESSION` management.
  - Protected profile page displaying user details (`name`, `email`, `id`, `created_at`) and one-click logout (`php/logout.php`).

---

## 🛠️ Technologies & Tech Stack

### Frontend
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Bootstrap Grid](https://img.shields.io/badge/Bootstrap_5_Grid-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Font Awesome](https://img.shields.io/badge/Font_Awesome_6.5-528DD7?style=for-the-badge&logo=fontawesome&logoColor=white)
![Google Fonts](https://img.shields.io/badge/Google_Fonts-4285F4?style=for-the-badge&logo=googlefonts&logoColor=white)

### Backend & Database
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)

---

## 📸 Project Screenshots

> *No UI screenshots are currently stored in the repository.*
>
> You can capture screenshots of `Home.html`, `Menu.html`, `Order.html`, `index-login.html`, and `Profile.html`, save them in an `images/screenshots/` folder, and embed them here.

---

## 📁 Project Structure

```text
Velora Cafe_Website/
├── .vscode/
│   └── settings.json               # VS Code Live Server / Live Preview settings
├── css/
│   ├── Home.css                    # Styles for Home & Profile pages
│   ├── Menu.css                    # Styles for Menu page, modals, and cart sidebar
│   ├── Order.css                   # Styles for Order & Recommendations page
│   ├── style-login,signup.css      # Styles for Login & Sign Up pages
│   └── style.css                   # Additional shared/team layout styles
├── html/
│   ├── Home.html                   # Main landing page
│   ├── Menu.html                   # Full interactive menu & cart drawer
│   ├── Order.html                  # Cart review, recommendations & order placement
│   ├── Profile.html                # Authenticated user profile page
│   ├── index-login.html            # User login page
│   └── index-signup.html           # User registration page
├── images/                         # Brand visuals, category SVGs (1-4.svg), and team photos
├── js/
│   └── script.js                   # Animated counters, scroll reveal & smooth scrolling
├── php/
│   ├── check_login.php             # JSON endpoint returning session login status
│   ├── db_connect.php              # MySQLi database connection (velora_db)
│   ├── get_profile.php             # JSON endpoint returning logged-in user profile
│   ├── login_process.php           # Handles POST login & session creation
│   ├── logout.php                  # Destroys session and redirects to Home
│   └── signup_process.php          # Handles POST registration & password hashing
├── Menu.css                        # Root-level Menu stylesheet copy
├── README.md                       # Project documentation
└── velora_db.sql                   # MariaDB/MySQL database dump (users table)
```

---

## ⚙️ Installation & Setup Instructions

### Prerequisites

Because this project uses **PHP** and **MySQL/MariaDB**, a local PHP + database stack is required (static-only servers like VS Code Live Server will not execute the `.php` backend endpoints):

- **XAMPP**, **WAMP**, or **Laragon** (recommended on Windows), **or**
- **PHP 8+** with the `mysqli` extension enabled and **MySQL / MariaDB** installed locally.

---

## 🗄️ Backend and Database Setup

1. **Start Apache & MySQL/MariaDB** from your XAMPP/WAMP/Laragon control panel.
2. **Create the database**:
   - Open **phpMyAdmin** (`http://localhost/phpmyadmin`) or your MySQL CLI.
   - Create a database named `velora_db`.
3. **Import the schema**:
   - Import `velora_db.sql` into `velora_db` (via phpMyAdmin **Import** tab or CLI):
     ```bash
     mysql -u root -p velora_db < velora_db.sql
     ```
4. **Optional (`created_at` column for Profile page)**:
   - `php/get_profile.php` queries `id, name, email, created_at` from `users`, while `velora_db.sql` defines `id`, `name`, `email`, and `password`. Add `created_at` so `Profile.html` loads cleanly:
     ```sql
     ALTER TABLE users
     ADD COLUMN created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;
     ```
5. **Verify database credentials** in `php/db_connect.php`:
   ```php
   $host = "localhost";
   $username = "root";
   $password = "";
   $dbname = "velora_db";
   ```
   Update `$username` and `$password` if your local MySQL/MariaDB setup uses different credentials.

---

## 🚀 How to Run the Project Locally

### Option 1: Using XAMPP (Recommended)

1. Clone or copy the project folder into your XAMPP `htdocs` directory:
   ```text
   C:\xampp\htdocs\Velora_Cafe_Website\
   ```
2. Ensure **Apache** and **MySQL** are running in the XAMPP Control Panel.
3. Open your browser and navigate to:
   ```text
   http://localhost/Velora_Cafe_Website/html/Home.html
   ```

### Option 2: Using PHP Built-in Server

From the project root directory (with MySQL/MariaDB running):

```bash
php -S localhost:8000
```

Then open:

```text
http://localhost:8000/html/Home.html
```

---

## 👥 Team Contributions

As listed in the **Our Team** section of `html/Home.html`:

| Team Member | Role |
| :--- | :--- |
| **Yousef El-Basuony** | Web & Mobile Developer |
| **Khaled Elsaeed** | Full Stack Developer |
| **Abdelrhman Elshinawy** | Backend Developer |
| **Ahmed Mohamed** | Front-end Developer |

---

## 🔮 Future Improvements

- Persist placed orders and order items in dedicated MySQL tables (`orders`, `order_items`) instead of clearing `localStorage` client-side only.
- Migrate `mysqli` queries in `php/login_process.php`, `php/signup_process.php`, and `php/get_profile.php` to prepared statements.
- Include the `created_at` column directly in `velora_db.sql` and add a **Forgot Password** flow for `html/index-login.html`.
- Implement real navigation/pages for footer links and add a root `index.php` / `index.html` redirect to `html/Home.html`.
- Remove unused duplicate `Menu.css` at the project root so all stylesheets live cleanly under `css/`.

---

## 📬 Author & Contact

- **Khaled Elsaeed** — Full Stack Developer
- **GitHub:** [https://github.com/your-username](https://github.com/your-username)
- **LinkedIn:** [https://linkedin.com/in/your-profile](https://linkedin.com/in/your-profile)
