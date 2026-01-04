# User Controller Documentation

## 1) What this file does
This file handles the logic for Users. It sits between the website (Routes) and the database (Service).
It receives data, checks if it's correct (like missing passwords), and then sends it to the Service file to be saved.

## 2) How it works
* **Responses:** Every function returns a simple JSON message so the frontend knows what happened:
    * **Success:** `{"status": "success", "user": ...}`
    * **Error:** `{"status": "error", "message": "..."}`
* **Safety:** I added `try/except` blocks to every function so the server doesn't crash if there is an error.

## 3) The Functions
### 1. create_user (Register)
* **What it does:** Creates a new user account.
* **What it needs:** A JSON with `username`, `email`, and `password`.
* **Returns:** A success message (201) or an error if fields are missing (400).

### 2. get_user
* **What it does:** Finds a user by their ID.
* **What it needs:** The `user_id` number.
* **Returns:** The user's details or a "Not Found" error.

### 3. get_all_users
* **What it does:** Gets a list of every user in the database.

### 4. update_user
* **What it does:** Updates user info (like changing a password).
* **What it needs:** The `user_id` and the new data.

### 5. delete_user
* **What it does:** Deletes a user account permanently.

<img width="1151" height="976" alt="Screenshot 2026-01-05 011531" src="https://github.com/user-attachments/assets/8aecc2c9-0366-4f9f-bec2-68446158acf0" />
<img width="1263" height="497" alt="Screenshot 2026-01-05 011639" src="https://github.com/user-attachments/assets/003536ce-2d86-4909-9390-f42cec30a662" />