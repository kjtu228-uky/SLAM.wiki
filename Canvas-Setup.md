## Dynamic Registration in Canvas

SLAM supports Dynamic Registration in Canvas. Login to Canvas as a root admin and navigate to Admin > Apps. Click on the **Manage** tab, then **Install a New App**. The **LTI Version** is 1.3 and the **Install Method** is Dynamic Registration.

The format for the Dynamic Registration URL is:

`<app_path>/connect.php`

Click **Next**. Confirm and read the app details, then click **Continue**. You should see a confirmation that the tool registration was successful. If there is an issue during installation, review the error and check the logs. Click **Close** to continue.

Confirm the requested permissions and click **Next**. Confirm the Data Sharing settings and click **Next**.

The Placements modal lets you change whether the SLAM Course Navigation placement is hidden by default. Click **Next**.

The Nickname modal lets you change the administrative nickname and placement text for SLAM. Click **Next**.

Review the Tool Icon URL. It should be `<app_path>/images/icon50.png`.

The final modal will give you a final opportunity to change the above settings. Click **Install App** when ready.

You may need to change the app to Available by clicking the pencil icon next to the "Add Exception" button.

## API Key

SLAM uses the Canvas API to makes changes to the availability of LTI apps within a course. Navigate to Admin > Developer Keys page, click on **+ Developer Key** and choose **+ API Key**.

`Key Name: SLAM 1.3 API`

`Owner Email: Enter the email address of the person who will be responsible for administering SLAM.`

`Redirect URIs: <app_path>/oauth2response.php`

`Icon URL: <app_path>/images/icon50.png`

`Enforce Scopes: Enabled`

### LTI Registrations
* GET | /api/v1/accounts/:account_id/lti_registrations
* GET | /api/v1/accounts/:account_id/lti_registrations/:id

### LTI ContextControls
* GET | /api/v1/accounts/:account_id/lti_registrations/:registration_id/controls
* POST | /api/v1/accounts/:current_account_id/lti_registrations/:registration_id/controls
* DELETE | /api/v1/accounts/:account_id/lti_registrations/:registration_id/controls/:id

Click **Save**.

Copy the API Key secret before clicking **Close**.

Click the toggle to enable the State for the SLAM 1.3 API key.

## SLAM User in Canvas

SLAM requires a user account in Canvas that can add and remove LTI apps from courses. It is **strongly** recommended that you create a specific user and role for LTI management, but it is possible to use any account that has the necessary permissions. Just be sure that the user account specified in the `api_user_id` is the one completing the Authorization steps further down the page.

1. Create the SLAM user
    1. As a Canvas Admin, navigate to **People** section of the root account
    2. Click +People to add a new user
        * Full Name: **Self-service LTI App Manager**
        * Configure the user's Login, Email, and SIS ID
        * Notification of account creation is optional
2. Create the SLAM Role
    1. Navigate to Permissions &rarr; Account Roles
    2. Add a role **LTI App Manager**
    3. Select the following permissions:
        * LTI Registrations - Manage
3. Add SLAM user as an Account Admin
    1. Navigate to Settings &rarr; Admins
    2. Add the SLAM user with the **LTI App Manager** Role
4. Add the SLAM user to a (test or development) course as a Teacher
    1. Navigate to the course
    2. Select **People** from the course menu
    3. Click **+ People**
    4. Find the SLAM user and select the Teacher role, then click **Next**
    5. Click **Add Users**

## Enable and configure the platform ##

Navigate to <app_path>/admin. Locate the Client ID corresponding to the LTI Developer Key added in Canvas and click the pencil icon on the right to edit the entry.

<img alt="A screenshot of the SLAM Platform Admin page" src="https://github.com/user-attachments/assets/d68d8bd8-efc9-468c-9abf-6fdde977d0dd" />

The Dynamic Registration process should setup most of the values you need, but there are two fields that require attention.

### Required Edits
You will need to ensure that the "Enabled" checkbox is checked for SLAM to work on the platform.

In the Properties text area, you will need to add the following values:

`tool_admins=<Canvas logins for the users that will manage the selectable tools (comma separated)>`

`api_url=<URL to your Canvas instance>`

`api_user_id=<Canvas login for the API user defined in the previous section>`

`api_client_id=<Client ID from Canvas for SLAM 1.3 API>`

`api_client_secret=<Secret copied when creating the API key above>`

It is possible for the tool_admins value to be modified by an existing tools_admin for the platform (such as the API user defined above and created in a later section). The api_user_id is the only one that can be used to authorize the app for the SLAM API and request a token.

The api_client_secret will be encrypted following the successful launch and authorization process. The generated tokens are also encrypted. If the api_client_secret needs to be changed, simply put the new unencrypted secret in the api_client_secret and it will get encrypted on the next launch and authorization.

### Other Fields
This table describes the other available fields. Again, you will probably not need to update any of these values in most scenarios.

| Name | Description |
|------|-------------|
| Name | Edit this value to be more descriptive of the specific platform |
| Platform ID | The platform's Platform ID |
| Client ID | The platform's Client ID |
| Deployment ID| The platform's Deployment ID |
| Authorization server ID | The platform's ID to use when making requests to its Authorization server |
| Authentication request URL | The platform's Authentication request endpoint |
| Access token URL | The platform's Access Token service endpoint |
| Public key | The platform's public key in PEM format |
| JSON webkey URL (jku) | The platform's endpoint for retrieving its public keys |
| Enable From | Date/time from which launch requests for this consumer key will be accepted (e.g. 1-Jul-2020 00:00) |
| Enable Until | Date/time until which launch requests for this consumer key will be accepted (e.g. 31-Jul-2020 23:59) |
| Protected? | Whether launch requests from this platform should only be accepted if the same GUID value is passed |
| Debug Mode? | Whether debug-level logging should be enabled for connections using this platform |

Click the **Update platform** button to save changes.

## Authorize the API Key ##

1. Act as the SLAM user (or login with the user defined by `api_user_id`) and Authorize SLAM
    1. Navigate to the course in which the SLAM user is a Teacher and enable SLAM in the course Navigation
    2. Select SLAM from the course menu
    3. Click Authorize
    4. __Optional:__ Click the gear icon in the top right corner
    5. __Optional:__ Add additional LTI Tool Admins (by login ID)
2. Remove SLAM user from the course
    1. Stop acting as the SLAM user
    2. Return to the course People menu
    3. Click the kabob (vertical ellipsis) to the right of the SLAM user
    4. Select **Remove From Course** and click OK

Once the above steps have been completed, any of the accounts defined by the `tool_admins` setting in the previous section (or added in Step 5) can configure the LTI tools to be managed by SLAM.