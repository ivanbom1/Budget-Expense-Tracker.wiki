# Backend Architecture - Detailed Code Explanation

## Project Structure

```
back_end/
├── app.py                    # Main Flask application & routes
├── routes/
│   ├── __init__.py
│   ├── userRoutes.py         # User endpoint definitions
│   └── pocketRoutes.py       # Pocket endpoint definitions
├── controllers/
│   ├── __init__.py
│   ├── userController.py     # User business logic
│   └── pocketController.py   # Pocket business logic
├── services/
│   ├── __init__.py
│   ├── userService.py        # User data operations
│   └── pocketService.py      # Pocket data operations
├── models/
│   ├── __init__.py
│   ├── userModel.py          # User data structure
│   └── pocketModel.py        # Pocket data structure
└── db/
    ├── __init__.py
    ├── db_config.py          # Database configuration
    └── db_connect.py         # Database connection & queries
```

---

## 1. Entry Point: app.py

**Purpose**: Register blueprints and start Flask server

```python
from flask import Flask
from back_end.routes.pocketRoutes import pocket_bp
from back_end.routes.userRoutes import user_routes

app = Flask(__name__)

# Register blueprints (groups of routes)
app.register_blueprint(pocket_bp)                        # /users/{id}/pockets routes
app.register_blueprint(user_routes, url_prefix='/users') # /users routes

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=5000)
```

**How it works**:
- Blueprints organize routes by feature (users, pockets)
- `url_prefix='/users'` means all user_routes start with `/users/`
- Pocket routes already include `/users/` in their path, so no prefix
- Server listens on port 5000 for all incoming requests

---

## 2. Routes Layer

### userRoutes.py - Endpoint Definitions

```python
from flask import Blueprint
from back_end.controllers.userController import UserController

user_routes = Blueprint("user_routes", __name__)

# GET /users/{id}
@user_routes.route("/<int:user_id>", methods=["GET"])
def get_user(user_id):
    return UserController.get_user(user_id)

# POST /users/
@user_routes.route("/", methods=["POST"])
def create_user():
    return UserController.create_user()

# GET /users/username/{username}
@user_routes.route("/username/<username>", methods=["GET"])
def get_user_by_username(username):
    return UserController.get_user_by_username(username)

# PUT /users/{id}
@user_routes.route("/<int:user_id>", methods=["PUT"])
def update_user(user_id):
    return UserController.update_user(user_id)

# DELETE /users/{id}
@user_routes.route("/<int:user_id>", methods=["DELETE"])
def delete_user(user_id):
    return UserController.delete_user(user_id)
```

**How it works**:
- `@user_routes.route()` decorator maps URL to function
- `<int:user_id>` = URL parameter (converted to integer)
- `<username>` = URL parameter (string)
- Function name doesn't matter; route path matters
- Each route calls corresponding controller method

**Important Note**: 
- `/username/<username>` MUST come BEFORE `/<int:user_id>`
- Otherwise Flask tries to match "username" as an integer and fails

### pocketRoutes.py - Nested Routes

```python
from flask import Blueprint
from back_end.controllers.pocketController import PocketController

pocket_bp = Blueprint('pocket', __name__)

# GET /users/{user_id}/pockets
@pocket_bp.route('/users/<int:user_id>/pockets', methods=['GET'])
def get_user_pockets(user_id):
    return PocketController.get_user_pockets(user_id)

# POST /users/{user_id}/pockets
@pocket_bp.route('/users/<int:user_id>/pockets', methods=['POST'])
def create_pocket(user_id):
    return PocketController.create_pocket(user_id)

# PUT /users/{user_id}/pockets/{pocket_id}
@pocket_bp.route('/users/<int:user_id>/pockets/<int:pocket_id>', methods=['PUT'])
def update_pocket(user_id, pocket_id):
    return PocketController.update_pocket(user_id, pocket_id)

# DELETE /users/{user_id}/pockets/{pocket_id}
@pocket_bp.route('/users/<int:user_id>/pockets/<int:pocket_id>', methods=['DELETE'])
def delete_pocket(user_id, pocket_id):
    return PocketController.delete_pocket(user_id, pocket_id)
```

