# Product Management System

This project is a conversion of the Student Management CRUD system into a **Product Management system**.

## Project Details

* **Management System Name:** Product Management System
* **Entity:** Product

---

## Database Table Fields

The `products` table contains the following fields:

| Field | Type | Description |
| :--- | :--- | :--- |
| **id** | Primary Key | Auto-incrementing ID |
| **product_id** | String (Unique) | Unique identifier (Format: **P0001**) |
| **name** | String | The name of the product |
| **description** | Text | Detailed product description (Nullable) |
| **category** | String | Product category (Electronics, Furniture, etc.) |
| **price** | Decimal | Unit price with 2 decimal places |
| **stock** | Integer | Current quantity in inventory |
| **created_at** | Timestamp | Record creation date and time |
| **updated_at** | Timestamp | Last update date and time |

---

## Features

* **Create:** Add new product records with validation and auto-formatting of Product ID (4-digit padding).
* **Read:** List all products with **pagination (10 items per page)** and view individual product details.
* **Update:** Modify existing product information including Price and Stock.
* **Delete:** Remove product records from the system with a confirmation prompt.

---

## Setup Instructions

1.  **Clone the repository.**
2.  Run `composer install`.
3.  Configure your `.env` file (Default uses **SQLite**).
4.  Run `php artisan migrate:fresh --seed` to set up the database and generate **100 sample products**.
5.  Run `php artisan serve` to start the local server.
6.  Access the application at `http://localhost:8000/products`.

---

## Screenshots

### 1. Products List
![Products List](img/listD.png)
![Products List](img/listC.png)

> Displays paginated list of products with actions.

### 2. Add New Product
![Create Page](img/create.png)

### 3. Product Details (Show)
![Show Page](img/details.png)

### 4. Edit Product
![Edit Page](img/edit.png)