# 🏦 Bank Management System (Full User & Client Management)

An advanced C++ console application that provides a complete banking management solution. This system is designed with a hierarchical structure, allowing administrators to manage both bank clients and system users with a sophisticated bitmask permission system.

---

## 🔒 Admin Access (Default Credentials)
To access the full features of the system including User Management and Permissions, use:
- **Username:** nmtcode
- **Password:** 1234

---

## 🌟 Key Features

### 🔐 Advanced Permission System (Bitmask)
- **Granular Control:** Uses Bitwise operations (AND, OR, NOT) to manage user access.
- **Efficient Storage:** All permissions for a user are stored as a single integer value in the database.
- **Security:** Each menu option (Transactions, Manage Users, etc.) checks the user's bitmask before granting access.

### 👥 Client Management
- **Full CRUD operations:** View, Add, Delete, Update, and Find clients.
- **Client Details:** Manage Account Number, PIN, Name, Phone, and Balance.

### 💰 Transactions System
- **Deposit & Withdraw:** Handle financial operations with balance validation.
- **Total Balances:** View a summary of all assets held by the bank.

---

## 🖥️ System Flow & Menus

### 1️⃣ Main Menu
- [1] Show Client List.
- [2] Add New Client.
- [3] Delete Client.
- [4] Update Client Info.
- [5] Find Client.
- [6] Transactions.
- [7] Manage Users.
- [8] Logout.

---

## 📂 Database Structure (File Handling)
The system operates using two main text files as flat-file databases:
1. Clients.txt: Stores banking clients' data.
2. Users.txt: Stores system operators' data and their Bitmask permission values.

Data is parsed using the "#//#" delimiter for efficient record management.

---

## 🛠️ Technical Stack
- **Language:** C++
- **Permission Logic:** Bitmasking & Bitwise Operations.
- **Architecture:** Procedural/Modular Programming with Structs & Vectors.
- **Storage:** File streams (fstream) for data persistence.

---

## 📦 Setup & Execution
1. Clone the repository:
   git clone https://github.com/nmtcode/Bank_Management_System_User_Management.git

2. Compile:
   g++ main.cpp -o BankSystem

3. Run:
   ./BankSystem

---

## ☕ Support
If you find this system useful for your C++ learning journey, feel free to give it a ⭐!

- Developer: Nawaf Al-Mawri (https://nmtcode.github.io/Nawaf_AlMawri/)
- LinkedIn: NMTCODE
- Email: NAWAFALMAWRI1@GMAIL.COM

---
Developed with precision by NMTCODE 🚀