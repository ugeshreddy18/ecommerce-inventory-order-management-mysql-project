# E-Commerce Inventory & Order Management System (MySQL Project)

This project is a *complete MySQL-based backend system* for managing an e-commerce platform.  
It includes products, categories, inventory, users, carts, order placement, order items, payments, and data integrity using *stored procedures + triggers*.

This project demonstrates strong understanding of:
- Database design 
- Relational schema creation
- Stored procedures
- Triggers
- Transactions
- Joins & indexing
- Real-world e-commerce workflows

# Features
# 1. Product & Category Management
- Add/update products  
- Category hierarchy (parent → child)  
- Product images  
- SKU-level product tracking  

# 2. Inventory Management
- Live stock tracking  
- Automatic stock deduction on order  
- Trigger prevents negative stock  

# 3. User & Cart Management
- Multiple users  
- Active cart per user  
- Add/remove items  
- Updates automatically  

# 4. Order Management
- Order creation via *stored procedure*  
- Atomic operations using *transactions*  
- Order items snapshot stored  
- Automatic order_number generation  

# 5. Payments Table (Future Integration)
- Can integrate with RazorPay / PayPal / Stripe
- 
# Tech Stack

| Component | Technology |
|----------|------------|
| Database | *MySQL 8.x* |
| DB Tool | phpMyAdmin / MySQL Workbench |
| Server Environment | XAMPP (MySQL + Apache) |
| ERD (optional) | MySQL Workbench EER Diagram |

# Database Schema (Main Tables)
- users  
- categories  
- products  
- product_images  
- carts  
- cart_items  
- orders  
- order_items  
- payments  
- addresses  

Includes:
- Stored Procedure → sp_place_order
- Trigger → trg_products_stock_check
- View → order_summary
  
# How to Run This Project (XAMPP + phpMyAdmin)

# 1. Start MySQL in XAMPP
Open XAMPP → Start *MySQL*.

# 2. Open phpMyAdmin
Go to: http://localhost/phpmyadmin

# 3. Create Database
Click *New → Name: ecommerce → Create*

# 4. Import the SQL File
1. Click *ecommerce* DB  
2. Go to *Import* tab  
3. Select the SQL file: ecommerce.sql
4. Set delimiter to *$$* (if shown)
5. Click *Go*
Database will be created with all tables & sample data.

# Testing the Stored Procedure (Order Placement)
# Check existing carts
"sql"
SELECT * FROM carts;
Assume cart_id = 1

# Place an order
CALL sp_place_order(1, 1, @ordnum, @ordid);
SELECT @ordnum AS order_number, @ordid AS order_id;

# Check orders
SELECT * FROM orders;
SELECT * FROM order_items;

# Check Stock Update
SELECT id, name, stock FROM products;

# ER Diagram
![ER diagram ](https://github.com/user-attachments/assets/021687a6-86b4-4bd3-bb1e-ddcf60dcec67)

# Project Use Cases
- Online shopping platforms
- Inventory tracking
- Order billing system
- College final-year project
- Resume showcase project
- Backend database learning
  
# Learning Outcomes
Through this project you learn:
Designing relational schemas
Writing stored procedures
Using triggers for data validation
Using transactions
Performing JOIN queries
Exporting/importing SQL
Using phpMyAdmin / MySQL Workbench

# Author
Ugesh Reddy
GitHub: [ugeshreddy18](https://github.com/ugeshreddy18)



