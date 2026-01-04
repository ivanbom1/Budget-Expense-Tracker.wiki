**This application uses PostgreSQL as its primary database, accessed through the psycopg2 library.**

## PostgreSQL Requirements:
- PostgreSQL: version 12 or higher
- A running PostgreSQL server (local or managed)
- A database user with read/write permissions

## Creating the Database
- Using the **command line**: createdb expense_tracker
- Using **psql**: CREATE DATABASE budget_tracker;
Then run [expense_tracker_db_setup.sql](https://github.com/ivanbom1/Budget-Expense-Tracker/blob/main/back_end/db/expense_tracker_db_setup.sql) file to create required tables.

## Database Connection Configuration
### 1. Create a .env file in the project root:

FLASK_ENV=development
FLASK_APP=app.py
DB_HOST=localhost
DB_NAME=expense_tracker
DB_USER=username
DB_PASSWORD=1234
DB_PORT=5432(default)

### 2. Verifying the Database Setup

After starting the application:
- Register a user
- Create a budget or expense




