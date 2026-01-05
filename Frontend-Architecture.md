# Web Browser
User interface where users interact with login, dashboard, and pocket management

## Flask Frontend App (app.py)
Route handlers for auth, dashboard, pocket operations
Request handlers that process user actions

## Templates Engine (Jinja2)
auth.html - Login/SignUp forms
dashboard.html - Pocket grid and creation form
pocket_detail.html - Edit/Delete pocket
base.html - Base styling and structure
main.html - Main page

## Session Management:
1. Stores user_id and username
2. @login_required decorator protects routes

## API Client
* Makes HTTP requests to backend API
* User authentication endpoints
* Pocket CRUD operations


```mermaid
graph TB
    subgraph Frontend["🖥️ Frontend Architecture (Port 3000)"]
        subgraph Browser["Web Browser"]
            UserUI["User Interface<br/>Login/Dashboard/Pockets"]
        end
        
        subgraph FlaskApp["Flask Frontend App<br/>app.py"]
            Routes["Route Handlers<br/>• /auth<br/>• /dashboard<br/>• /pocket/:id<br/>• /pocket/create<br/>• /logout"]
            Handlers["Request Handlers<br/>auth()<br/>dashboard()<br/>pocket_detail()<br/>create_pocket()"]
        end
        
        subgraph Templates["Template Engine<br/>Jinja2 Templates<br/>"]
            AuthHTML["auth.html<br/>Login/SignUp Form"]
            DashHTML["dashboard.html<br/>Pocket Grid<br/>Create Form"]
            PocketHTML["pocket_detail.html<br/>Edit Pocket<br/>Delete Pocket"]
            BaseHTML["base.html<br/>Base Styles<br/>CSS Framework"]
        end
        
        subgraph Session["Session Management"]
            UserSession["User Session<br/>user_id<br/>username"]
            LoginRequired["@login_required<br/>Decorator"]
        end
        
        subgraph APIClient["API Client<br/>requests library"]
            AuthAPI["POST /users/username/:name<br/>POST /users/<br/>GET /users/:id"]
            PocketAPI["GET /users/:id/pockets<br/>POST /pockets<br/>PUT /pockets/:id<br/>DELETE /pockets/:id"]
        end
        
        subgraph Styling["Styling<br/>CSS & Bootstrap"]
            DarkTheme["Dark Theme<br/>• Sidebar Navigation<br/>• Gradient Cards<br/>• Responsive Grid"]
        end
    end
    
    
    UserUI -->|User Actions| Routes
    Routes -->|Map to| Handlers
    Handlers -->|Render| Templates
    Templates -->|Extends| BaseHTML
    AuthHTML -->|Styles| Styling
    DashHTML -->|Styles| Styling
    PocketHTML -->|Styles| Styling
    Handlers -->|Check Auth| LoginRequired
    LoginRequired -->|Verify| UserSession
    Handlers -->|HTTP Calls| APIClient
    AuthAPI -->|Request| Backend
    PocketAPI -->|Request| Backend
    Templates -->|Display| UserUI
    
    style Frontend fill:#1e293b,stroke:#3b82f6,stroke-width:2px,color:#fff
    style Browser fill:#0f172a,stroke:#60a5fa,color:#fff
    style FlaskApp fill:#0f172a,stroke:#60a5fa,color:#fff
    style Templates fill:#0f172a,stroke:#60a5fa,color:#fff
    style Session fill:#0f172a,stroke:#60a5fa,color:#fff
    style APIClient fill:#0f172a,stroke:#60a5fa,color:#fff
    style Styling fill:#0f172a,stroke:#60a5fa,color:#fff
    style Backend fill:#1e293b,stroke:#ef4444,stroke-width:2px,color:#fff

