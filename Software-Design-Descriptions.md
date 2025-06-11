**Project Name:** RosApp

**Version:** 1.0.0.1

**Author:** Billdan Satriana Roseandree

**Date:** 2025-06-10

**Status**: Release

**Platform**: Windows Desktop  

---

# 1. Introduction

## 1.1 Purpose

This document describes the architectural and detailed design of **_RosApp_**. It provides an overview of the system’s components, modules, and interactions.

## 1.2 Scope

The system provides point-of-sale functionality, inventory management, and basic reporting capabilities for small to medium retail businesses.

- The system is a **_desktop app_**.
- It includes **_inventory management, transaction management (POS system), and sales reporting_**.
- Developed using **_Flutter and SQLite_**.

## 1.3 References

- IEEE 1016-2009 – Software Design Description  
- [Material Design Guidelines](https://m3.material.io/)  

## 1.4 Definitions and Acronyms

| **Term** | **Definition** |
|----------|----------------|
| **SDD** | Software Design Description |
| **FFI** | Foreign Function Interface (SQLite ↔ Dart) |  

---

# 2. System Overview

## 2.1 Design Goals

* Provide offline-first retail management solution
* Support barcode scanning for quick product entry
* Maintain accurate inventory tracking
* Process sales transactions efficiently
* Generate basic sales and inventory reports
* Below is a **high-level view** of how components interact:

## 2.2 Assumptions and Constraints

- The system must support Windows. Possibly be extended to other platforms in the future.

# 3. System Architecture

## 3.1 Architectural Constraints

- The database must use SQLite.
- The frontend must use Flutter.

## 3.2 Design Trade-offs

- SQLite vs. MySQL: Chose SQLite for serverless.

## 3.3 Design Rationale

| **Decision**       | **Alternatives** | **Chosen Solution** | **Reason**               |  
|---------------------|------------------|----------------------|---------------------------|  
| Database            | MySQL, Firebase  | SQLite               | Offline-first requirement |  
| Frontend Framework  | Electron, Qt     | Flutter              | Cross-platform future-proofing |  

## 3.4 Architectural Design

The system follows the Layered Architecture.

* Frontend: Flutter for Windows
* Database: SQLite with FFI
* State Management: Native Flutter State
* Language: Dart

## 3.5 Component Description

### 3.5.1 Database Layer

```mermaid
erDiagram
    PRODUCTS ||--o{ PRODUCT_CATEGORIES : has
    PRODUCTS ||--o{ TRANSACTION_ITEMS : contains
    TRANSACTIONS ||--|{ TRANSACTION_ITEMS : includes
```

### 3.5.2 Service Layer

```ascii
services/
├── db_helper.dart         // Database initialization and connection
├── product_service.dart   // Product CRUD operations
└── transaction_service.dart // Transaction handling
```

# 4. Detailed Design

## 4.1 Module Descriptions

### 4.1.1 Database Module

```dart
class DBHelper {
    static Database? _database;
    static const String dbName = 'rosapp.db';
    static const int dbVersion = 1;
}
```

### 4.1.2 Models

* Core Models
    * Product Model
    * Transaction Model
    * Purchase Model
    * Category Model

* Support Models
    * CartItem Model
    * TransactionItem Model

> Each model includes: core operations, data conversion methods, and entity relationships

## 4.2 Interface Descriptions

### 4.2.1 User Interfaces

1. POS Screen (Kasir)
2. Inventory Screen (Inventaris)
3. Product Form (Form Produk)
4. Receipt Screen (Struk)

Each UI screen includes:
- Core features
- Major components
- Input/output interactions

## 4.3 Functional Modules

### 4.3.1 Module: Inventory Management

- Purpose: User can create, update, delete products.
- Input: Product name, price, quantity.
- Process: Store products in SQLite database.
- Output: Product code, status.

### 4.3.2 Module: Transaction Management

- Purpose: User can record transaction.
- Input: Product code.
- Process: Store transactions in SQLite database.
- Output: Transaction ID, status.

### 4.3.3 Module: Sales Report

- Purpose: User can analyze sales report.
- Input: Date range, product category.
- Process: Display data visualization and sales metrics.
- Output: Sales report.

# 5. Data Design

## 5.1 Data Model

```mermaid
classDiagram
    class Product {
        +int? id
        +String name
        +String? description
        +double unitPrice
        +int quantity
        +String sku
        +DateTime updatedAt
        +toMap() Map<String,dynamic>
        +fromMap(Map) Product
    }

    class Category {
        +int? id
        +String name
        +toMap() Map<String,dynamic>
        +fromMap(Map) Category
    }

    class CartItem {
        +Product product
        +int quantityInCart
        +double subtotal
    }

    class TransactionDetail {
        +int id
        +DateTime date
        +double totalPrice
        +fromMap(Map) TransactionDetail
    }

    class Purchase {
        +int? id
        +int productId
        +int quantityPurchased
        +double purchasePricePerUnit
        +double totalCost
        +DateTime purchaseDate
        +String? supplierName
        +toMap() Map<String,dynamic>
        +fromMap(Map) Purchase
    }

    class PurchaseDetail {
        +int id
        +int productId
        +String productName
        +int quantityPurchased
        +double purchasePricePerUnit
        +double totalCost
        +DateTime purchaseDate
        +String? supplierName
        +fromMap(Map) PurchaseDetail
    }

    Product "1" -- "1" CartItem
    Product "1" -- "*" Purchase
    Purchase "1" -- "1" PurchaseDetail
    Product "*" -- "*" Category
    Product "1" -- "*" TransactionDetail
```

## 5.2 Database Schema

```sql
CREATE TABLE products (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    description TEXT,
    unit_price REAL NOT NULL,
    quantity INTEGER NOT NULL,
    sku TEXT UNIQUE NOT NULL,
    updated_at TEXT NOT NULL
);

CREATE TABLE categories (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL
);

CREATE TABLE product_categories (
    product_id INTEGER NOT NULL,
    category_id INTEGER NOT NULL,
    FOREIGN KEY(product_id) REFERENCES products(id),
    FOREIGN KEY(category_id) REFERENCES categories(id)
);

CREATE TABLE transactions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    date TEXT NOT NULL,
    total_price REAL NOT NULL,
    customer_note TEXT
);

CREATE TABLE transaction_items (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    transaction_id INTEGER NOT NULL,
    product_id INTEGER NOT NULL,
    quantity INTEGER NOT NULL,
    price_at_time REAL NOT NULL,
    FOREIGN KEY(transaction_id) REFERENCES transactions(id),
    FOREIGN KEY(product_id) REFERENCES products(id)
);

CREATE TABLE purchases (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    product_id INTEGER NOT NULL,
    quantity_purchased INTEGER NOT NULL,
    purchase_price_per_unit REAL NOT NULL,
    purchase_date TEXT NOT NULL,
    supplier_name TEXT,
    FOREIGN KEY(product_id) REFERENCES products(id)
);
```

---

# 6. Appendices

## 6.1 Tools and Environment

- **Flutter SDK**: 3.x
- **SQLite**: 3.x
- **Platform**: Windows 10/11 Desktop
- **IDE**: Visual Studio Code / Android Studio

## 6.2 Future Improvements

- Add user authentication module
- Improve analytics (charts, export)
- Cloud sync via Firebase or Supabase

---

# 7. Revision History

| **Version** | **Date**       | **Author**                  | **Description**             |
|-------------|----------------|-----------------------------|-----------------------------|
| 1.0.0.1     | 2025-06-10     | Billdan Satriana Roseandree | Initial Release             |

