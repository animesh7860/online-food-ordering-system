# FoodHut – Online Food Ordering System

A PHP and MySQL web app where customers browse dishes, add them to a cart and place orders, and an admin manages foods, orders, users and messages from a dashboard.

## Features

**Customer**
- Sign up and log in (session-based)
- Browse and search foods by dish, restaurant or location
- Cart with add, remove and quantity update
- Checkout with Cash on Delivery
- Order history and contact form

**Admin**
- Separate admin login with a dashboard showing totals
- Add, edit and delete foods (with image upload)
- Manage orders, users, contact messages and admin accounts

## Tech Stack

PHP, MySQL (MySQLi), HTML5, CSS3, JavaScript, jQuery, Bootstrap, Chart.js, XAMPP

## Setup

1. Copy the project to `C:\xampp\htdocs\Online_Food_Ordering` and start **Apache** and **MySQL** in XAMPP.
2. In phpMyAdmin, create a database named `foodhut` with these tables:
   - `users` (id, first_name, last_name, Email, phone_number, Password, delivery_address)
   - `foods` (id, food_name, food_image, About_food, restaurant_name, location, price)
   - `orders` (Order_Id, full_name, phone_no, address, pay_mode, email)
   - `user_order` (id, Order_Id, Name, Price, Quantity)
   - `contact` (id, email, message)
   - `admin` (id, admin_name, password)
3. Create an admin account:
   ```sql
   INSERT INTO admin (admin_name, password) VALUES ('admin', MD5('admin123'));
   ```
4. If your MySQL settings differ from the defaults (`root`, no password), edit `PHP/Database/Connection.php` and `admin/database/connection.php`.
5. Open the app:
   - Customer site: `http://localhost/Online_Food_Ordering/`
   - Admin panel: `http://localhost/Online_Food_Ordering/admin/index.php`

## Author

**Animesh Kumar** · [GitHub](https://github.com/animesh7860) · [LinkedIn](https://linkedin.com/in/animesh-kumar-a2b637257)
