# User Story: Logging into Account

As a user, I want to log into my account securely, so that I can access my personal dashboard.[#19]
- The login system should provide authentication using a valid email and password combination. The system should verify credentials and redirect the user to a personalized dashboard view upon successful login. Invalid login attempts should be handled gracefully with a clear error message.
### Risk: Low
### Priority: High 

# Acceptance Criteria:
- User enters a valid email and password in the login form.
- The system authenticates the credentials.
- Upon success, user is redirected to their personal dashboard.
- If credentials are incorrect, an error message is shown.
- Password input should be hidden/obscured for security.

**Test**: Success 
