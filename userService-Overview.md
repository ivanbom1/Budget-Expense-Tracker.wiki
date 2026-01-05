# User Service

## Overview
The **UserService** layer handles business logic related to users and acts as an intermediary
between controllers and the User model. It validates input data, handles errors, and delegates
database operations to the User model, keeping controllers clean and maintainable.

---

##  Contents
- [User Retrieval](#user-retrieval)
- [User Creation](#user-creation)
- [User Update](#user-update)
- [User Deletion](#user-deletion)
- [Utility Operations](#utility-operations)
- [Design Decisions](#design-decisions)
- [Summary](#summary)

---

## User Retrieval

### get_all_by_users()
- Retrieves all users from the database.
- Delegates the operation to `User.find_all()`.
- Returns `None` if an error occurs.

---

### get_by_user_id(user_id)
- Fetches a single user by their unique ID.
- Uses `User.find_by_id(user_id)`.
- Returns `None` if the user is not found or an error occurs.

---

### get_by_username(username)
- Retrieves a user using their username.
- Delegates the lookup to `User.getByUsername(username)`.
- Commonly used during authentication and validation.

---

## User Creation

### createUser(data)
- Validates required fields: `username`, `email`, and `password`.
- Prevents user creation if required data is missing.
- Delegates secure user creation to `User.create(data)`.
- Returns the created user object or `None` if validation fails.
<img width="1464" height="497" alt="image" src="https://github.com/user-attachments/assets/c19671b4-0437-45e5-8c79-97e8aa822a5b" />


---

## User Update

### update_user(user_id, data)
- Verifies that the user exists before attempting an update.
- Delegates update logic to `User.update(user_id, data)`.
- Returns the updated user object.
- Returns `None` if the user does not exist or an error occurs.
<img width="975" height="446" alt="image" src="https://github.com/user-attachments/assets/222f0169-2754-406e-a289-a04bd43c6f06" />


---

## User Deletion

### delete_user(user_id)
- Deletes a user record using the user ID.
- Delegates deletion to `User.delete(user_id)`.
- Returns `True` on success or `None` if an error occurs.
<img width="871" height="285" alt="image" src="https://github.com/user-attachments/assets/c4335c1b-67af-4915-b6e3-d8f8677f25ce" />


---

## Utility Operations

### count_user()
- Returns the total number of users in the system.
- Delegates counting logic to `User.count()`.
- Useful for administrative dashboards and analytics.

---

## Design Decisions
- Centralizes user-related business logic in a dedicated service layer.
- Prevents controllers from directly accessing model or database logic.
- Improves readability, maintainability, and testability.
- Follows a layered architecture: **Controller → Service → Model → Database**.

---

## Summary
The UserService provides a structured and reliable interface for managing user-related operations.
By handling validation, error management, and coordination with the User model, it ensures
consistent business logic and clean separation of concerns throughout the application.

---


