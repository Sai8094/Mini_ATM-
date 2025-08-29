# 🏧 Mini ATM in Java

## 📌 Overview
This project simulates a **Mini ATM Machine** in Java.  
Users log in with a **PIN**, then perform operations like **check balance, withdraw, and deposit**.  
It demonstrates **Encapsulation, Abstraction, and Classes & Objects** using only arrays.


## 🛠 Features
- Maximum **5 users** supported.
- Each user has:
  - **PIN** (for authentication)  
  - **Balance** (initially predefined)  
- Operations available:
  - ✅ **Check Balance**
  - 💵 **Withdraw Money** (prevents overdraft)
  - 💰 **Deposit Money**
- Secure access with **PIN validation**.
- Tracks **failed login attempts**.

## 🏗 Design
- **User (Class)**  
  - Fields: `pin`, `balance`  
  - Methods: `validatePin()`, `deposit()`, `withdraw()`, `getBalance()`  
- **ATM (Class)**  
  - Holds an array of max **5 users**.  
  - Methods to login and perform operations.  
- **Main (Simulation Class)**  
  - Provides menu-driven interface for testing.  

## 📚 OOP Concepts Used
- **Encapsulation** → PIN and balance kept private, accessed via methods.  
- **Abstraction** → ATM hides internal PIN validation & balance update logic.  
- **Classes & Objects** → Separate `User`, `ATM`, and `Main` classes.  

