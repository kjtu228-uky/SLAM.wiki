## Dynamic Registration in Canvas

SLAM supports Dynamic Registration in Canvas. Login to Canvas as a root admin and navigate to Admin > Developer Keys. Click on **+ Developer Key**, then choose **+ LTI Registration**.

The format for the Dynamic Registration Url is:

`<app_path>/connect.php`

Click **Continue**, then **Continue** again. You should see confirmation that SLAM was added. Click **Close**.

Canvas will continue with additional pages confirming the data to share and Placements detail. Click **Enable & Close**.

Make note of (copy) the number under the Details column for SLAM. You will need this number later. This is the Client ID.

## API Key

SLAM uses the Canvas API to makes changes to the availability of LTI apps within a course. On the Developer Keys page, click on **+ Developer Key** and choose **+ API Key**.

`Key Name: SLAM 1.3 API`

`Owner Email: Enter the email address of the person who will be responsible for administering SLAM.`

`Redirect URIs: <app_path>/oauth2response.php`

`Icon URL: <app_path>/images/icon50.png`

`Enforce Scopes: Enabled`

Search for "lti" and click the checkbox next to "LTI Registrations". (Note: probably need others, and fewer specific ones from this group, but this is a starting point)

Click **Save**. Click the toggle to enable the State for the SLAM 1.3 API key.

## Enable and configure the platform ##

Navigate to <app_path>/admin. Locate the Client ID corresponding to the LTI Developer Key added in Canvas and click the pencil icon on the right to edit the entry. Click the checkbox next to **Enabled**.

In the Properties text area, you will need to add the following values:

`api_url=<URL to your Canvas instance>`

`TOOL_ADMINS=<Canvas login for the user that will manage the selectable tools>`

`api_user_id=<Canvas login for the API user - see next section>`

`api_client_id=<Client ID from Canvas for SLAM 1.3 API>`

`api_client_secret=<Secret displayed when clicking Show Key for SLAM 1.3 API>`

## Install SLAM LTI App

The SLAM LTI app needs to be installed (presumably at the root level) so that users can use it to add other tools.

Login to Canvas as a root admin and navigate to Admin > Settings > Apps. Click on **View App Configurations**. Click **+ App**. For _Configuration Type_, choose "By Client ID". Enter/paste the number from the earlier Dynamic Registration step.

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