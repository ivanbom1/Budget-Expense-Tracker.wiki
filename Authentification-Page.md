Authentification Page Documentation
What It Does
A single page with two tabs: one for Login and one for Sign Up. Users can switch between them without leaving the page. This provides a seamless authentication experience where users don't need to navigate to different pages.

***

File Type
Flask template file (uses Jinja2 syntax with .html extension)
Location: Should be saved in your templates/ folder

***

Main Parts
1. HTML Structure
<img width="782" height="862" alt="Screenshot 2026-01-05 005017" src="https://github.com/user-attachments/assets/b3c792c2-2ff0-4979-bce3-8ffebcebc5ae" />

2. CSS Styling
Main Elements
* auth-container: Full-height page with centered content
* auth-box: Main card (max 420px wide, dark gradient, rounded corners)
* logo: 60x60px blue gradient box containing emoji
* tab-buttons: Container for tab navigation
* tab-btn: Tab button (gray when inactive, blue when active)
* form-group: Wraps each label + input pair
<img width="840" height="276" alt="Screenshot 2026-01-05 005116" src="https://github.com/user-attachments/assets/956201c9-7158-4e71-aa8f-2e599c2633b6" />


How Forms Show/Hide
All forms have display: none by default
Forms with .active class become visible
JavaScript controls which form shows
<img width="610" height="36" alt="Screenshot 2026-01-05 005325" src="https://github.com/user-attachments/assets/e701037e-b9d1-4905-9d54-6c4b07f3a939" />
<img width="699" height="530" alt="Screenshot 2026-01-05 005440" src="https://github.com/user-attachments/assets/123f1669-31d3-4a5d-a692-8f5494577f4b" />



3. JavaScript Function
switchTab(tab)
Purpose: Switches between login and sign up forms
How it works:
1. Removes .active from all tabs and forms
2. Adds .active to selected tab and form
3. Updates button styling
When it runs:
* User clicks "Login" tab
* User clicks "Sign Up" tab

***


How The Page Works
### Page Load
1. Login tab is active by default
1. Login form is visible
1. Sign up form is hidden
### Switching Tabs
1. When user clicks a tab button:
1. JavaScript hides current form
1. JavaScript shows selected form
1. Tab button styling updates
### Form Submission
Login Flow
1. User enters username and password
1. Clicks "Login" button
1. POST request sent to Flask with:
* > is_login: "true"
* > username: user input
* > password: user input
1. Flask authenticates user
1. Success: redirect to dashboard
1. Failure: show error message
Sign Up Flow
1. User enters username, email, and password
1. Clicks "Sign Up" button
1. POST request sent to Flask with:
* > is_login: "false"
* > username: user input
* > email: user input
* > password: user input
Flask creates new user
Success: redirect to dashboard
Failure: show error message


Backend Integration
Flask Route Example
@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        is_login = request.form.get('is_login') == 'true'
        username = request.form.get('username')
        password = request.form.get('password')
        
        if is_login:
            # Handle login
            user = authenticate(username, password)
            if user:
                return redirect('/dashboard')
            return render_template('login.html', error="Invalid credentials")
        else:
            # Handle sign up
            email = request.form.get('email')
            create_user(username, email, password)
            return redirect('/dashboard')
    
    return render_template('login.html', error=None)

Form Data Sent
### Login Form:
* > is_login: "true"
* > username: text
* > password: text
### Sign Up Form:
* > is_login: "false"
* > username: text
* > email: text
* > password: text

***


Error Handling
### How It Works
1. Backend passes error variable to template
1. Template checks: {% if error %}
1. If error exists, displays red error message at top
1. User can fix input and resubmit
### Example Errors:
* > "Invalid password"
* > "User not found"
* > "Email already registered"
<img width="673" height="458" alt="Screenshot 2026-01-05 005759" src="https://github.com/user-attachments/assets/197c4cc6-a165-4dcd-8b52-77624f1ad1ce" />

***


## Required Files
### Dependencies
* > base.html: Parent template with base styles
* > CSS classes from base: .btn, .btn-primary, .error
* > Browser: Modern browser with JavaScript enabled
### Project Structure
your-project/
├── app.py
├── templates/
│   ├── base.html
│   └── login.html  ← This file
└── static/

***


## Key Features
### Security
* > Password masking (type="password")
* > Required fields on all inputs
* > Email format validation
* > POST method (data not in URL)
### User Experience
* > No page reload when switching tabs
* > Clear visual feedback on active tab
* > Error messages when needed
* > Works on mobile and desktop
### Design
* > Dark theme with gradients
* > Smooth transitions
* > Centered layout
* > Maximum width for readability

***

## Summary
This template provides a modern, dual-purpose authentication page that handles both login and registration in a single interface with tab-based navigation.
