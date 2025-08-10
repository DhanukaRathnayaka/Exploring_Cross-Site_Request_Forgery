# Exploring Cross-Site Request Forgery (CSRF) Lab

This project is a simple Flask web application designed to demonstrate Cross-Site Request Forgery (CSRF) vulnerabilities and protections. It includes both secure and insecure implementations, as well as example exploit pages.

## Features
- User authentication (login/logout)
- Profile management (update email)
- Password change functionality
- CSRF protection using Flask-WTF
- Example CSRF attack pages (in the `exploit/` folder)

## Folder Structure
```
app.py                  # Main Flask application
requirements.txt        # Python dependencies
static/css/style.css    # CSS styles
templates/              # HTML templates for the app
exploit/                # Example CSRF attack HTML files
```

## Setup Instructions
1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Run the application:**
   ```bash
   python app.py
   ```
   The app will start on [http://127.0.0.1:3000](http://127.0.0.1:3000).

3. **Default Users:**
   - `admin` / `secret`
   - `user1` / `pass123`

## Demonstrating CSRF
- Open the app and log in as a user.
- In another browser tab, open one of the HTML files in the `exploit/` folder (e.g., `exploit_password.html`).
- Observe how a CSRF attack can change your password or email if CSRF protection is not enabled.

## CSRF Protection
- The app uses Flask-WTF to add CSRF tokens to forms.
- Try removing or disabling CSRF protection in `app.py` to see the difference.

## License
This project is for educational purposes only.
