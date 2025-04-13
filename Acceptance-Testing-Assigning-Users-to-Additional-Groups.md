# User Story: Assigning Users to Additional Groups

As an admin, I want to assign users to additional groups beyond the default ones, so that users can have the correct access and permissions for their role. [#XX]

- When a new account is created, the system should automatically assign the user to three default groups.
- Admins should have the ability to assign the user to one or more additional groups after account creation.
- The interface should provide a clear and secure way for admins to search for a user and modify their group memberships.

**Risk:** Medium  
**Priority:** High  

## Acceptance Criteria:

- A newly created user is automatically assigned to the three default groups.
- Admin can access a user management interface.
- Admin can select a user and view their current group memberships.
- Admin can add the user to additional groups using a dropdown or multi-select interface.
- Changes are saved and reflected immediately in the user's profile.
- The system validates that only admins can perform this action.
- A success message confirms the update; failure shows an appropriate error.

**Test:** Success
