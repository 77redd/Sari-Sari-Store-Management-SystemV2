# Sari-Sari Store Management System

**A Java-Based Application for Automatic Inventory and Sales Management**

Developed in partial fulfillment of the requirements for **OOP 101 – Object-Oriented Programming**, Computer Science Department, **Batangas State University – The National Engineering University (Alangilan Campus)**, 1st Semester, AY 2026–2027.

**Group 1 · IT-2101** · Instructor: Mr. Jayson Abratique

---

## Table of Contents

1. [Project Description](#project-description)
2. [Problem Being Addressed](#problem-being-addressed)
3. [Project Objectives](#project-objectives)
4. [Target Users](#target-users)
5. [Main Features](#main-features)
6. [Technologies Used](#technologies-used)
7. [Team Members and Roles](#team-members-and-roles)
8. [OOP Concepts Demonstrated](#oop-concepts-demonstrated)
9. [Instructions for Running the Program](#instructions-for-running-the-program)
10. [Sample Screenshots](#sample-screenshots)
11. [Known Limitations](#known-limitations)
12. [Future Improvements](#future-improvements)
13. [Project Contributors](#project-contributors)

---

## Project Description

The Sari-Sari Store Management System is an offline, console-based Java application for small neighborhood stores. It replaces the notebook ("listahan") that many store owners use to track products, sales, and customer credit.

The system lets the **Owner** manage products and stock, record expenses, view sales and profit reports, and manage cashier accounts. The **Cashier** handles day-to-day selling through a point-of-sale (POS) screen. All records are saved to local CSV files, so data stays intact after the program is closed. On first run, the system comes pre-loaded with 75 common sari-sari store products across five categories so it can be used right away.

---

## Problem Being Addressed

Many small businesses, especially sari-sari stores, still record inventory and sales by hand in notebooks. This leads to:

- **Inaccurate records:** Totals, change, and stock counts are computed by hand and are easy to get wrong.
- **Unnoticed stock shortages:** Without an up-to-date stock count, owners only find out an item is gone when a customer asks for it.
- **Hard-to-track utang (credit):** Customer debts and partial payments are scattered across pages, which causes disputes and lost income.
- **No clear view of profit:** Owners cannot easily tell whether the business is earning more or less than before, or how expenses affect profit.

Solving these problems helps store owners organize daily operations, reduce losses, and make better business decisions.

---

## Project Objectives

### General Objective

To develop a Java-based Sari-Sari Store Management System that helps small business owners manage their products, monitor inventory, record sales, track customer debts, and generate sales reports to improve business operations and support better financial decision-making.

### Specific Objectives

1. Develop a **Product Management** feature that allows store owners to add, edit, delete, and view product information.
2. Develop an **Inventory Management** feature that allows store owners to monitor stock levels and identify products that need restocking.
3. Develop a **Sales Management** feature that records customer purchases, automatically calculates the total amount, and deducts sold products from inventory.
4. Develop a **Sales Reporting** feature that displays total sales, transaction history, and business performance, including whether profit is increasing or decreasing over a selected period.
5. Develop a **Product Search** feature that allows users to find products by name or product ID.
6. Develop a **Customer Utang Management** feature that records customer debts, tracks partial or full payments, and monitors remaining balances.

---

## Target Users

| Target User | How They Use the System |
|---|---|
| **Store Owner / Manager** | Full access: adds, edits, deletes, and searches products; restocks inventory and monitors low-stock items; records sales and expenses; views sales and profit reports and compares periods; manages customer utang; manages cashier accounts. |
| **Cashier / Staff** | Sales-related access: records purchases through the POS, checks product prices and stock, accepts cash, card, e-wallet, or utang payments, prints receipts, and records utang payments. |
| **Utang (Credit) Customer** | Does not use the system directly. The owner or cashier records the customer's credit purchases, payments, and remaining balance. |

---

## Main Features

- **User Login & Role-Based Access:** Separate Owner and Cashier accounts with their own menus and permissions. The Owner can add, remove, and reset passwords for cashier accounts.
- **Product Management:** Add, edit, delete, and view products (ID, name, category, buying price, selling price, stock). Comes with 75 pre-loaded products in 5 categories: Food & Canned Goods, Beverages, Snacks & Biscuits, Condiments & Cooking, and Toiletries & Household.
- **Inventory Management:** Restock products and view automatic low-stock alerts (stock of 10 or fewer).
- **Product Search:** Find products by product ID or by part of the name.
- **Point-of-Sale (POS):** Build a cart, view or remove items, and check stock before each item is added. Pay by **Cash** (with automatic change), **Card**, **E-Wallet**, or **Utang**. Stock is deducted only after payment succeeds, and a receipt is generated.
- **Customer Utang Ledger:** Register customers, charge purchases to their credit, accept partial or full payments, and view remaining balances and customers with unpaid debts.
- **Expense Tracking:** Record store expenses (rent, utilities, supplies, etc.) with category and date.
- **Sales & Profit Reports:** Reports for today, this month, or a custom date range showing total sales, cost of goods, gross profit, expenses, and net profit. Includes a this-month vs last-month comparison showing whether profit went up or down, and a list of all sales transactions.
- **Persistent File Storage:** All products, sales, expenses, customers, and users are loaded from and saved to CSV files in `data/`. Corrupted rows are skipped and the original file is backed up instead of crashing the program.
- **Input Validation:** Invalid numbers, empty fields, wrong dates, insufficient stock, and insufficient payments are caught and explained, so the program never crashes on bad input.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| **Java (JDK 17 or newer)** | Main programming language. Uses only the standard library (`java.base`), with no third-party libraries. |
| **Java Collections (`ArrayList`, `List`)** | Dynamic storage of products, sales, customers, expenses, and users |
| **`java.math.BigDecimal`** | Accurate money calculations for sales, payments, and profit |
| **`java.time`** | Sale dates, expense dates, and report date ranges |
| **CSV files** | Local, offline data storage handled by `FileHandler` |
| **`jar` and `jpackage`** | Packaging the program into a standalone Windows `.exe` with a bundled Java runtime |
| **Git & GitHub** | Version control, collaboration, and distributing the `.exe` through GitHub Releases |

---

## Team Members and Roles

| Name | SR-Code | Role | Responsibilities |
|---|---|---|---|
| Almazan, Rexzell Dave | 25-01753 | Lead Programmer | Implements Java classes, methods, and OOP features; integrates modules |
| Arellano, Andrey A. | 25-02276 | Documentation | Maintains the README, testing documentation, and screenshots; checks application functionality |
| Dalisay, Lance A. | 25-09264 | System Design Lead | Develops system requirements, class designs, UML diagrams, and overall application structure |
| Mago, Dwayne Daniel D. | 25-01992 | Project Leader | Coordinates tasks, monitors deadlines, communicates with the instructor, and leads team meetings |

---

## OOP Concepts Demonstrated


### Encapsulation

All model classes (`Product`, `Customer`, `User`, `Sales`, `SaleItem`, `Payment`, `Expense`) keep their fields `private` and expose them only through getters and controlled methods. For example, `Product` validates every setter (no empty names, no negative prices or stock), and `addStock()` and `reduceStock()` reject invalid quantities. `Customer` balances can only change through `addUtang()` and `payUtang()`.

### Inheritance

`User` is the parent class for `Owner` and `Cashier`. Both inherit the shared user ID, username, password, login check (`checkPassword()`), and CSV saving. Each role adds only its own behavior.

### Abstraction

- **Abstract class:** `User` is `abstract` and declares `showMenu()`, `getRolePermissions()`, `canManageInventory()`, `canViewProfitReports()`, and `canManageUsers()` without implementing them.
- **Interface:** `Payable` defines `calculateTotal()` for anything with a money total.
- **Hidden complexity:** Manager classes hide the details of stock checking, payment processing, profit computation, and file handling behind simple methods such as `processPayment()`, `generateReport()`, and `FileHandler.saveAll()`.

### Polymorphism

- **Method overriding:** `Owner` and `Cashier` each override `showMenu()` and `getRolePermissions()`. `Main` calls `currentUser.showMenu()` and the correct menu appears based on the actual object type (dynamic method dispatch).
- **Interface-based:** `Sales`, `SaleItem`, and `Expense` all implement `Payable.calculateTotal()` differently. A sale sums its items, an item multiplies price by quantity, and an expense returns its amount.
- **Factory method:** `User.fromCSV()` returns either an `Owner` or a `Cashier` depending on the saved role.

### Exception Handling

Custom checked exceptions, `InvalidInputException` and `InsufficientStockException`, are thrown by the managers and caught in `Main` with `try-catch`, so errors display a message instead of crashing. Safe input helpers (`getIntInput()`, `getDoubleInput()`, `getDateInput()`) catch `NumberFormatException` and `DateTimeParseException` and ask again.

### Collections and Arrays

Each manager stores its records in an `ArrayList`, which grows and shrinks as products, sales, customers, and users are added or removed. Arrays are used for the seed data and CSV parsing (`String.split()`).

---

## Instructions for Running the Program

### Option 1: Download the Windows .exe (no Java needed)

1. Download **[SariSariStore.zip](https://github.com/77redd/Sari-Sari-Store-Management-SystemV2/releases/latest/download/SariSariStore.zip)** from the [Releases page](https://github.com/77redd/Sari-Sari-Store-Management-SystemV2/releases).
2. Right-click the zip and choose **Extract All...** Do not run the program from inside the zip, or your records will not be saved.
3. Open the extracted `SariSariStore` folder and double-click **`RunStore.bat`** (or `SariSariStore.exe`).

A Java runtime is bundled, so nothing else needs to be installed. Records are saved in a `data\` folder next to the `.exe`.

> Windows SmartScreen may warn that the app is from an unknown publisher because it is not signed. Click **More info**, then **Run anyway**.

### Option 2: Run from Source (JDK 17 or newer)

From the project root folder:

```bash
javac -d bin src/Main.java src/models/*.java src/managers/*.java src/util/*.java
java -cp bin Main
```

On Windows, you can also double-click `RunStore.bat` in the project root. It compiles and runs the source automatically.

### Default Accounts

On first run, the following accounts are created:

| Role | Username | Password |
|---|---|---|
| Owner | `admin` | `admin123` |
| Cashier | `cashier` | `1234` |

### Quick Guide

1. Choose **1. Login** and enter a username and password.
2. **Owner menu:** manage products, restock, make a sale, manage utang, record expenses, view reports, manage cashiers.
3. **Cashier menu:** make a sale, check product price and stock, record utang payments.
4. **New Sale:** type a product ID or name, enter the quantity, then type `p` to pay (`v` view cart, `r` remove item, `x` cancel).
5. Choose **Logout** or **Exit & Save**. Data is also saved automatically on every logout.

### Project Structure

```text
Sari-Sari-Store-Management-SystemV2/
├── src/
│   ├── Main.java                        # Entry point, login, role menus, safe input helpers
│   ├── models/                          # Core data entities & OOP hierarchy
│   │   ├── Payable.java                 # Interface: calculateTotal()
│   │   ├── User.java                    # Abstract base class
│   │   ├── Owner.java                   # extends User
│   │   ├── Cashier.java                 # extends User
│   │   ├── Product.java
│   │   ├── Sales.java
│   │   ├── SaleItem.java
│   │   ├── Payment.java
│   │   ├── Expense.java
│   │   └── Customer.java
│   ├── managers/                        # Business logic & ArrayList controllers
│   │   ├── InventoryManager.java
│   │   ├── SalesManager.java
│   │   ├── SalesReportManager.java
│   │   ├── CustomerManager.java
│   │   └── UserManager.java
│   └── util/
│       ├── FileHandler.java             # CSV loading and saving
│       ├── InvalidInputException.java
│       └── InsufficientStockException.java
├── data/                                # CSV records (created on first run)
├── docs/
│   ├── OOPFINALPROJECT.pdf              # Project guidelines & proposal
│   └── UML-Diagram.png                  # Class diagram
├── screenshot/                          # Screenshots PDF and selected figures
├── RunStore.bat                         # Windows launcher
└── README.md
```

---

## Sample Screenshots

The complete set of 19 figures with descriptions is in **[Screenshots_Sari-Sari-Store-Management.pdf](screenshot/Screenshots_Sari-Sari-Store-Management.pdf)**. Selected figures are shown below, using the same figure numbers.

| Figure 2. Owner Login and Owner Menu | Figure 8. Restock and Low-Stock Alerts |
|---|---|
| ![Owner login and owner menu](screenshot/figure-02-owner-menu.png) | ![Low-stock alerts and restocking a product](screenshot/figure-08-restock.png) |

| Figure 9. New Sale (POS) | Figure 10. Payment and Sales Receipt |
|---|---|
| ![Building the cart in a new sale](screenshot/figure-09-new-sale.png) | ![Cash payment and sales receipt](screenshot/figure-10-receipt.png) |

| Figure 11. Register Customer (Utang) | Figure 15. Sales and Profit Report |
|---|---|
| ![Registering a customer for utang](screenshot/figure-11-register-customer.png) | ![Sales and profit report for this month](screenshot/figure-15-profit-report.png) |

---

## Known Limitations

1. **Offline and single-device only:** Runs locally with no internet access or cloud syncing, and only one person can use it at a time.
2. **Local file storage only:** Uses CSV files instead of a database server such as MySQL. Commas, semicolons, and `|` characters in names are replaced with spaces when saving.
3. **Manual data entry only:** Products are entered by keyboard. Barcode scanners and thermal receipt printers are not supported.
4. **In-app alerts only:** Low-stock warnings and utang balances appear only inside the program, with no SMS or email notifications.
5. **Basic user authentication:** Simple Owner/Cashier login with no password recovery or multi-factor authentication. Passwords are stored as plain text in `data/users.csv`.
6. **Console interface only:** There is no graphical user interface.
7. **No best-selling products report or utang payment history:** Reports show totals and transactions, but not the top-selling items. Utang payments update the balance but are not kept as a separate history.
8. **Windows-only `.exe`:** The packaged build runs on 64-bit Windows. Other systems must run from source.

---

## Future Improvements

- Add a graphical user interface (JavaFX or Swing).
- Move data storage to a database (SQLite or MySQL) for multi-user access and safer records.
- Add a best-selling products report and charts for sales trends.
- Keep a full utang payment history per customer and print statements of account.
- Hash stored passwords and add password recovery.
- Support barcode scanners and receipt printers.
- Send low-stock and utang reminders by SMS or email.
- Add product discounts, promos, and supplier and purchase-order tracking.
- Add data backup and restore, and export reports to PDF or Excel.

---

## Project Contributors

| Name | GitHub |
|---|---|
| Almazan, Rexzell Dave | [@77redd](https://github.com/77redd) |
| Arellano, Andrey A. | [@25-02276-cloud](https://github.com/25-02276-cloud) |
| Dalisay, Lance A. | [@synerror1331-ai](https://github.com/synerror1331-ai) |
| Mago, Dwayne Daniel D. | [@dwaynedanielmago29-ui](https://github.com/dwaynedanielmago29-ui) |

**Instructor:** Mr. Jayson Abratique, OOP 101 – Object-Oriented Programming
