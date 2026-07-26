Bank Account Management System
==============================

This project contains two parts:

1. A browser-based presentation home page.
2. A C++ console program that implements the real banking logic.

Project Files
-------------
index.html
style.css
app.js
images/bank.png
build.bat
main.cpp
Account.h
Account.cpp
SavingsAccount.h
SavingsAccount.cpp
CurrentAccount.h
CurrentAccount.cpp

How to Run the Home Page
------------------------
Open index.html in any modern browser.

The home page supports:
- Create Savings Account
- Create Current Account
- Deposit
- Withdraw
- Transfer
- Add Interest
- Show Details
- Transaction History

How to Compile the C++ Program
------------------------------
Open a terminal in this folder and run:

build.bat

Or compile manually with:

g++ main.cpp Account.cpp SavingsAccount.cpp CurrentAccount.cpp -o bank.exe

Then run:

.\bank.exe

Note: If g++ is not recognized, install MinGW-w64 or another C++ compiler and add it to PATH.

Example Test
------------
1. Create Savings Account
2. Enter Number: 101
3. Name: Shiva
4. Balance: 5000
5. Interest: 5
6. Deposit 1000
7. Withdraw 3000
8. Show Transaction History

Expected transaction history includes:
Deposited 1000.00
Withdrawn 3000.00

OOP Concepts Demonstrated
-------------------------
Inheritance:
SavingsAccount and CurrentAccount inherit from Account.

Polymorphism:
Virtual functions such as deposit, withdraw and showDetails are called using Account pointers.

Encapsulation:
Data members are protected and accessed through member functions.

Abstraction:
The Account base class provides a common banking interface while derived classes add specialized behavior.
