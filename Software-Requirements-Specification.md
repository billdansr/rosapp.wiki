# 1. Introduction

## 1.1 Purpose

This document defines the functional and non-functional requirements for **RosApp**. It serves as a reference for stakeholders, developers, and testers.

## 1.2 Scope

**RosApp** is a desktop-based POS (point of sale) system. The system aims to help users, typically cashiers manage inventory and sales by providing intuitive interface and automation features.

## 1.3 Definitions, Acronyms, and Abbreviations

| **Term** | **Definition** |
|----------|----------------|
| **SRS** | Software Requirements Specification |
| **UI** | User Interface |
| **XLSX** | Microsoft Excel File Format |
| **PDF** | Portable Document Format |
| **CSV** | Comma Separated Value |

## 1.4 References

- **IEEE 29148-2018** - Systems and software engineering — Life cycle processes — Requirements engineering.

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

### **3.1.2 Use Case 2: Transaction Management**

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

## 3.2 User Interface Requirements

- The app must follow **Material Design Guidelines (Android)**.

---

# 4. Non-Functional Requirements

## 4.1 Performance

- The system should respond within 1 second for most user interactions.

## 4.2 Security

- Data should not be able to be manipulated by unauthorized access

## 4.3 Usability

- The UI must be user-friendly.

---

# 5. Constraints and Assumptions

- The system must be developed using Flutter and SQLite.
- The development process should follow Kanban methodologies.

---

# 6. Appendix

- Additional diagrams, notes, or references.

