# 🏧 Simple ATM System

## 📌 Project Description
The **Simple ATM System** is a Python command-line application that simulates the basic functions of an Automated Teller Machine (ATM). Users can check their account balance, deposit money, withdraw funds, and exit the application through an interactive menu.

This project is designed for beginners to practice Python programming concepts such as variables, loops, conditional statements, functions, and user input handling.

---

## ✨ Features
- 💰 Check account balance
- ➕ Deposit money
- ➖ Withdraw money
- 🚫 Prevent withdrawals that exceed the available balance
- ✅ Validate deposit and withdrawal amounts
- 📋 Easy-to-use menu interface
- 🔄 Continue performing transactions until the user exits

---

## 🛠️ Technologies Used
- Python 3

---

## 📂 Project Structure

```
SimpleATMSystem/
│
├── simple_atm.py
├── README.md
└── LICENSE (Optional)
```

---

## ▶️ How to Run

### 1. Install Python
Download Python from:

https://www.python.org/downloads/

### 2. Clone the Repository

```bash
git clone https://github.com/your-username/simple-atm-system.git
```

### 3. Navigate to the Project Folder

```bash
cd simple-atm-system
```

### 4. Run the Program

```bash
python simple_atm.py
```

---

## 💻 Example Output

```
========== SIMPLE ATM SYSTEM ==========

1. Check Balance
2. Deposit Money
3. Withdraw Money
4. Exit

Choose an option: 1

Current Balance: R1000.00
```

### Deposit Example

```
Choose an option: 2

Enter amount to deposit: R500

Deposit successful!

Current Balance: R1500.00
```

### Withdrawal Example

```
Choose an option: 3

Enter amount to withdraw: R300

Withdrawal successful!

Current Balance: R1200.00
```

### Insufficient Funds

```
Choose an option: 3

Enter amount to withdraw: R5000

Insufficient funds.

Current Balance: R1200.00
```

---

## 📚 Concepts Covered
- Variables
- User Input
- If/Else Statements
- While Loops
- Functions
- Arithmetic Operations
- Input Validation
- Menu-Driven Programs

---

## ⚠️ Limitations
- Account information is not saved after closing the program.
- Only one user account is supported.
- No PIN authentication.
- No transaction history.
- Data is stored only while the program is running.

---

## 🚀 Future Improvements
- 🔐 PIN authentication
- 👤 Multiple user accounts
- 💾 Save account data to files or a database
- 📜 Transaction history
- 💳 Money transfers between accounts
- 📈 Mini account statement
- 🖥️ Graphical User Interface (Tkinter)
- 🌐 Web-based ATM system
- 📱 Mobile application version

---

## 🎯 Learning Objectives

This project helps you learn:

- Python fundamentals
- Menu-driven programming
- Conditional statements
- Loops
- Functions
- Input validation
- Basic banking system logic

---

## 👨‍💻 Author

Created by **Your Name**

GitHub: https://github.com/your-username

---

## 📄 License

This project is licensed under the **MIT License**.

---

## ⭐ Support

If you found this project helpful, consider giving it a **⭐ Star** on GitHub!

Happy Coding! 🚀
