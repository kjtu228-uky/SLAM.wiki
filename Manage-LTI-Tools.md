## The SLAM Tools Admin Page

Users who are defined as Tool Admins can access the admin pages by clicking on the gear icon in the top right corner of SLAM. Start by navigating to a course where SLAM is available. If the gear icon is not present, the current user is not recognized as a Tool Admin.

<img alt="A screenshot pointing to the gear icon used to access the Tools Admin page" src="https://github.com/user-attachments/assets/4c220a06-fe8b-44dc-aa16-0f23c36dc1b2" />

The gear/settings icon will navigate to the Tools Admin page.

<img alt="SLAM Tool Admin Platform Settings" src="https://github.com/user-attachments/assets/e21e7d13-2b16-40ef-8769-3724f70451d3" />

As you navigate the admin pages, you will be able to return to SLAM using the breadcrumbs at the top of the page. If you make changes in this page, the _Update_ button will be enabled and you will see a notification that there are unsaved changes.

### Tool Admins
Existing tool admins (including the API user) can add and remove other tool admins by their login ID. Type the login ID followed by tab, space, or Enter. Click the _Update_ button to save changes.

### Tool List Header
The Tool List Header field is for you to enter instructions or other relevant information that instructors may need. For example, you may want to indicate that support for external tools is not provided by your institution, or provide contact information if an instructor wants to add an app to a course that is not available in SLAM. Set these values per your needs, then click the _Update_ button.

### LTI Apps
The bottom part of the page will display the list of all LTI Registrations that exist in your Canvas environment. If a tool is highlighted green, Teachers will be able to use SLAM to add the tool to their course. To update the SLAM-specific configuration of a tool (including whether the app is visible to Teachers), click the pencil icon to the right of the tool.

Note that you cannot modify the configurations of the apps themselves within SLAM; you must do that from the regular Canvas Admin Apps menu.

## Tool Configuration
The Tool Configuration page lets you configure how SLAM treats the tool. You cannot use this page to configure the tool settings within Canvas. After making changes to any of the details, be sure to click the _Update_ button to save the changes. Clicking the _Cancel_ button will reload the saved configuration. Click the gear icon in the top right corner to return to the Tools Admin page with the list of tools.

<img alt="SLAM Tool Editor page" src="https://github.com/user-attachments/assets/805e878d-5281-42a6-8b10-ed4f3c3f3808" />


### Visible
The **Visible** toggle is what determines whether instructors will be able to see this tool in SLAM and add it to their course. If the toggle is on, the tool will be visible for instructors to turn on.

### Support Info
This information will be displayed to the instructor beneath the tool's name. It can include general information about how the instructor should get support for this tool. It can include links to the tool publisher's support page(s), or even just clarify that your institution is not responsible for support.

### User Notice
The User Notice is displayed to the instructor after a tool is enabled, and the instructor will have an option to confirm or cancel the addition of the tool in their course. This text can include the following tag.

`[DEPLOYMENT_ID]` - This is the deployment ID associated with the tool, should a tool publisher need this information to fully enable the tool.

Complex email links can be crafted to automatically compose a detailed email message to a publisher, making it easy for instructors to send the correct information. Here is an example.

`mailto:support@company.com?subject=LTI%20Tool&body=Hello%20Support%20Team,%0D%0A%0D%0A
A faculty member at our institution has requested a new installation of your LTI 1.3 tool with Deployment ID: [DEPLOYMENT_ID]%0D%0A%0D%0A
Thank you.`

### Depends on
This select box allows you to select another tool that may be needed to fully enable this tool. The other tool does not need to be made visible in SLAM if it is something that does not need to be added to a course on its own. If a tool has a defined dependency, SLAM will first try to enable the dependency in the course, then enable the desired tool.

If an instructor disables a tool with a dependency, SLAM will first check if the dependency has any other enabled tools that depend on it. If not, SLAM will disable the dependency as well.
