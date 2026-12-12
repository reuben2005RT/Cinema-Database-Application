CS 310 Final Project
Multi-Threaded Shared Bank Account Application
by: Reuben Thomas


This project is a multi-threaded client-server banking system written in Java 17.
Multiple clients can connect to a central server and access the same shared bank account. Clients can deposit money, withdraw money, check the balance, and disconnect.
Synchronization:
The BankAccount class uses synchronized methods to prevent race conditions when multiple clients attempt to access or modify the account balance at the same time.

Classes:
1. BankAccount.java
   Stores the shared account balance and synchronized methods.

2. BankServer.java
   Starts the server and creates the shared account.

3. ClientHandler.java
   Creates a separate thread for each connected client.

4. BankClient.java
   Allows users to connect and send banking commands.

How to Compile:

javac acount/*.java

How to Run:

Terminal 1:
java acount.BankServer

Terminal 2:
java acount.BankClient

Open additional terminals and run more BankClient instances to demonstrate multiple users sharing the same account.

Commands:
DEPOSIT amount
WITHDRAW amount
BALANCE
EXIT
