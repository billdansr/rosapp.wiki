# 1. Introduction

## 1.1 Purpose

This document defines the functional and non-functional requirements for **RosApp**, a Windows desktop application designed for small retail businesses (warung) in Indonesia — a store management system with POS (Point of Sale) and inventory features that make it easy for shop owners (warung typically) to manage sales and stock of goods digitally. It serves as a reference for stakeholders, developers, and testers. The intended audience includes:

- Software Developers and Engineers
- System Architects
- Testers and QA Engineers
- Project Managers
- End-users involved in acceptance testing

## 1.2 Scope

**RosApp** is a desktop-based POS (point of sale) system. The system aims to help users, typically cashiers, manage inventory and sales by providing an intuitive interface and automation features. It encompasses point-of-sale operations, inventory management, and basic reporting functionality for single-location retail operations. The product does not cover multi-branch or cloud-based synchronization in this release.

## 1.3 Product Overview

A standalone Windows desktop application built with Flutter, utilizing a local SQLite database for data persistence. It supports interaction with peripheral devices such as receipt printers and barcode scanners.

## 1.4 References

- IEEE 29148-2018 - Systems and software engineering — Life cycle processes — Requirements engineering
- Flutter Windows Development Guidelines, Version 3.16.0, 2023
- SQLite Documentation, Version 3.42.0, 2023

## 1.5 Overview

This document is structured as follows:
- Section 2: Overall description of the system
- Section 3: Functional requirements
- Section 4: Non-functional requirements
- Section 5: Interfaces
- Section 6: Verification & validation
- Section 7: Appendices

---

# 2. System Overview

## 2.1 System Context

The system interacts with:
- End-users (cashiers/store owners)
- Local SQLite database
- Peripheral devices: barcode scanner, receipt printer, cash drawer

## 2.2 Assumptions and Dependencies

- The system will be deployed in a local environment.
- System requires Windows 10/11
- Devices must be compatible with standard drivers

---

# 3. Specific Requirements

Each requirement includes a priority and status as per IEEE recommendations.

## 3.1 Functional Requirements

### 3.1.1 Inventory Management

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR1.1 | System shall maintain product catalog with SKU/barcode | High | Implemented |
| FR1.2 | System shall track stock levels | High | Implemented |
| FR1.3 | System shall support product categorization | Medium | Implemented |
| FR1.4 | System shall alert on low stock levels | High | Deferred |
| FR1.5 | System shall record purchase orders | Medium | Implemented |

### 3.1.2 Transaction Management (Point of Sale)

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR2.1 | System shall process sales transactions | High | Implemented |
| FR2.2 | System shall support barcode scanning | High | Implemented |
| FR2.3 | System shall calculate change amounts | High | Implemented |
| FR2.4 | System shall generate receipts | High | Implemented |
| FR2.5 | System shall maintain transaction history | High | Implemented |

### 3.1.3 Reporting

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR3.1 | System shall generate daily sales reports | High | Implemented |
| FR3.2 | System shall provide inventory status reports | Medium | Rejected |
| FR3.3 | System shall track product performance | Medium | Rejected |
| FR3.4 | System shall maintain purchase history | Medium | Implemented |

## 3.2 User Interface Requirements

- UI must follow Material Design Guidelines
- Interface language shall be Bahasa Indonesia
- App must support both mouse and touch input
- Keyboard shortcuts must be available

---

# 4. Non-Functional Requirements

## 4.1 Performance

| ID | Requirement | Priority | Status |
|-----|-------------|----------|--------|
| NFR1.1 | System shall respond within 500ms | High | Implemented |
| NFR1.2 | System shall support up to 10,000 products | High | Implemented |
| NFR1.3 | System shall handle 1,000 transactions per day | Medium | Implemented |

## 4.2 Security

| ID | Requirement | Priority | Status |
|-----|-------------|----------|--------|
| NFR2.1 | System shall operate offline | High | Implemented |
| NFR2.2 | System shall encrypt sensitive data | High | Implemented |
| NFR2.3 | System shall backup data daily | High | Deferred |

## 4.3 Usability

| ID | Requirement | Priority | Status |
|-----|-------------|----------|--------|
| NFR3.1 | Interface shall be in Bahasa Indonesia | High | Implemented |
| NFR3.2 | System shall be operable via touch/mouse | High | Implemented |
| NFR3.3 | System shall support keyboard shortcuts | Medium | Proposed |

## 4.4 Maintainability

| ID | Requirement | Priority | Status |
|-----|-------------|----------|--------|
| NFR4.1 | Logs shall be stored locally in human-readable format | Medium | Rejected |
| NFR4.2 | Application shall follow modular code structure | Medium | Deferred |

## 4.5 Portability

| ID | Requirement | Priority | Status |
|-----|-------------|----------|--------|
| NFR5.1 | System shall run on both Windows 10 and 11 | High | Implemented|

---

# 5. System Interfaces

## 5.1 Hardware Interfaces

- Windows PC/laptop
- Barcode scanner (USB or camera)
- Receipt printer (USB)
- Cash drawer (triggered via printer)

## 5.2 Software Interfaces

- Windows 10/11 OS
- SQLite (local database)
- Compatible printer drivers
- Camera drivers (for scanner)

---

# 6. Verification & Validation

## 6.1 Test Requirements

| Test ID | Description | Related Requirement |
|---------|-------------|----------------------|
| T1.1 | Product addition test | FR1.1, FR1.2 |
| T1.2 | Sales transaction test | FR2.1, FR2.3, FR2.4 |
| T1.3 | Report generation test | FR3.1 |
| T1.4 | Performance test | NFR1.1 |
| T1.5 | Security encryption test | NFR2.2 |
| T1.6 | Usability (language and touch) test | NFR3.1, NFR3.2 |

## 6.2 Validation Methods

- Unit testing
- Integration testing
- User acceptance testing
- Performance benchmarking
- Manual usability walkthroughs

---

# 7. Appendices

## 7.1 Assumptions

- Deployed in Windows desktop environment
- Minimum 4GB RAM
- Minimum 500MB free storage
- Display resolution 1280x720 or higher

## 7.2 Glossary

| Term | Definition |
|------|------------|
| SRS | Software Requirements Specification |
| UI | User Interface |
| XLSX | Microsoft Excel Format |
| PDF | Portable Document Format |
| CSV | Comma Separated Values |
| POS | Point of Sale |
| SKU | Stock Keeping Unit |

