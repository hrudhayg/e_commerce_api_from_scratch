# 🛒 E-Commerce REST API

A simple RESTful API built with **Flask**, **SQLAlchemy**, and **Marshmallow** to manage users, products, and orders for an e-commerce system.

---

## 🚀 Features

- **Users**
  - Create, Read, Update, Delete (CRUD) users
  - Each user can have multiple orders

- **Products**
  - CRUD operations for products
  - Products can belong to multiple orders

- **Orders**
  - Create orders for users
  - Add or remove products from orders
  - View all orders for a user
  - View all products in an order

---

## 🛠️ Tech Stack

- **Flask** – Web framework
- **Flask SQLAlchemy** – ORM for database interaction
- **MySQL** – Relational database
- **Marshmallow** – Serialization & validation

---

## 🗄️ Database Schema

- **Users**
  - id, name, address, email
  - Relationship: One-to-many with Orders

- **Products**
  - id, product_name, price
  - Relationship: Many-to-many with Orders

- **Orders**
  - id, order_date, user_id
  - Relationship: Many-to-one with User, many-to-many with Products

- **order_product**
  - Association table linking Orders ↔ Products

---

## ⚙️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd ecommerce-api