**How it works**:
- Routes include full path with user_id
- Ensures pockets are only accessed through user context
- Both `user_id` and `pocket_id` extracted from URL
- Controllers verify pocket belongs to that user

---

## 3. Controllers Layer

**Purpose**: Handle HTTP requests, validate input, coordinate with services

```python
from flask import request, jsonify
from services.pocketService import PocketService


class PocketController:


    @staticmethod
    def get_pocket(pocket_id):

        pocket = PocketService.getPocketById(pocket_id)
        
        if pocket:
            return jsonify({"status": "success", "pocket": pocket.to_dict()}), 200
        return jsonify({"status": "error", "message": "Pocket not found"}), 404
    
    
    @staticmethod
    def get_user_pockets(user_id):

        pockets = PocketService.getPocketByUserId(user_id)
        
        if pockets:
            return jsonify({"status": "success", "pockets": [p.to_dict() for p in pockets]}), 200
        return jsonify({"status": "error", "message": "No pockets found"}), 404


    @staticmethod
    def create_pocket(user_id):
        try:
            data = request.get_json()
            print(f"Received data: {data}")
            print(f"User ID: {user_id}")
        
            if not data:
                return jsonify({"status": "error", "message": "Request body required"}), 400
        
            pocket = PocketService.createPocket(user_id, data)
            print(f"Created pocket: {pocket}")
        
            if pocket:
                return jsonify({"status": "success", "pocket": pocket.to_dict()}), 201
            return jsonify({"status": "error", "message": "Failed to create pocket"}), 400
        except Exception as e:
            print(f"Error creating pocket: {e}")
            import traceback
            traceback.print_exc()
            return jsonify({"status": "error", "message": str(e)}), 500


    @staticmethod
    def update_pocket(user_id, pocket_id):
        data = request.get_json()
        if not data:
            return jsonify({"status": "error", "message": "Request body required"}), 400
    
    # Verify pocket belongs to user
        pocket = PocketService.getPocketById(pocket_id)
        if not pocket or pocket.user_id != user_id:
            return jsonify({"status": "error", "message": "Pocket not found"}), 404
    
        updated_pocket = PocketService.updateById(pocket_id, data)
        if updated_pocket:
            return jsonify({"status": "success", "pocket": updated_pocket.to_dict()}), 200
        return jsonify({"status": "error", "message": "Failed to update pocket"}), 400


    @staticmethod
    def delete_pocket(user_id, pocket_id):
        try:
            # Verify pocket belongs to user
            pocket = PocketService.getPocketById(pocket_id)
            if not pocket or pocket.user_id != user_id:
                return jsonify({"status": "error", "message": "Pocket not found"}), 404
        
            PocketService.deleteById(pocket_id)
            return jsonify({"status": "success", "message": "Pocket deleted"}), 200
        except Exception as e:
            return jsonify({"status": "error", "message": str(e)}), 400
````

**How it works**:
- Pure Python functions with no web/HTTP logic
- `@staticmethod` = no instance needed
- Calls database layer for queries
- Returns Model objects or None
- Business logic lives here (validation, hashing, etc.)

**Key principles**:
- Reusable - can be called from anywhere
- Testable - no dependencies on Flask
- Focused - one service per entity

### pocketService.py

```python
from models.pocketModel import Pocket
from models.userModel import User

