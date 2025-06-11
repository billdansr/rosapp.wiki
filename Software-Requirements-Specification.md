# 1. Introduction

## 1.1 Purpose

This document defines the functional and non-functional requirements for **RosApp**, a Windows desktop application designed for small retail businesses (warung) in Indonesia. It serves as a reference for stakeholders, developers, and testers.

## 1.2 Scope

**RosApp** is a desktop-based POS (point of sale) system. The system aims to help users, typically cashiers manage inventory and sales by providing intuitive interface and automation features. It encompasses point-of-sale operations, inventory management, and basic reporting functionality for single-location retail operations.

## 1.3 Product Overview

A standalone Windows desktop application built with Flutter, utilizing local SQLite database for data persistence.

## 1.4 References

- IEEE 29148-2018 - Systems and software engineering — Life cycle processes — Requirements engineering.
- Flutter Windows Development Guidelines

## 1.5 Overview

This document is structured as follows:
- Section 2: Overall description of the system
- Section 3: Functional requirements
- Section 4: Non-functional requirements
- Section 5: Other constraints and dependencies

---

# 2. System Overview

## 2.1 System Context

The system interacts with a user and a database and is designed to simplify and speed up transaction calculations, recording income and expenses, and inventory management.

## 2.2 Assumptions and Dependencies

- The system will be deployed in a local environment.

---

# 3. Specific Requirements

## 3.1 Functional Requirements

### **3.1.1 Use Case 1: Inventory Management**

- **Actors**: User
- **Description**: User inputs data about a product including product name, price, initial quantity, and optional image.  
- **Preconditions**: The product data hasn't existed before entry.  
- **Flow**:  
    1. The user inputs product data.
    2. The system saves the product to a database.
    3. The user can edit or delete the product.

| ID | Requirement |
| :-- | :---------------------------------- |
| FR1.1 | System shall maintain product catalog with SKU/barcode |
| FR1.2 | System shall track stock levels |
| FR1.3 | System shall support product categorization |
| FR1.4 | System shall alert on low stock levels |
| FR1.5 | System shall record purchase orders |

### **3.1.2 Use Case 2: Transaction Management (Point of Sale)**

- **Actors**: User
- **Description**: User record transaction and calculate total price and change based on customer cash.  
- **Preconditions**: Cart is empty.  
- **Flow**:  
    1. User scans product barcode or enter product code manually or enter a discrete sale.  
    2. The system calculates total price.  
    3. The user enters the amount of cash customer give.
    4. The system calculated the change.
    5. The system generated the receipt.
    6. The user can print the receipt.  

| ID | Requirement |
| :-- | :---------------------------------- |
| FR2.1 | System shall process sales transactions |
| FR2.2 | System shall support barcode scanning |
| FR2.3 | System shall calculate change amounts |
| FR2.4 | System shall generate receipts |
| FR2.5 | System shall maintain transaction history |

### **3.1.3 Use Case 3: Sales Report**

- **Actors**: User
- **Description**: User exports sales report in an XLSX, PDF, or CSV format.  
- **Preconditions**: Sales data has been recorded.  
- **Flow**:  
    1. The system prompts report parameters (date range, product category).
    2. The user selects report parameters.
    3. The system retrieves relevant data from the database.
    4. The system calculates sales metrics (total sales, average transaction value, gross profit).
    5. The system generates the report.
    6. The user can export the report in XLSX, PDF, or CSV.

| ID | Requirement |
| :-- | :---------------------------------- |
| FR3.1 | System shall generate daily sales reports |
| FR3.2 | System shall provide inventory status reports |
| FR3.3 | System shall track product performance |
| FR3.4 | System shall maintain purchase history |

## 3.2 User Interface Requirements

- The app must follow **Material Design Guidelines (Android)**.

---

# 4. Non-Functional Requirements

## 4.1 Performance

- The system should respond within 1 second for most user interactions.

| ID | Requirement |
| :-- | :------------------------------- |
| NFR1.1 | System shall respond within 500ms |
| NFR1.2 | System shall support up to 10,000 products |
| NFR1.3 | System shall handle 1,000 transactions per day |

## 4.2 Security

- Data should not be able to be manipulated by unauthorized access

| ID | Requirement |
| :-- | :------------------------------- |
| NFR2.1 | System shall operate offline |
| NFR2.2 | System shall encrypt sensitive data |
| NFR2.3 | System shall backup data daily |

## 4.3 Usability

- The UI must be user-friendly.

| ID | Requirement |
| :-- | :------------------------------- |
| NFR3.1 | Interface shall be in Bahasa Indonesia |
| NFR3.2 | System shall be operable via touch/mouse |
| NFR3.3 | System shall support keyboard shortcuts |

---

# 5. System Interfaces

## 5.1 Hardware Interfaces

* Windows PC/laptop
* Barcode scanner (USB/Camera)
* Receipt printer
* Cash drawer

## 5.2 Software Interfaces

* Windows 10/11
* SQLite database
* Printer drivers
* Camera drivers

---

# 6. Verification

## 6.1 Test Requirements

Test ID | Description | Related FR/NFR
-- | -- | --
T1.1 | Product addition test | FR1.1
T1.2 | Sales transaction test | FR2.1
T1.3 | Report generation test | FR3.1
T1.4 | Performance test | NFR1.1

## 6.2 Validation Methods

* Unit testing
* Integration testing
* User acceptance testing
* Performance testing

---

# 7. Appendices

## 7.1 Assumptions and Dependencies

* Windows desktop environment
* Minimum 4GB RAM
* 500MB storage
* 1280x720 display

| **Term** | **Definition** |
|----------|----------------|
| **SRS** | Software Requirements Specification |
| **UI** | User Interface |
| **XLSX** | Microsoft Excel File Format |
| **PDF** | Portable Document Format |
| **CSV** | Comma Separated Value |
| **POS** | Point of Sale |
| **SKU** | Stock Keeping Unit |