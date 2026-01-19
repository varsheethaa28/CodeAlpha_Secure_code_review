# Secure Coding Review – Task 3

## Description
This project demonstrates a secure coding review by identifying
vulnerabilities in a login system and fixing them using secure practices.

## Vulnerable Code
- Uses direct user input in SQL query
- Allows SQL Injection attacks
- Passwords are handled in plain text

## Identified Vulnerabilities
1. SQL Injection (High Risk)
2. Plain text password handling

## Secure Fixes
- Used parameterized queries
- Implemented password hashing using SHA-256
- Prevented direct user input concatenation

## Tools Used
- Python
- SQLite
- hashlib library

## Conclusion
Secure coding practices help prevent unauthorized access and
protect sensitive user data.
