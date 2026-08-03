# Bank Account Simulation
This repository contains a simple Python project simulating a bank account (`bankacc.ipynb`). It demonstrates fundamental Object-Oriented Programming (OOP) concepts in Python.
## Description
The project consists of a Python Jupyter Notebook that defines an `Account` class (Compte Bancaire). The class allows you to manage a bank account with basic operations such as:
- **Depositing money** (`depot`)
- **Withdrawing money** (`retirer`)
- **Checking the account balance** (`verifier_balance`)
## Features
- **Account Initialization**: Create a new bank account with an account number, initial balance, and account holder's name.
- **Deposits**: Add a positive amount to the account balance. Includes validation to prevent negative or zero deposits.
- **Withdrawals**: Subtract a positive amount from the balance. Includes validation for sufficient funds and prevents negative or zero withdrawals.
- **Balance Inquiry**: View the current balance and account holder details.
## How to Run
1. Make sure you have Python and [Jupyter Notebook](https://jupyter.org/) installed.
2. Clone this repository or download the `bankacc.ipynb` file.
3. Open a terminal or command prompt and navigate to the folder containing the file.
4. Run `jupyter notebook` or `jupyter lab` to open the notebook interface in your browser.
5. Open `bankacc.ipynb` and run the cells to see the output.
## Code Example
```python
# Create an account instance
mon_compte = Account(
    numero_compte="0020256",
    balance=1000.0,
    titulaire="Rm Rm"
)
# Check balance
mon_compte.verifier_balance() # Output: Solde du compte [0020256] - Rm Rm : 1000.0€
# Make a deposit
mon_compte.depot(500)         # Output: Dépôt de 500€ effectué. Nouveau solde : 1500.0€
# Make a withdrawal
mon_compte.retirer(41)        # Output: Retrait de 41€ effectué. Nouveau solde : 1459.0€
```
## Language
The code, variable names, and comments in the notebook are written in French.
