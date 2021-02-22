## Prerequisites (not all required)

To begin, you will need:
* [M365 Learning Pathways](https://docs.microsoft.com/en-us/office365/customlearning/) or existing intranet site for adoption and learning
* Optional - Engagement with MS Retail Store Training program, also known as Customer Success Training (Contact your CSM/Account Team)
* Individual(s) responsible for Azure Active Directory administration - [Azure Active Directory Admin](https://portal.azure.com/) (portal.azure.com)
* Individual(s) responsible for Microsoft Teams administration - [MS Teams Admin](https://admin.teams.microsoft.com/) (admin.teams.microsoft.com)
* Access to [App Studio](https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/build-and-test/app-studio-overview), a Microsoft App for creating Teams Apps within Teams
* Access to [Power Virtual Agents in Teams](https://docs.microsoft.com/en-us/power-virtual-agents/teams/fundamentals-what-is-power-virtual-agents-teams), a Microsoft App for creating Bots in Teams 
* **AdoptionApp.zip** - Included here in the root area of the GitHub repository

## Step 1: Deploy M365 Learning Pathways (Optional)
1. [Microsoft 365 Learning Pathways](https://docs.microsoft.com/en-us/office365/customlearning/custom_setupoptions) is a customizable, on-demand learning solution designed to increase usage and adoption of Microsoft 365 services in your organization. It makes an excellent addition to the **Adoption App** given the broad range of learning topics it covers. 
2. Ensure set up is already completed within your tenant
3. or Provision M365 Learning Pathways into your tenant using one of the [available setup options](https://docs.microsoft.com/en-us/office365/customlearning/custom_setupoptions)
## Step 2: Create SharePoint Online List for publishing of the Customer Success Training sessions
For customers leveraging the Microsoft Retail Store teams to deliver instructor led training to their end users (CSTs), this List can be integrated into the AdoptionApp for publishing and registration of the training sessions. 
1. This [SharePoint Online List](https://support.microsoft.com/en-us/office/create-a-list-0d397414-d95f-41eb-addd-5e6eff41b083#:~:text=Create%20a%20list.%201%20From%20the%20Lists%20app,list%20based%20on%20an%20Excel%20spreadsheet.%20More%20items) used to publish the Instructor Led Training Sessions provided by the Microsoft Training Team, complete with course information (Title, Date, Time) and registration links. 
2. If leveraging Learning Pathways, create the List in the that existing site. Otherwise, create the List within an existing site that all of your users have permissions to. 
3. Required Columns

[[/images/required_columns.PNG|Required columns]]

4. Populate list with content schedule from MS Retail store
   * Option 1 – Manual - Review the information provided by store and enter into the list
   * Option 2 – Power Automate - (Coming Soon)
## Step 3: Create Feedback Form with MS Forms
1. If desired, create your end user feedback for with [Microsoft Forms](https://www.microsoft.com/en-us/microsoft-365/online-surveys-polls-quizzes) helps get feedback effortlessly with surveys, polls, and quizzes. The form can then be published within the App as its own tab.
## Step 4: Import and customize the Teams App
1. Launch App Studio from within Teams

[[/images/app_studio.PNG|App Studio]]

2. In **App Studio**, click the **Manifest Editor** tab and select **Import an existing app**

[[/images/app_studio_import.PNG|Import]]

3. Select **AdoptionApp** ([version])**.zip** from where you saved the provided file
 
4. Under **Details**, navigate to **App Details**

[[/images/app_studio_get_details.PNG|Get details]]

   * **Short name** - Rename (Suggestion [OrgName]Ready, i.e. ContosoReady)
   * **Full name** - Rename to match short name
   * **App ID** - Click **Generate**
   * **Package Name** - com.contoso.adoptionapp
   * **Version** - Reset to 1.0.0
   * **Short description** - Feel free to use what is there or modify
   * **Full description** - Feel free to use what is there or modify (Note, cannot contain same text from Short description)
   * **Developer/Company Name** - Replace with Organization Name
   * **Website** - replace with Organization home page
   * **MPN ID** – Not applicable, leave blank
   * **Privacy statement** - Insert org url (must include /privacy at the end)
   * **Terms of use** - Insert org url (must include /termsofuse at the end)
   * **Branding section** - Feel free to use what's there or modify (size requirements are firm)
   * **Loading Indicator** - leave unchecked
   * **Fullscreen mode** - leave unchecked

5. Under **Capabilities**, navigate to **Tabs**

[[/images/app_studio_tabs.PNG|Tabs]]

   * Notes before moving on
     * Determine the order of your tabs (Left to right)
     * Then enter in reverse order (right to left)
     * Each personal tab requires two links
       * Content URL - https://[domainUrl]/_layouts/15/teamslogon.aspx?SPFX=true&dest=[pageUrl]
         * Update the URL based on your own tenant details. Example URL would be https://contoso.sharepoint.com/_layouts/15/teamslogon.aspx?SPFX=true&dest=/sites/theperspective/SitePages/Home.aspx
           * Reference - [Embedding modern SharePoint pages in Microsoft Teams as personal apps (preview)](https://docs.microsoft.com/en-us/sharepoint/dev/features/embed-pages-to-teams)
       * Web URL - Direct URL from site
     * Each personal tab requires a unique Entity ID

  * Review/edit the following tabs in the section **Add a personal tab**
    * Tab name: **Feedback Form**
      * Entity ID - Rename to suit your needs
      * Content Url – Use same url from MS Forms to share
      * Web Url - Use same url from MS Forms to share 
    * Tab name: **MS Teams How-To**
      * Entity ID - Rename to suit your needs
      * Content Url - Leave as is
      * Web Url - Leave as is
    * Tab name: **MS Learning Pathways**
      * Entity ID - Rename to suit your needs 
      * Content URL - Use your Trainings List Link - modified (see syntax guidance )
      * Web URL - Use your Trainings List Link - cut and pasted
    * Tab name: **Instructor-led Training**
      * Entity ID - Rename to suit your needs 
      * Content URL - Use your Trainings List Link - modified (see syntax guidance above)
      * Web URL - Use your Trainings List Link - cut and pasted
    * Tab name: **Technology Home**
      * Entity ID - Rename to suit your needs 
      * Content URL - Use your IT Intranet Link - modified (see syntax guidance above)
      * Web URL - Use your IT intranet Link - cut and pasted

6. Within the **Finish **section, click **Domains and permissions**
   * **Valid Domains** section - this section will automatically pull all domains necessary from tabs
     * Review Domains from your Tabs
     * Remove any domains that were specific to the demo tenant it was created on. May be contained in the “Additional valid domains” section. 
   * **AAD App ID** section - In the next step, we will generate the **Azure App ID** required here

[[/images/app_studio_domains.PNG|Domains]]

## Step 5: Register Azure AD App application
Register one Azure AD applications in your tenant's directory: for the app authentication.
1. Log in to the [Azure portal](https://portal.azure.com) from your subscription, and select **Azure Active Directory**
2. Go to the **App registrations** blade
3. Click on **New registration**, and create an Azure AD application and name it the name of your App

[[/images/azure_portal_newreg.PNG|New registration]]

4. **Name**: The name of your Teams app
5. **Supported account types**: Select "Accounts in any organizational directory"
6. Leave the **Redirect URL** field blank.
7. Click on the **Register** button
8. When the app is registered, you'll be taken to the app's "Overview" page. Copy the **Application (client) ID**; we will need it later. 
9. Verify that the **"Supported account types"** is set to Multiple organizations.

[[/images/azure_portal_clientid.PNG|Application Client ID]]

## Step 6: Update App Studio with the AAD App ID 
Return to the **App Studio** app within Teams to paste the copied AAD App ID 
1. Within the **Finish** section, click **Domains and permissions**
2. Under **AAD App ID** field, paste or type in captured Application (client) ID from the Azure portal (App registrations)
3. Under **Single-Sign-On**
   * Type in the URL for your tenant's SharePoint Online root site, replacing current demo tenant info
 
## Step 7: Publish the App to your tenant’s App Catalog (See 7b for Government Community Cloud (GCC) tenants)

### 7a (For Commercial tenants) - Publishing of the App occurs within the **App Studio** app.
1. From within the **App Studio** app, navigate to the **Step 3 - Finish** area and click **Test and Distribute**
2. Check for any errors within the App. If there are any errors, they will appear under the **Description** area to the far right. Most errors can be addressed by revisiting completed fields and ensuring they have been populated according to the instructions and required syntax for the specific field.  
The following options appear within **Test and Distribute**
   * **Install** – Use this to test locally on your client/computer only
   * **Download** – Use this to download the App as a zip file for sharing or manual distribution and submission
   * **Publish** – Use this button to publish the App (or App updates) directly to your organizations App Catalog (easiest and most streamlined path).

[[/images/app_studio_test.PNG|Test and Distribute]]

3. Click the **Publish** button. After a brief period, the following option below will appear. Click **Publish to <your tenant> app catalog**

[[/images/app_studio_pub.PNG|Publish]]

4. Click the **Submit** button

[[/images/app_studio_appcatalog.PNG|App Catalog]]

5. Proceed to **Step 8a**

### 7b (For Government Community Cloud (GCC) tenants) - Publishing of the App occurs within the **App Studio** app for testing but gets uploaded to the tenant app catalog via the **Teams client** (web or desktop).

1. From within the **App Studio** app, navigate to the **Step 3 - Finish** area and click **Test and Distribute**.
2. Check for any errors within the App. If there are any errors, they will appear under the **Description** area to the far right. Most errors can be addressed by revisiting completed fields and ensuring they have been populated according to the instructions and required syntax for the specific field.
The following options appear within **Test and Distribute**.

* **Install** – Use this to test locally on your client/computer only.
* **Download** – Use this to download the App as a zip file for sharing or manual distribution and submission, which is used for GCC tenants.
* **Publish** – This button is unused for GCC tenants.

[[/images/gcc_app_studio.PNG|Test and Distribute]]

3. Click the **Download** button. This will download a zip file to your default download location.
4. Proceed to **Step 8b**.

## Step 8: Manage and pin the App to your Team’s environment (See 8b for Government Community Cloud (GCC) tenants)

### 8a (For Commercial tenants) Management and distribution of the created Teams App is managed within the **Teams Admin Center** 
1. Browse to [https://admin.teams.microsoft.com](https://admin.teams.microsoft.com)
2. Navigate to **Teams Apps** from the left navigation bar
3. Click on **Manage Apps**
4. Notice that you should have at least one App in the **Pending approval** section. To manage the newly submitted App, click the **Publishing Status** column to sort the list of Apps, bringing **Submitted** apps near the top. 

[[/images/teamsadmin_manageapps.PNG|Manage apps]]

5. Locate your App in the list and click on it. Once selected, click the **Publishing status** dropdown and select **Publish**
6. Navigate back to the **Teams Apps** menu on the left and click **Permission policies** 
7. Click **Global (Org-wide default)** or the policy that applies to your users

[[/images/teamsadmin_permissions.PNG|Permissions policies]]

8. Modify the **Custom apps** policy setting per your desired configuration. Reference [Manage app permission policies in Microsoft Teams](https://docs.microsoft.com/en-us/microsoftteams/teams-app-permission-policies#:~:text=Create%20a%20custom%20app%20permission%20policy%201%20In,apps%20and%20allow%20all%20others%20More%20items) for additional guidance. 

[[/images/teamsadmin_customapps.PNG|Custom apps]]

9. Click **Save**
10. Navigate back to the **Teams Apps** menu on the left and click **Setup policies** 
11. Click **Global (Org-wide default)** or the policy that applies to your users

[[/images/teamsadmin_pin.PNG|App setup policies]]

12. Within the **Pinned apps** section, click **Add apps**, select the **Adoption App** and move it your desired location on the Teams app navigation bar. 
13. Click **Save**
14. You are done!

[[/images/teamsadmin_pinorder.PNG|Pinned apps]]

15. **Notes**
    * You may need to wait a couple of days for the changes made to propagate through the Office 365 and Teams service. 
    * If you try to use the App immediately, some tabs of the app will not work as expected via the web client and/or desktop client

### 8b (For Government Community Cloud (GCC) tenants) - Management and distribution of the created Teams App is managed within the **Teams Admin Center and Teams client (web or desktop client)**

1. In the Teams client, go into the **Apps** section, located at the bottom of the left rail. Select **Upload a custom app**. You will be presented with a menu selection of uploading for the tenant or for yourself. Choose the tenant location.

   * Note: If you **do not** see the tenant as a location for the upload, make sure that you are logged in with an account which is both licensed for Teams and has Teams Administrator permissions.

[[/images/gcc_manage_apps.PNG|Manage apps]]

2. Now that the app is uploaded to the tenant, we need to go to the Teams Administration area to grant permissions to the app.

   Browse to: [https://admin.teams.microsoft.com](https://admin.teams.microsoft.com)

3. Navigate to the **Teams Apps** menu on the left and click **Permission policies**
4. Click Global **(Org-wide default)** or the policy that applies to your users

[[/images/gcc_app_permissions.PNG|App permission policies]]

5. Modify the **Custom apps** policy setting per your desired configuration. Reference [Manage app permission policies in Microsoft Teams](https://docs.microsoft.com/en-us/microsoftteams/teams-app-permission-policies#:~:text=Create%20a%20custom%20app%20permission%20policy%201%20In,apps%20and%20allow%20all%20others%20More%20items) for additional guidance.

[[/images/gcc_custom_apps.PNG|Custom apps policies]]

6. Click **Save**
7. Navigate back to the **Teams Apps** menu on the left and click **Setup policies**
8. Click **Global (Org-wide default)** or the policy that applies to your users

[[/images/gcc_app_setup_policies.PNG|App setup policies]]

9. Within the **Pinned apps** section, click **Add apps**, select the **Adoption App** and move it your desired location on the Teams app navigation bar.
10. Click **Save**

[[/images/gcc_pinned_apps.PNG|Pinned apps policy]]

11. **Notes**
    * You may need to wait a couple of days for the changes made to propagate through the Office 365 and Teams service.
    * If you try to use the app immediately, some tabs of the app will not work as expected via the web client and/or desktop client

## Step 9: Add a Bot to your Adoption App to transform it to your Adoption Hub

One of the most exciting features of a Teams custom App created within the App Studio is the ability to add a Bot, one that can answer questions for you in a conversational fashion. If you have an existing Bot already in your Teams environment, you can easily add it by following the steps ahead in **9b**. If you don't have a Bot, we are super excited to introduce you to **Timon (pronounced Team-on!)** here in Step 9a! 

### 9a - You haven't met a Bot yet like Timon! 

Our colleague Erik Olsson has spent the last 2 years building an amazing conversational support Bot for MS Teams and other M365 solutions. Not only does this bot answer over 100 questions, it will also hand you off to an Adoption Champion within your environment to assist you even further! And you can your Question and Answers pairs to Timon as well. 

Regarding the handoff to a live Champion, give that aspect some thought as you work through the **Timon Deployment Guide**, as you will be instructed to identity an existing Team and Channel for the live handoff, as well as a Channel for feedback from your user community about the Bot. We recommend leveraging your existing Champions Team for the live handoff. And if you don't have a Champions Team, what a great time to build one and recruit some Champions (Enthusiastic power users) to aid your community. 

[[/images/timon_handoff_feedback_2.PNG|Handoff and feedback]]

1. Erik's **Sway** will tell you more about Timon and the included **Deployment Guide** will step you through how to deploy Timon into your environment. Once you have completed those steps, come back here to **Step 9b**  _and add Timon to your now transformed Adoption Hub app!!!_

### [Timon Sway and Deployment Guide](https://sway.office.com/RhKSBJ4TehvB8s5W?ref=Link) ###

[[/images/timon_2.PNG|Say Hi to Timon]]

### 9b - Add your existing Bot to your Adoption App

1. If you have an existing Bot already created, then you are likely familiar with the **Bot Framework ID** that is associated with the Bot. That is the one piece of information you will need to add the Bot to your Adoption App. Below is an example of where to locate the **Bot ID** from within the manifest file. The manifest file can be opened with Notepad, so that you locate the needed **Bot ID**.

[[/images/manifest_file.PNG|Example Bot manifest file]]

2. If you built your Bot with **Power Virtual Agents** (like Timon), you can find your Bot's ID (App ID) here within the **Publish** menu of **Power Virtual Agents**.  

[[/images/pva_app_id.PNG|PVA App ID]]

3. Copy the **Bot ID**, copy it to your clipboard. 

4. Next, navigate to the **App Studio** within Teams, and from the **Manifest menu**, click on the **Adoption App**

[[/images/bot_app_studio_manifest_2.PNG|Edit the Adoption App]]

5. Under **Capabilities**, navigate to **Bots** and click **Set up**

[[/images/bot_app_studio_bots_setup.PNG|Bots section]]

6. In the **Bot ID** section, click **Connect to a different bot id** and paste in the **Bot ID** you copied from your Bot's manifest file, also within the **Scope** section, select **Personal**, this will your users have their own personal Chat experience with the Bot. 

7. Click **Save** 


[[/images/bot_app_studio_bots_config.PNG|Bot config]]

8. Before publishing your changes to the App, navigate to the **App details** section within the App Studio and modify your app **Version** to a new revision level. 

[[/images/bot_app_studio_version.PNG|Update version]]

9. Now we just need to re-publish your App to the **App Catalog**, to do that go back to **Step 7** and repeat those steps to update the App in your catalog with the new version.

10. Finally, open your updated App and test your Bot by navigating to the Chat tab. If you deployed Timon, it will look like the image below and Timon will guide you from there! 

[[/images/testing_timon.PNG|Say Hi to Timon]]