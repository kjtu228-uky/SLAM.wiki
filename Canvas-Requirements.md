## Dynamic Registration in Canvas

To use Dynamic Registration to add SLAM to Canvas, use the following URL.

`<app_path>/connect.php`

## SLAM User in Canvas

SLAM requires a user account in Canvas that can add and remove LTI apps from courses.

1. Create the SLAM user
    1. As a Canvas Admin, navigate to **People **section of the root account
    2. Click +People to add a new user
        * Full Name: **Self-service LTI App Manager**
        * Configure the user's Login, Email, and SIS ID
        * Notification of account creation is optional
3. Create the SLAM Role
    1. Navigate to Permissions &rarr; Account Roles
    2. Add a role **LTI App Manager**
    3. Select the following permissions:
        * Manage LTI (not sure this is correct for the new A&amp;E feature)
4. Add SLAM as an Account Admin
    1. Navigate to Settings &rarr; Admins
    2. Add the SLAM user with the SLAM Role
5. Act as the SLAM user and Authorize SLAM
    1. Navigate to a course and enable SLAM in the course Navigation
    2. Select SLAM from the course menu
    3. Click Authorize