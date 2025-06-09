**Project Name:** RosApp

**Version:** 1.0.0.1

**Author:** Billdan Satriana Roseandree

**Date:** 2025-03-25

**Status**: Release

**Platform**: Windows Desktop  

---

# 1. Introduction

## 1.1 Purpose

This document describes the architectural and detailed design of **_RosApp_**. It provides an overview of the system’s components, modules, and interactions.

## 1.2 Scope

The system provides point-of-sale functionality, inventory management, and basic reporting capabilities for small to medium retail businesses.

- The system is a **_desktop app_**.
- It includes **_inventory management, transaction management (POS system), and sales report_**.
- Developed using **_Flutter and SQLite_**.

## 1.3 References

- IEEE 1016-2009 – Software Design Description  
- [Material Design Guidelines](https://m3.material.io/)  

## 1.4 Definitions and Acronyms

| **Term** | **Definition** |
|----------|----------------|
| **SDD** | Software Design Descriptions |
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

## 3.4 Component Description

### 3.4.1 Database Layer

```mermaid
erDiagram
    PRODUCTS ||--o{ PRODUCT_CATEGORIES : has
    PRODUCTS ||--o{ TRANSACTION_ITEMS : contains
    TRANSACTIONS ||--|{ TRANSACTION_ITEMS : includes
```

### 3.4.2 Service Layer

```ascii
services/
├── db_helper.dart      // Database initialization and connection
├── product_service.dart // Product CRUD operations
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

1. Core Models
    1. Product Model
```dart
class Product {
    final int? id;
    final String name;
    final String? description;
    final double unitPrice;
    int quantity;
    final String sku;
    final DateTime updatedAt;
    List<Category> categories;

    // Core functionality
    void updateStock(int newQuantity)
    double calculateValue() => unitPrice * quantity;
    bool isLowStock() => quantity < minimumStockLevel;

    // Data conversion
    Map<String, dynamic> toMap()
    static Product fromMap(Map<String, dynamic> map)
}
```
    2. Transaction Model
```dart
class Transaction {
    final int? id;
    final DateTime date;
    final List<TransactionItem> items;
    double totalPrice;
    String? customerNote;
    
    // Transaction operations
    void addItem(Product product, int quantity)
    void removeItem(int itemId)
    double calculateTotal()
    void finalize()

    // Data conversion
    Map<String, dynamic> toMap()
    static Transaction fromMap(Map<String, dynamic> map)
}
```
    3. Purchase Model
```dart
class Purchase {
    final int? id;
    final int productId;
    final int quantityPurchased;
    final double purchasePricePerUnit;
    final DateTime purchaseDate;
    final String? supplierName;
    
    // Purchase operations
    double calculateTotalCost()
    void updateInventory()
    
    // Data conversion
    Map<String, dynamic> toMap()
    static Purchase fromMap(Map<String, dynamic> map)
}
```
    4. Category Model
```dart
class Category {
    final int? id;
    final String name;
    List<Product> products;
    
    // Category operations
    void addProduct(Product product)
    void removeProduct(int productId)
    
    // Data conversion
    Map<String, dynamic> toMap()
    static Category fromMap(Map<String, dynamic> map)
}
```
2. Support Models
    1. CartItem Model
```dart
class CartItem {
    final Product product;
    int quantity;
    
    // Cart operations
    double calculateSubtotal()
    void updateQuantity(int newQuantity)
}
```
    2. TransactionItem Model
```dart
class TransactionItem {
    final int? id;
    final int transactionId;
    final Product product;
    final int quantity;
    final double priceAtTime;
    
    // Item operations
    double calculateLineTotal()
    
    // Data conversion
    Map<String, dynamic> toMap()
    static TransactionItem fromMap(Map<String, dynamic> map)
}
```

## 4.2 Interface Descriptions

### 4.2.1 User Interfaces

1. POS Screen (Kasir)
```dart
class PosScreen {
    // Core Features
    - Barcode scanning with camera integration
    - Manual SKU/product name search with autocomplete
    - Cart management (add, remove, adjust quantity)
    - Payment processing with change calculation
    - Receipt generation
    
    // UI Components
    1. Header
       - Title: "Kasir"
       - Clear cart button
       - Navigation drawer
    
    2. Search Bar Area
       - SKU/Name search field with autocomplete
       - Add to cart button
       - Barcode scanner toggle
    
    3. Cart View
       - Empty state message
       - Product list with quantities
       - Quantity adjustment controls
       - Per-item subtotals
    
    4. Payment Section
       - Total amount display
       - Cash received input
       - Change calculation
       - Process payment button
}
```
2. Inventory Screen (Inventaris)
```dart
class InventarisScreen {
    // Core Features
    - Product listing with search
    - Category filtering
    - Stock management
    - Quick add to cart
    
    // UI Components
    1. Header
       - Title: "Inventaris"
       - Search field
       - Category filter
    
    2. Product List
       - Product cards with details
       - Stock levels
       - Price information
       - Quick actions (edit, delete)
    
    3. Add Product FAB
       - New product form access
}
```
3. Product Form (Form Produk)
```dart
class ProductFormScreen {
    // Core Features
    - Product creation/editing
    - SKU validation
    - Category assignment
    
    // Form Fields
    1. Basic Info
       - Nama Produk (Product Name)
       - SKU (Kode Barang)
       - Deskripsi (Description)
    
    2. Stock Info
       - Harga Satuan (Unit Price)
       - Jumlah Stok (Stock Quantity)
    
    3. Categories
       - Category selection
       - Multiple category support
}
```
4. Receipt Screen (Struk)
```dart
class ReceiptScreen {
    // Core Features
    - Transaction details display
    - PDF generation
    - Print functionality
    
    // UI Components
    1. Header
       - Store information
       - Transaction date/number
    
    2. Items List
       - Product details
       - Quantities and prices
    
    3. Summary
       - Total amount
       - Cash received
       - Change
    
    4. Footer
       - Thank you message
       - Return policy
       - New transaction button
}
```
## 4.3 Modules

### 4.3.1 Module 1: Inventory Management

- Purpose: User can create, update, delete products.
- Input: Product name, price, quantity.
- Process: Store products in SQLite database.
- Output: Product code, status.

### 4.3.2 Module 2: Transaction Management

- Purpose: User can record transaction.
- Input: Product code.
- Process: Store transactions in MySQL database.
- Output: Transaction ID, status.

### 4.3.3 Module 3: Sales Report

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
CREATE TABLE "products" (
    "id" INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
    "name" TEXT NOT NULL,
    "description" TEXT,
    "unit_price" REAL NOT NULL,
    "quantity" INTEGER NOT NULL,
    "sku" TEXT UNIQUE NOT NULL,
    "updated_at" TEXT 
);

CREATE TABLE "categories" (
    "id" INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
    "name" TEXT NOT NULL UNIQUE
);

CREATE TABLE "product_categories" (
    "product_id" INTEGER NOT NULL,
    "category_id" INTEGER NOT NULL,
    PRIMARY KEY ("product_id", "category_id"),
    FOREIGN KEY ("product_id") REFERENCES products("id") ON DELETE CASCADE,
    FOREIGN KEY ("category_id") REFERENCES categories("id") ON DELETE CASCADE
);

CREATE TABLE transactions (
    "id" INTEGER PRIMARY KEY AUTOINCREMENT,
    "date" TEXT NOT NULL,
    "total_price" REAL NOT NULL
);

CREATE TABLE "transaction_items" (
    "id" INTEGER PRIMARY KEY AUTOINCREMENT,
    "transaction_id" INTEGER NOT NULL,
    "product_id" INTEGER NOT NULL,
    "quantity" INTEGER NOT NULL,
    "price" REAL NOT NULL,
    FOREIGN KEY ("transaction_id") REFERENCES transactions("id") ON DELETE CASCADE,
    FOREIGN KEY ("product_id") REFERENCES products("id") ON DELETE RESTRICT 
);

CREATE TABLE "purchases" (
    "id" INTEGER PRIMARY KEY AUTOINCREMENT,
    "product_id" INTEGER NOT NULL,
    "quantity_purchased" INTEGER NOT NULL,
    "purchase_price_per_unit" REAL NOT NULL,
    "total_cost" REAL NOT NULL, 
    "purchase_date" TEXT NOT NULL,
    "supplier_name" TEXT,
    FOREIGN KEY ("product_id") REFERENCES products("id") ON DELETE RESTRICT
);
```

# 6. File Structure

```ascii
lib/
├── main.dart
├── models/
├── screens/
├── services/
└── widgets/
```

# 7. Dependencies

## Core Dependencies

* Flutter SDK: Framework for building native applications
* Dart SDK: Programming language and core libraries (>=3.8.1 <4.0.0)

## Database & Storage

* sqflite: ^2.4.2
    * SQLite database plugin for Flutter
* sqflite_common_ffi: ^2.3.5
    * FFI implementation for Windows support
* path: ^1.9.1
    * Path manipulation utilities
* path_provider: ^2.1.5
    * Platform-specific filesystem locations

## UI & Formatting

* cupertino_icons: ^1.0.8
    * iOS-style icons
* intl: ^0.20.2
    * Internationalization and formatting
* fl_chart: ^1.0.0
    * Charts and graphs visualization

## Document Handling

* printing: ^5.14.2
    * Printing support for receipts and reports
* pdf: ^3.11.3
    * PDF generation
* excel: ^4.0.6
    * Excel file handling for reports
* open_filex: ^4.7.0
    * File opening utilities

## Hardware Integration

* camera: ^0.11.1
    * Camera access for barcode scanning
* permission_handler: ^12.0.0+1
    * Runtime permissions management
* zxing_lib: ^1.1.3
    * Barcode scanning and generation
* image: ^4.3.0
   * Image processing utilities

## Development Dependencies

* flutter_test
    * Testing framework
* flutter_lints: ^5.0.0
    * Lint rules for code quality
* msix: ^3.16.9
    * Windows MSIX packaging

## Dependency Overrides

* camera_windows: ^0.2.6+2

# 8. Error Handling

* Database errors
* Network connectivity
* Invalid input validation
* Transaction failures

# 9. Security Considerations

* Local data encryption
* Input sanitization
* Access control
* Backup procedures
* Database indexing for faster queries
* Data backup is important in case of data loss

# 10. Deployment

* Windows executable generation
* Database initialization
* First-time setup
* Update procedures

# 11. Testing Strategy

* Unit tests for services
* Widget tests for UI
* Integration tests for workflows
* Manual testing procedures

# 12. Maintenance

* Database migrations
* Backup procedures
* Error logging
* Performance monitoring

# 14. Appendix

## 15.1 Additional Diagrams

```mermaid
erDiagram
    PRODUCTS ||--o{ PRODUCT_CATEGORIES : has
    PRODUCTS ||--o{ TRANSACTION_ITEMS : contains
    PRODUCTS ||--o{ PURCHASES : tracks
    CATEGORIES ||--o{ PRODUCT_CATEGORIES : has
    TRANSACTIONS ||--|{ TRANSACTION_ITEMS : includes

    PRODUCTS {
        int id PK
        string name
        string description
        decimal unit_price
        int quantity
        string sku UK
        datetime updated_at
    }

    CATEGORIES {
        int id PK
        string name UK
    }

    PRODUCT_CATEGORIES {
        int product_id PK,FK
        int category_id PK,FK
    }

    TRANSACTIONS {
        int id PK
        datetime date
        decimal total_price
    }

    TRANSACTION_ITEMS {
        int id PK
        int transaction_id FK
        int product_id FK
        int quantity
        decimal price
    }

    PURCHASES {
        int id PK
        int product_id FK
        int quantity_purchased
        decimal purchase_price_per_unit
        decimal total_cost
        datetime purchase_date
        string supplier_name
    }
```

## 15.2 Open Issues

- Decision on server-based is considered.
- Decision on cross-platform is considered.
- Decision on data synchronization is considered.