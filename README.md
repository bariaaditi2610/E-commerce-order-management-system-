# E-Commerce Order Management System (MySQL)

A MySQL database and query script for managing products, categories, customers, orders, order items, payments, shipping, and sales analytics.

## Repository Contents
- `ecommerce_management.sql` — Database schema, seed data, CRUD operations, and analytical queries
- `README.md` — Project documentation and schema reference

## Database Schema
- Categories
  - `category_id` (PK, `AUTO_INCREMENT`)
  - `category_name` (`UNIQUE`, `NOT NULL`)
- Products
  - `product_id` (PK, `AUTO_INCREMENT`)
  - `name` (`NOT NULL`)
  - `category_id` (FK -> `Categories.category_id`, `ON DELETE SET NULL`)
  - `price` (`DECIMAL(10,2)`, `CHECK >= 0`)
  - `stock_quantity` (`INT`, `CHECK >= 0`)
  - `added_date` (`DATE`)
- Customers
  - `customer_id` (PK, `AUTO_INCREMENT`)
  - `name` (`NOT NULL`)
  - `email` (`NULL`)
  - `phone_number` (`NULL`)
  - `address` (`NULL`)
  - `registration_date` (`DATE`)
- Orders
  - `order_id` (PK, `AUTO_INCREMENT`)
  - `customer_id` (FK -> `Customers.customer_id`, `ON DELETE SET NULL`)
  - `order_date` (`DATETIME`)
  - `total_amount` (`DECIMAL(12,2)`)
  - `status` (`ENUM`: `Pending`, `Shipped`, `Delivered`, `Cancelled`)
- Order_Items
  - `order_item_id` (PK, `AUTO_INCREMENT`)
  - `order_id` (FK -> `Orders.order_id`, `ON DELETE CASCADE`)
  - `product_id` (FK -> `Products.product_id`, `ON DELETE RESTRICT`)
  - `quantity` (`INT`, `CHECK > 0`)
  - `subtotal` (`DECIMAL(12,2)`, `CHECK >= 0`)
-Payments
  - `payment_id` (PK, `AUTO_INCREMENT`)
  - `order_id` (FK -> `Orders.order_id`, `ON DELETE CASCADE`)
  - `payment_date` (`DATETIME`)
  - `payment_method` (`ENUM`: `Credit Card`, `PayPal`, `UPI`)
  - `payment_status` (`ENUM`: `Paid`, `Pending`, `Failed`)
- Shipping
  - `shipping_id` (PK, `AUTO_INCREMENT`)
  - `order_id` (FK -> `Orders.order_id`, `ON DELETE CASCADE`)
  - `shipping_date` (`DATE`, `NULL`)
  - `delivery_date` (`DATE`, `NULL`)
  - `shipping_status` (`ENUM`: `Dispatched`, `In Transit`, `Delivered`)

How to Run
```bash
mysql -u root -p < ecommerce_management.sql
