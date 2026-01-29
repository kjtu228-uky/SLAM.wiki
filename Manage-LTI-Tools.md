## The SLAM Tools Admin Page

Users who are defined as Tool Admins (set by the tool_admins property when setting up or editing a platform) can specify which tools can be enabled in a course by instructors. The Tool Admins can also configure additional settings for a tool, including links to support and pop-up notifications if the user needs to be aware of specific information or instructions about the tool.

To access the Tool Admin page, SLAM should be added to a test or dev Canvas shell. A Tool Admin simply needs to launch SLAM, then click on the gear icon in the top right corner. If the gear icon is not present, the current user is not recognized as a Tool Admin.

<img alt="A screenshot pointing to the gear icon used to access the Tools Admin page" src="https://github.com/user-attachments/assets/4c220a06-fe8b-44dc-aa16-0f23c36dc1b2" />

### Platform Settings
The Tools Admin page serves two purposes.

<img alt="SLAM Tool Admin Platform Settings" src="https://github.com/user-attachments/assets/44e8b7d7-4826-4f87-9efd-b0446c62eda0" />

The top of the page lets a Tools Admin define the list of tool administrators, and set the text visible at the top of the list of tools (Tool List Header) instructors can add to their course. The list of tool admins should be a comma-separated list of logins. Note that the user defined as the API user (the user that authorizes the API token request) will also be a tool admin and does not need to be explicitly listed. The Tool List Header field is for you to enter instructions or other relevant information that instructors may need. For example, you may want to indicate that support for external tools is not provided by your institution, or provide contact information if an instructor wants to add an app to a course that is not available in SLAM. Set these values per your needs, then click the Update button.

The bottom part of the page will display the list of all LTI Registrations that exist in your Canvas deployment. If a tool is highlighted, it is configured in SLAM and visible to instructors to add to their courses. To update the SLAM-specific configuration of a tool, click the pencil icon to the right of the tool.

## Tool Configuration
