
## API Structure
* User endpoints (CRUD + username lookup)
* Pocket endpoints (CRUD operations)
* Route handlers mapping requests

## Controllers
* Business logic layer
* Handle HTTP requests
* Coordinate with services
* Return JSON responses

## Services
* Data operations
* Business rules
* Database interactions
* Reusable logic

## Validation Strategy
* Input validation (fields, types, formats)
* Business validation (user exists, ownership)
* Auth decorator for protected routes

## Models
* Data structure definition
* to_dict() for JSON serialization
* Database mapping

## Error Handling
* Try-catch blocks around operations
* Standard JSON error responses
* HTTP status codes (200, 201, 400, 404, 500)
* Logging with print() and traceback

```mermaid
graph TB
    subgraph Backend["🔌 Backend Architecture (Port 5000)"]
        subgraph APILayer["API Structure - REST Endpoints"]
            UserAPI["User Endpoints<br/><br/>GET /users/:id<br/>GET /users/username/:username<br/>POST /users<br/>PUT /users/:id<br/>DELETE /users/:id<br/>"]
            PocketAPI["Pocket Endpoints<br/><br/>GET /users/:id/pockets<br/>POST /users/:id/pockets<br/>PUT /users/:id/pockets/:id<br/>DELETE /users/:id/pockets/:id<br/>"]
            Routes["Route Handlers<br/><br/>userRoutes.py<br/>pocketRoutes.py<br/>"]
        end
        
        subgraph ControllerLayer["Controllers - Business Logic"]
            UserCtrl["UserController<br/><br/>get_user()<br/>get_user_by_username()<br/>create_user()<br/>update_user()<br/>delete_user()<br/>"]
            PocketCtrl["PocketController<br/><br/>get_user_pockets()<br/>create_pocket()<br/>update_pocket()<br/>delete_pocket()<br/>"]
        end
        
        subgraph ServiceLayer["Services - Data Operations"]
            UserSvc["UserService<br/><br/>get_by_id()<br/><br/>get_by_username()<br/><br/>create()<br/><br/>update_user()<br/>"]
            PocketSvc["PocketService<br/><br/>create()<br/><br/>update()<br/><br/>delete()<br/>"]
        end
        
        subgraph ValidationLayer["Validation Strategy"]
            InputVal["Input Validation<br/><br/>• Check required fields<br/>• Type checking<br/>• Length validation<br/>• Email format<br/>• Password strength<br/>"]
            BusinessVal["Business Validation<br/><br/>• User exists<br/>• Pocket belongs to user<br/>• Unique email/username<br/>• Valid currency<br/>"]
            Decorator["@login_required<br/>Auth Decorator<br/>"]
        end
        
        subgraph ModelLayer["Models - Data Structure"]
            UserModel["User Model<br/><br/>id<br/>username<br/>email<br/>password<br/>to_dict()<br/>"]
            PocketModel["Pocket Model<br/><br/>id<br/>user_id<br/>pocket_name<br/>goal<br/>balance<br/>currency<br/>to_dict()<br/>"]
        end
        
        subgraph DatabaseLayer["Database Layer"]
            Database["Database Connection<br/>db_connect.py<br/>query()<br/>execute()"]
            PostgreSQL["PostgreSQL<br/>users table<br/>pockets table"]
        end
        
        subgraph ErrorHandling["Error Handling Strategy"]
            TryCatch["Try-Catch Blocks<br/><br/>Exception Handling<br/>"]
            ErrorResponse["Standard Responses<br/><br/>{status, message}<br/>"]
            HTTPStatus["HTTP Status Codes<br/><br/>200 Success<br/>201 Created<br/>400 Bad Request<br/>404 Not Found<br/>500 Server Error<br/>"]
            Logging["Logging<br/><br/>print() debugging<br/>traceback output<br/>"]
        end
    end
    
    subgraph Client["📱 Client Request"]
        Request["HTTP Request<br/>Headers + Body"]
    end
    
    Request -->|HTTP| Routes
    Routes -->|Route to| UserAPI
    Routes -->|Route to| PocketAPI
    UserAPI -->|Call| UserCtrl
    PocketAPI -->|Call| PocketCtrl
    UserCtrl -->|Validate| InputVal
    PocketCtrl -->|Validate| InputVal
    UserCtrl -->|Check Auth| Decorator
    PocketCtrl -->|Check Auth| Decorator
    UserCtrl -->|Business Logic| BusinessVal
    PocketCtrl -->|Business Logic| BusinessVal
    UserCtrl -->|Use| UserSvc
    PocketCtrl -->|Use| PocketSvc
    UserSvc -->|Operate on| UserModel
    PocketSvc -->|Operate on| PocketModel
    UserSvc -->|Query| Database
    PocketSvc -->|Query| Database
    Database -->|SQL| PostgreSQL
    
    UserCtrl -->|Exception| TryCatch
    PocketCtrl -->|Exception| TryCatch
    TryCatch -->|Generate| ErrorResponse
    ErrorResponse -->|Return| HTTPStatus
    TryCatch -->|Record| Logging
    
    ErrorResponse -->|JSON Response| Client
    
    style Backend fill:#1e293b,stroke:#ef4444,stroke-width:2px,color:#fff
    style APILayer fill:#0f172a,stroke:#f97316,color:#fff
    style ControllerLayer fill:#0f172a,stroke:#f97316,color:#fff
    style ServiceLayer fill:#0f172a,stroke:#f97316,color:#fff
    style ValidationLayer fill:#0f172a,stroke:#10b981,color:#fff
    style ModelLayer fill:#0f172a,stroke:#f97316,color:#fff
    style DatabaseLayer fill:#0f172a,stroke:#f97316,color:#fff
    style ErrorHandling fill:#0f172a,stroke:#ef4444,color:#fff