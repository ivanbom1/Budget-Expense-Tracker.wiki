```mermaid
graph TB
    subgraph Client["🖥️ Frontend (Port 3000)"]
        Browser["Web Browser"]
        Templates["Templates<br/>• auth.html<br/>• dashboard.html<br/>• pocket_detail.html<br/>• base.html• main.html<br/>"]
        Frontend["Flask Frontend App<br/>app.py"]
        Session["Session Management<br/>User Auth"]
    end
    
    subgraph API["🔌 Backend API (Port 5000)"]
        Backend["Flask Backend<br/>app.py"]
        UserRoutes["User Routes<br/>• GET /users/:id<br/>• POST /users<br/>• PUT /users/:id<br/>• DELETE /users/:id<br/>• GET /users/username/:username"]
        PocketRoutes["Pocket Routes<br/>• GET /users/:id/pockets<br/>• POST /users/:id/pockets<br/>• PUT /users/:id/pockets/:id<br/>• DELETE /users/:id/pockets/:id"]
        UserController["User Controller<br/>get_user()<br/>create_user()<br/>update_user()<br/>delete_user()"]
        PocketController["Pocket Controller<br/>get_user_pockets()<br/>create_pocket()<br/>update_pocket()<br/>delete_pocket()"]
        UserService["User Service<br/>get_by_id()<br/>get_by_username()<br/>create()<br/>update_user()"]
        PocketService["Pocket Service<br/>create()<br/>update()<br/>delete()"]
        UserModel["User Model<br/>id, username<br/>email, password"]
        PocketModel["Pocket Model<br/>id, user_id<br/>pocket_name, goal<br/>balance, currency"]
    end
    
    subgraph Database["💾 Database"]
        PostgreSQL["PostgreSQL<br/>users table<br/>pockets table"]
        DBConnect["Database Connection<br/>db_connect.py"]
    end
    
    Browser -->|HTTP Requests| Frontend
    Frontend -->|Renders Templates| Templates
    Templates -->|Display| Browser
    Frontend -->|API Calls| Backend
    Backend -->|Routes| UserRoutes
    Backend -->|Routes| PocketRoutes
    UserRoutes -->|Calls| UserController
    PocketRoutes -->|Calls| PocketController
    UserController -->|Uses| UserService
    PocketController -->|Uses| PocketService
    UserService -->|Uses| UserModel
    PocketService -->|Uses| PocketModel
    UserModel -->|Query/Execute| DBConnect
    PocketModel -->|Query/Execute| DBConnect
    DBConnect -->|SQL| PostgreSQL
    
    Frontend -->|Store Session| Session
    Session -->|Verify Auth| UserController
```