class PocketService:
    
    
    @staticmethod
    def getPocketById(id):
        try:
            pocket = Pocket.find_by_id(id)
            if pocket is None:
                return None
            return pocket
        
        except ValueError:
            print(f"Invalid pocket ID: {id}")
            return None
        
        except Exception as e:
            print(f"Database error: {e}")
            return None
        

    @staticmethod        
    def getPocketByUserId(user_id):
        try:
            pockets = Pocket.find_by_user(user_id)
            if pockets is None:
                return None
            return pockets
        
        except ValueError:
            print(f"Invalid user ID: {user_id}")
            return None
        
        except Exception as e:
            print(f"Database error: {e}")
            return None
        

    @staticmethod
    def createPocket(user_id, data):
        try:
            user = User.find_by_id(user_id)
            if not user:
                print(f"User {user_id} not found")
                return None

            if 'pocket_name' not in data or not data['pocket_name']:
                print("pocket_name is required")
                return None

            balance = data.get('balance', 0)
            if not isinstance(balance, (int, float)) or balance < 0:
                print("balance must be a non-negative number")
                return None

            goal = data.get('goal', 0)
            if goal and (not isinstance(goal, (int, float)) or goal < 0):
                print("goal must be a non-negative number")
                return None

            currency = data.get('currency')
            if currency and (not isinstance(currency, str) or len(currency) != 3):
                print("currency must be 3-letter code (e.g., USD)")
                return None

            new_pocket = Pocket.create(user_id, data)
            return new_pocket
            
        except Exception as e:
            print(f"Error creating pocket: {e}")
            return None

    
    @staticmethod
    def updateById(id, data):
        try:
            pocket = Pocket.find_by_id(id)
            if not pocket:
                print(f"Pocket {id} not found")
                return None

            if 'pocket_name' not in data or not data['pocket_name']:
                print("pocket_name is required")
                return None

            if data.get('balance') and not isinstance(data['balance'], (int, float)):
                print("balance must be a number")
                return None
            
            if data.get('goal') and not isinstance(data['goal'], (int, float)):
                print("goal must be a number")
                return None

            updated_pocket = Pocket.update(id, data)
            return updated_pocket
            
        except Exception as e:
            print(f"Error updating pocket: {e}")
            return None

    
    @staticmethod
    def deleteById(id):
        try:
            Pocket.delete(id)
            
        except Exception as e:
            print(f"Error deleting pocket: {e}")
```

---

## 5. Models Layer

**Purpose**: Define data structure, serialize to JSON

### pocketModel.py

```python
class Pocket:
    def __init__(self, id, user_id, pocket_name, description, balance, goal, currency):
        self.id = id
        self.user_id = user_id
        self.pocket_name = pocket_name
        self.description = description
        self.balance = float(balance)      # Ensure float
        self.goal = float(goal)            # Ensure float
        self.currency = currency
    
    table_name = "pockets"
    
    def to_dict(self):
        return {
            "id": self.id,
            "user_id": self.user_id,
            "pocket_name": self.pocket_name,
            "description": self.description,
            "balance": self.balance,
            "goal": self.goal,
            "currency": self.currency
        }
    
    @staticmethod
    def find_by_id(pocket_id):
        """Fetch single pocket"""
        from back_end.db.db_connect import Database
        
        sql = f"SELECT * FROM {Pocket.table_name} WHERE id=%s"
        result = Database.query(sql, (pocket_id,), one=True)
        
        if result:
            return Pocket(
                id=result[0],
                user_id=result[1],
                pocket_name=result[2],
                description=result[3],
                balance=result[4],
                goal=result[5],
                currency=result[6]
            )
        return None
```

---

## 6. Database Layer

### db_config.py

```python
class Config:
    DB_HOST = 'localhost'
    DB_NAME = 'budget_tracker'
    DB_USER = 'postgres'
    DB_PASSWORD = 'your_password'
    DB_PORT = 5432
```

### db_connect.py

```python
import psycopg2
from .db_config import Config

