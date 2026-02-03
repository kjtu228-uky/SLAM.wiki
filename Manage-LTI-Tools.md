## The SLAM Tools Admin Page

Users who are defined as Tool Admins (set by the tool_admins property when setting up or editing a platform) can specify which tools can be enabled in a course by instructors. The Tool Admins can also configure additional settings for a tool, including links to support and pop-up notifications if the user needs to be aware of specific information or instructions about the tool.

To access the Tool Admin page, SLAM should be added to a test or dev Canvas shell. A Tool Admin simply needs to launch SLAM, then click on the gear icon in the top right corner. If the gear icon is not present, the current user is not recognized as a Tool Admin.

<img alt="A screenshot pointing to the gear icon used to access the Tools Admin page" src="https://github.com/user-attachments/assets/4c220a06-fe8b-44dc-aa16-0f23c36dc1b2" />

### Platform Settings
The Tools Admin page serves two purposes.

<img alt="SLAM Tool Admin Platform Settings" src="https://github.com/user-attachments/assets/44e8b7d7-4826-4f87-9efd-b0446c62eda0" />

The top of the page lets a Tools Admin define the list of tool administrators, and set the text visible at the top of the list of tools (Tool List Header) instructors can add to their course. The list of tool admins should be a comma-separated list of logins. Note that the user defined as the API user (the user that authorizes the API token request) will also be a tool admin and does not need to be explicitly listed. The Tool List Header field is for you to enter instructions or other relevant information that instructors may need. For example, you may want to indicate that support for external tools is not provided by your institution, or provide contact information if an instructor wants to add an app to a course that is not available in SLAM. Set these values per your needs, then click the _Update_ button.

The bottom part of the page will display the list of all LTI Registrations that exist in your Canvas deployment. If a tool is highlighted, it is configured in SLAM and visible to instructors to add to their courses. To update the SLAM-specific configuration of a tool, click the pencil icon to the right of the tool.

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
