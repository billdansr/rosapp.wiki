# Software Design Document (SDD)

**Project Name:** _RosApp_  
**Version:** 1.0  
**Author:** _Billdan Satriana Roseandree_  
**Date:** _2025-03-25_  

---

## 1. Introduction

### 1.1 Purpose

This document describes the architectural and detailed design of **_RosApp_**. It provides an overview of the system’s components, modules, and interactions.

### 1.2 Scope

- The system is a **_desktop app_**.
- It includes **_inventory management, transaction management, and sales report_**.
- Developed using **_Flutter and SQLite_**.

### 1.3 References

- IEEE 1016-2009 – Software Design Description  
- [Material Design Guidelines](https://m3.material.io/)  

### 1.4 Definitions and Acronyms

| **Term** | **Definition** |
|----------|----------------|
| **SDD** | Software Design Documentation |

---

## 2. System Overview

### 2.1 Context Diagram

Below is a **high-level view** of how components interact:

`@startuml
actor User
User -> WebApp : Uses
WebApp -> Database : Fetches Data
@enduml`

### 2.2 Assumptions and Constraints

- The system must support Windows, Linux, or Android.

## 3. Design Considerations

### 3.1 Architectural Constraints

- The database must use SQLite.
- The frontend must use Flutter.

### 3.2 Design Trade-offs

- SQLite vs. MySQL: Chose SQLite for serverless.

### 3.3 Security Considerations

- Data backup is important in case of data loss.

## 4. Architectural Design

### 4.1 System Architecture

- The system follows the Clean Architecture.

## 5. Detailed Design

### 5.1 Module 1: Inventory Management

- Purpose: User can create, update, delete products.
- Input: Product name, price, quantity, image.
- Process: Store products in SQLite database.
- Output: Product code, status.

### 5.2 Module 2: Transaction Management

- Purpose: User can record transaction.
- Input: Product code.
- Process: Store transactions in MySQL database.
- Output: Transaction ID, status.

### 5.3 Module 3: Sales Report

- Purpose: User can analyze sales report.
- Input: Date range, product category.
- Process: Display data visualization and sales metrics.
- Output: Sales report.

## 6. User Interface Design

### 6.1 UI Flow Diagram

`@startuml
User -> (Login Page)
User -> (Dashboard)
User -> (Create Task)
@enduml`

### 6.2 Wireframes

(Insert wireframes or link to Figma/Adobe XD designs)

## 7. Data Design

### 7.1 Database Schema

`CREATE TABLE users (
  id INT PRIMARY KEY AUTO_INCREMENT,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL
);`

## 8. Security & Performance Considerations

- Rate limiting enabled for API requests.
- Database indexing for faster queries.

## 9. Appendix

### 9.1 Additional Diagrams

(Insert ERD, sequence diagrams, etc.)

### 9.2 Open Issues

- Decision on server-based is considered.
- Decision on cross-platform is considered.
- Decision on data synchronization is considered.