**Project Name:** _RosApp_  
**Version:** 1.0  
**Author:** _Billdan Satriana Roseandree_  
**Date:** _2025-03-25_  

---

# 1. Introduction

## 1.1 Purpose

This document describes the architectural and detailed design of **_RosApp_**. It provides an overview of the system’s components, modules, and interactions.

## 1.2 Scope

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

---

# 2. System Overview

## 2.1 Context Diagram

Below is a **high-level view** of how components interact:

`@startuml
actor User
User -> WebApp : Uses
WebApp -> Database : Fetches Data
@enduml`

## 2.2 Assumptions and Constraints

- The system must support Windows. Possibly be extended to other platforms in the future.

# 3. Design Considerations

## 3.1 Architectural Constraints

- The database must use SQLite.
- The frontend must use Flutter.

## 3.2 Design Trade-offs

- SQLite vs. MySQL: Chose SQLite for serverless.

## 3.3 Security Considerations

- Data backup is important in case of data loss.

# 4. Architectural Design

## 4.1 System Architecture

- The system follows the Layered Architecture.

# 5. Detailed Design

## 5.1 Module 1: Inventory Management

- Purpose: User can create, update, delete products.
- Input: Product name, price, quantity.
- Process: Store products in SQLite database.
- Output: Product code, status.

## 5.2 Module 2: Transaction Management

- Purpose: User can record transaction.
- Input: Product code.
- Process: Store transactions in MySQL database.
- Output: Transaction ID, status.

## 5.3 Module 3: Sales Report

- Purpose: User can analyze sales report.
- Input: Date range, product category.
- Process: Display data visualization and sales metrics.
- Output: Sales report.

# 6. User Interface Design

## 6.1 UI Flow Diagram

(Insert UI flow diagram or link to Figma/Adobe XD designs)

## 6.2 Wireframes

(Insert wireframes or link to Figma/Adobe XD designs)

# 7. Data Design

## 7.1 Database Schema

```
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

# 8. Security & Performance Considerations

- Database indexing for faster queries.

# 9. Appendix

## 9.1 Additional Diagrams

![Editor _ Mermaid Chart-2025-06-09-195725](https://github.com/user-attachments/assets/7a7d21f6-2182-4054-860f-484f960f2136)

## 9.2 Open Issues

- Decision on server-based is considered.
- Decision on cross-platform is considered.
- Decision on data synchronization is considered.