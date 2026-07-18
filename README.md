# Bank Account Project

A simple Python program that simulates basic bank account operations using object-oriented programming (OOP). This project demonstrates how to use classes and methods to manage a bank account's balance through deposits, withdrawals, and balance checks.

## Features

- **Deposit funds** — add money to the account balance
- **Withdraw funds** — subtract money from the account balance, with a built-in check to prevent withdrawing more than the available balance
- **Check balance** — view the current account balance at any time

## Class Overview

The `Account` class has the following attributes:

- `account_number` (string)
- `account_balance` (float)
- `account_holder` (string)

And the following methods:

- `deposit(amount)` — adds the given amount to the account balance
- `withdraw(amount)` — subtracts the given amount from the balance, only if sufficient funds are available
- `check_balance()` — returns the current account balance

## How to Run

Make sure you have Python installed, then run:

```bash
python bank_account.py
```

## Example Output
