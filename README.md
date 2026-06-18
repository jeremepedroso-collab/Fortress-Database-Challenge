# Application: The Fortress Database Challenge

## Application Chosen
Online Banking System

### Sensitive Data Stored
- User passwords
- Account numbers
- Transaction history
- Customer personal information
- Account balances

| Data State | Security Control Implemented | Justification |
|-------------|-----------------------------|---------------|
| At-Rest (The Vault) | AES-256 database encryption and bcrypt password hashing | Sensitive data remains unreadable even if the database is stolen. |
| In-Transit (The Secure Tunnel) | TLS/SSL with certificate verification | Data transmitted between the application and database is encrypted and protected from interception. |
| In-Process (The Clean Room) | Parameterized Queries (Prepared Statements) | Prevents SQL Injection attacks by treating user input as data instead of executable commands. |

### Data-at-Rest
Information stored in the database is protected using AES-256 encryption and secure password hashing.

### Data-in-Transit
All communication between the application and database uses TLS/SSL encryption with certificate verification.

### Data-in-Process
Prepared statements are used for every database interaction to prevent SQL Injection attacks.

