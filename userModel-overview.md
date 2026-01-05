## OVERVIEW
The **User model** represents application users and encapsulates all database operations related to user accounts.
It follows a model-layer pattern where database access logic is centralised and reusable across services and routes.
This model interacts with PostgreSQL through a custom Database helper class and handles user creation, retrieval, updates, deletion, and authentication-related operations.

***
## Database and Security

<img width="1273" height="124" alt="Screenshot 2026-01-04 233031" src="https://github.com/user-attachments/assets/44d8c4a8-c8ef-4678-834c-66ad4c24d602" />

Database: Custom database utility used to execute SQL queries.
generate_password_hash, check_password_hash: Used to securely hash and verify user passwords.


***
## User Retrieval Methods
 ** ###1. find_all()**

Fetches all users from the database.
Converts each database row into a User object.
Returns an empty list if no users exist.

** ###2. find_by_id(user_id)**

Retrieves a single user by ID.
Returns None if the user does not exist.

** ###3. find_by_email(email)**
** ###4. find_by_username(username)**
** ###5. getByUsername(username)**

Used to fetch users by unique fields.
Helpful for validation during registration and login.
Prevents duplicate usernames or emails.

***
## User Creation

<img width="431" height="87" alt="image" src="https://github.com/user-attachments/assets/4365dbb9-cc25-4f5e-8a3c-14e0ebdea883" />

Validates that the username and email are unique.
Hashes the password before storing it in the database.
Inserts the new user into the database and returns a fully populated User object.
Returns None if validation fails or an error occurs.

**Security Note:**
Passwords are never stored in plain text. Hashing is handled using Werkzeug’s secure hashing functions.

***
## User Update
<img width="897" height="93" alt="image" src="https://github.com/user-attachments/assets/c1fe0079-b463-45be-86b8-e61adb4b5a12" />

Dynamically builds the SQL UPDATE statement based on provided fields.
Allows partial updates (e.g., update only email or password).
Automatically hashes passwords if they are updated.
Returns the updated User object.


***
## User Deletetion
<img width="382" height="89" alt="image" src="https://github.com/user-attachments/assets/c1cdfedf-a0b3-47fe-b74f-1f8ddfcba6d8" />

Removes the user record from the database using the user ID.
Returns True after successful deletion.


***


** ##Methods**

**###1. count()**

Returns the total number of users in the database.
Useful for admin dashboards or sanity checks.

**###2. to_dict()**

Converts a User object into a dictionary.
Used for JSON responses or API outputs.

***
## Password Verification

<img width="615" height="33" alt="image" src="https://github.com/user-attachments/assets/3758bdf7-ef11-48fc-85ad-00fc54ba7c4d" />

Compares a plain-text password with the stored hashed password.
Used during login authentication.
Returns True if the password is valid, otherwise False.

***