class Database:
    
    @staticmethod
    def query(sql, params=None, one=False):
        """SELECT queries - fetch data from database"""
        conn = psycopg2.connect(
            host=Config.DB_HOST,
            database=Config.DB_NAME,
            user=Config.DB_USER,
            password=Config.DB_PASSWORD,
            port=Config.DB_PORT
        )
        cur = conn.cursor()
        cur.execute(sql, params)
        
        # Fetch one row or all rows
        result = cur.fetchone() if one else cur.fetchall()
        
        cur.close()
        conn.close()
        return result
    
    @staticmethod
    def execute(sql, params=None):
        """INSERT/UPDATE/DELETE - modify database"""
        conn = psycopg2.connect(
            host=Config.DB_HOST,
            database=Config.DB_NAME,
            user=Config.DB_USER,
            password=Config.DB_PASSWORD,
            port=Config.DB_PORT
        )
        cur = conn.cursor()
        cur.execute(sql, params)
        conn.commit()  # Save changes
        
        # For INSERT ... RETURNING, fetch the result
        result = cur.fetchone() if "RETURNING" in sql else None
        
        cur.close()
        conn.close()
        return result
```

**How it works**:
- `query()` - SELECT (read-only, no commit needed)
- `execute()` - INSERT/UPDATE/DELETE (must commit)
- `one=True` - Fetch single row (faster)
- `one=False` - Fetch all rows (default)
- `RETURNING id` - Get inserted ID back

---

## Request Flow Example

### User Login (Frontend → Backend)

```
Frontend sends:
POST http://127.0.0.1:5000/users/username/snail2000

↓

Route Handler (userRoutes.py):
@user_routes.route("/username/<username>", methods=["GET"])
def get_user_by_username(username):
    return UserController.get_user_by_username(username)

↓

Controller (userController.py):
- Calls UserService.get_by_username(username)
- Checks if user exists
- Returns {"status": "success", "user": {...}}

↓

Service (userService.py):
- Executes SQL: SELECT * FROM users WHERE username=%s
- Calls Database.query()
- Returns User object or None

↓

Database Layer (db_connect.py):
- Connects to PostgreSQL
- Executes query
- Returns tuple: (id, username, email, password_hash)

↓

Model (userModel.py):
- Converts tuple to User object
- to_dict() converts to JSON

↓

Response sent to Frontend:
{
  "status": "success",
  "user": {
    "id": 24,
    "username": "snail2000",
    "email": "snail2000@gmail.com",
    "password": "scrypt:32768:8:1$..."
  }
}
```

---

## Key Patterns

### 1. Layered Architecture
```
Routes → Controllers → Services → Models → Database
  ↓         ↓            ↓         ↓         ↓
HTTP   Business    Data Ops   Structure  PostgreSQL
```

### 2. Separation of Concerns
- **Routes**: URL mapping only
- **Controllers**: HTTP logic + validation
- **Services**: Business rules + data ops
- **Models**: Data structure + serialization
- **Database**: SQL execution

### 3. Error Handling
```python
try:
    # Do something
except Exception as e:
    print(f"Error: {e}")
    return {"status": "error", "message": str(e)}, 500
```

### 4. Reusable Code
- Services can be called from multiple controllers
- Models handle both creation and serialization
- Database layer is agnostic to business logic

---

## Common Operations

### Create User
```
POST /users → create_user() → UserService.create(data) 
→ Database.execute(INSERT SQL) → User.find_by_id() 
→ to_dict() → Return JSON
```

### Get User by Username
```
GET /users/username/{username} → get_user_by_username() 
→ UserService.get_by_username() → Database.query() 
→ User object → to_dict() → Return JSON
```

### Create Pocket
```
POST /users/{id}/pockets → create_pocket() → PocketService.create() 
→ Database.execute(INSERT SQL) → Pocket.find_by_id() 
→ to_dict() → Return JSON
```

### Update Pocket
```
PUT /users/{id}/pockets/{pocket_id} → update_pocket() 
→ Verify ownership → PocketService.update() 
→ Database.execute(UPDATE SQL) → Pocket.find_by_id() 
→ to_dict() → Return JSON
```