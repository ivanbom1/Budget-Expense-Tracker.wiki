# Frontend Architecture - Detailed Explanation

## Overview
Your frontend is a Flask-based server-side rendered application. It serves HTML templates with embedded Jinja2 logic and handles session management through Flask's built-in session system.

### Page Flow
1. Auth Page ([auth.html](https://github.com/ivanbom1/Budget-Expense-Tracker/wiki/Authentification-Page))
Route: **/auth** (GET/POST)

Flow:
1. User sees login/signup toggle form
2. On submit, Flask app receives form data via POST
3. app.py → auth() function validates credentials
4. Makes HTTP request to backend API (http://127.0.0.1:5000/users/username/{username})
5. If credentials match, stores user_id and username in Flask session
6. Redirects to **/dashboard**


### Error Handling: Displays error message if login fails (invalid username/password)

2. Dashboard Page (dashboard.html)
Route: **/dashboard** (protected by @login_required)

Flow:
1. User must be authenticated (checked by decorator)
2. Flask fetches pockets: GET **/users/{user_id}/pockets** from backend
3. Renders pocket grid with all user's pockets
4. Each pocket card is clickable link to **/pocket/{pocket_id**}
5. Create pocket form at top sends POST to **/pocket/create**

Components Used:
* Sidebar (navigation)
* Pocket cards (grid layout)
* Create form (inputs, select dropdown)

### 3. Pocket Detail Page (pocket_detail.html)
Route: **/pocket/{pocket_id}** (protected)

Flow:
1. Fetches single pocket from backend
2. Displays edit form with pocket name, goal, balance, currency
3. PUT request to **/pocket/{pocket_id}/** update on form submit
4. DELETE button sends POST to **/pocket/{pocket_id}/** delete


## Session Management
User Login → Flask Session Created
├─ user_id: stored in session
├─ username: stored in session
└─ @login_required decorator checks this on every protected route

User logs out → Session cleared
└─ Redirects to **/auth**

## Template Rendering with Jinja2
Flask app.py → render_template('dashboard.html', pockets=pockets, error=error)

Jinja2 processes:
1.   {% for pocket in pockets %}  ← loops through data
2.     {{ pocket.pocket_name }}   ← displays values
3.     {% if pocket.goal > 0 %}   ← conditional logic
4.   {% endfor %}
5. HTML sent to browser

Templates extend base.html which provides:
* Global CSS (dark theme, styles)
* Sidebar HTML
* Form inputs
* Error message styling

## Component Structure

### Pages (Full page renders):
* auth.html - Login/SignUp
* dashboard.html - Main app
* pocket_detail.html - Pocket editor

### Components (embedded in pages)
* Sidebar (in all pages)
* Header (in dashboard & pocket_detail)
* PocketCard (grid in dashboard)
* Form inputs (in auth, dashboard, pocket_detail)

_No component prop passing - everything is rendered directly in the template. This is server-side rendering, not component-based like React._

### Styling Strategy:
* base.html - Global dark theme, CSS variables
* Inline styles - Some custom styling per page
* Responsive grid - grid-template-columns: repeat(auto-fill, minmax(300px, 1fr))
* Hover effects - Box shadows, color changes on pocket cards

## Security
* @login_required decorator - Protects routes from unauthenticated access
* Session-based auth - Server stores who's logged in
* No exposed passwords - Backend hashes passwords with werkzeug.security python package
* User isolation - Can only access/modify own pockets (backend enforces)

```mermaid
graph TB
    subgraph FrontendApp["📱 Frontend Code Structure"]
        subgraph PageLayer["Pages - Route Views"]
            AuthPage["auth.html<br/><br/>Login Page<br/>SignUp Page<br/>Form handling<br/>Error display<br/>"]
            DashboardPage["dashboard.html<br/><br/>Pocket Grid<br/>Create Form<br/>Navigation<br/>Session check<br/>"]
            PocketDetailPage["pocket_detail.html<br/><br/>Edit Pocket<br/>Delete Pocket<br/>Back navigation<br/>Form submission<br/>"]
        end
        
        subgraph ComponentLayer["Components - Reusable UI"]
            Sidebar["Sidebar<br/><br/>Navigation links<br/>User menu<br/>Logout button<br/>"]
            Header["Header<br/><br/>Page title<br/>Back button<br/>Breadcrumbs<br/>"]
            PocketCard["Pocket Card<br/><br/>Display name<br/>Progress bar<br/>Balance/Goal<br/>Percentage<br/>"]
            Form["Form Components<br/><br/>Input fields<br/>Select dropdown<br/>Submit button<br/>"]
        end
        
        subgraph ServiceLayer["API Client"]
            APIClient["API Client<br/><br/>Base URL config<br/>HTTP methods<br/>Error handling<br/>Request Response<br/>"]
        end
        
        subgraph StateLayer["State Management<br/>Flask Sessions"]
            SessionState["Session Store<br/><br/>user_id<br/>username<br/>auth token<br/>"]
            TemplateContext["Template Context<br/><br/>pockets list<br/>error messages<br/>user data<br/>"]
        end
        
        subgraph UtilLayer["Utilities & Helpers"]
            Formatting["Formatting<br/><br/>Currency symbols<br/>Number rounding<br/>Date formatting<br/>"]
            Validation["Validation<br/><br/>Form validation<br/>Input checking<br/>Error handling<br/>"]
            Constants["Constants<br/><br/>API endpoints<br/>Currency list<br/>Config values<br/>"]
        end
        
        subgraph StylingLayer["Styling & Theme"]
            BaseCSS["base.html<br/><br/>Global styles<br/>CSS variables<br/>Dark theme<br/>"]
            ComponentStyles["Component Styles<br/><br/>Cards<br/>Buttons<br/>Inputs<br/>"]
            Responsive["Responsive Design<br/><br/>Grid layout<br/>Flexbox<br/>Media queries<br/>"]
        end
    end
    
    subgraph FlaskApp["🔌 Flask Backend"]
        Routes["Route Handlers<br/>app.py"]
    end
    
    AuthPage -->|HTTP Requests| APIClient
    DashboardPage -->|HTTP Requests| APIClient
    PocketDetailPage -->|HTTP Requests| APIClient
    APIClient -->|API Calls| Routes
    
    AuthPage -->|Contains| Form
    DashboardPage -->|Contains| Sidebar
    DashboardPage -->|Contains| Header
    DashboardPage -->|Contains| PocketCard
    PocketDetailPage -->|Contains| Header
    PocketDetailPage -->|Contains| Form
    
    AuthPage -->|Store| SessionState
    DashboardPage -->|Check| SessionState
    PocketDetailPage -->|Check| SessionState
    
    AuthPage -->|Render with| TemplateContext
    DashboardPage -->|Render with| TemplateContext
    PocketDetailPage -->|Render with| TemplateContext
    
    AuthPage -->|Uses| Validation
    Form -->|Uses| Validation
    
    PocketCard -->|Uses| Formatting
    Form -->|Uses| Constants
    
    AuthPage -->|Styled by| BaseCSS
    DashboardPage -->|Styled by| BaseCSS
    PocketDetailPage -->|Styled by| BaseCSS
    
    Sidebar -->|Styled by| ComponentStyles
    Header -->|Styled by| ComponentStyles
    PocketCard -->|Styled by| ComponentStyles
    Form -->|Styled by| ComponentStyles
    
    DashboardPage -->|Responsive| Responsive
    
    style PageLayer fill:#0f172a,stroke:#3b82f6,stroke-width:2px,color:#fff
    style ComponentLayer fill:#0f172a,stroke:#60a5fa,color:#fff
    style ServiceLayer fill:#0f172a,stroke:#f97316,color:#fff
    style StateLayer fill:#0f172a,stroke:#10b981,color:#fff
    style UtilLayer fill:#0f172a,stroke:#8b5cf6,color:#fff
    style StylingLayer fill:#0f172a,stroke:#ec4899,color:#fff
    style FrontendApp fill:#1e293b,stroke:#e2e8f0,stroke-width:2px,color:#fff
    style FlaskApp fill:#1e293b,stroke:#ef4444,stroke-width:2px,color:#fff