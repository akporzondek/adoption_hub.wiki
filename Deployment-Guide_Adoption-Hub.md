## Prerequisites

To begin, you will need:

* Required:
  * Access to [App Studio](https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/build-and-test/app-studio-overview), a Microsoft App for creating Teams Apps within Teams
    * **Note** - App Studio is categorized as a 3rd party app in the Teams app catalog. If your policies prevent the use of 3rd party apps in Teams, you will need to adjust your policy to allow the use of App Studio for whoever is deploying the Adoption Hub.
  * Access to [Power Virtual Agents in Teams](https://docs.microsoft.com/en-us/power-virtual-agents/teams/fundamentals-what-is-power-virtual-agents-teams), a Microsoft App for creating Bots in Teams 
  * Individual(s) responsible for Microsoft Teams administration - [MS Teams Admin](https://admin.teams.microsoft.com/) (admin.teams.microsoft.com)  
  * Individual(s) responsible for Azure Active Directory administration - [Azure Active Directory Admin](https://portal.azure.com/) (portal.azure.com)



* Optional:
  * An existing modern SharePoint communication site that serves as a landing page for your adoption project and a site that host links to other helpful sites and resources
  * [M365 Learning Pathways](https://docs.microsoft.com/en-us/office365/customlearning/) or existing intranet site for adoption and learning
  * Engagement with MS Retail Store Training program, also known as Customer Success Training (Contact your CSM/Account Team)


## Step 1: Deploy M365 Learning Pathways (Optional)
1. [Microsoft 365 Learning Pathways](https://docs.microsoft.com/en-us/office365/customlearning/custom_setupoptions) is a customizable, on-demand learning solution designed to increase usage and adoption of Microsoft 365 services in your organization. It makes an excellent addition to the **Adoption Hub** given the broad range of learning topics it covers. 
2. Ensure set up is already completed within your tenant
3. or Provision M365 Learning Pathways into your tenant using one of the [available setup options](https://docs.microsoft.com/en-us/office365/customlearning/custom_setupoptions)

## Step 2: Create a SharePoint Online List for publishing of your own planned instructor led training sessions. 

1. First decide where you would like to host your SharePoint Online list. If you have deployed Learning Pathways, consider creating the List in the that existing site. Otherwise, create the List within another existing SharePoint Online site that all of your users have permissions to. 

2. [Follow these instructions to create a SharePoint Online List](https://support.microsoft.com/en-us/office/create-a-list-0d397414-d95f-41eb-addd-5e6eff41b083#:~:text=Create%20a%20list.%201%20From%20the%20Lists%20app,list%20based%20on%20an%20Excel%20spreadsheet.%20More%20items)  
3. Here are the recommended columns for your List
   * **Title** (Type - Single line of text)
   * **Date** (Type - Date and Time)
   * **Time** (Single line of text)
   * **Register** (Hyperlink or Picture)

**Note** - For organizations leveraging the Customer Success Training teams to deliver instructor led training to their end users (CSTs), this List can be integrated into the AdoptionApp for publishing and registration of the training sessions. 

If you have an existing training schedule in Excel, you can copy and paste that into your SharePoint Online list.    
   * Copy/Paste from Excel to SharePoint Online - A SharePoint Online list can be edited in Grid View and as long as you have at least one item in the list, you can add a new item, select all four columns and then paste in your schedule from Excel.


## Step 3: Create Feedback Form with MS Forms
1. If desired, create your own end user feedback form with Microsoft Forms. Feel free to duplicate this [Teams Survey Form template](https://forms.office.com/Pages/ShareFormPage.aspx?id=e_CKB6HlaUKLPKptSQpQzjX5Uzx1kmpIkjQSpssB4_tUMUYzODlRNTVHN0VURkhXRFdWUjhPTDA1QS4u&sharetoken=KsbWTMOxHxdGZh8rZE2c) that may have seen in our Adoption Hub demonstration.
2. When setting the Share permissions on your Form, select: **Anyone can respond**
3. We will show you how to publish the Form within the Adoption Hub as its own tab next in our next step.

## Step 4: Import and customize the Teams App
1. Launch App Studio from within Teams

[[/images/app_studio.PNG|App Studio]]

2. In **App Studio**, click the **Manifest Editor** tab and select **Import an existing app**

[[/images/app_studio_import.PNG|Import]]
 
3. Select [AdoptionHub.zip (2.0.1)](https://github.com/akporzondek/adoption_hub/raw/main/AdoptionHub%20(2.0.1).zip) from where you saved the provided file
4. Under **Details**, navigate to **App Details**

[[/images/app_studio_get_details_hub.PNG|Get details]]

   * **Short name** - Keep this name or rename if you like (Suggestion [OrgName]Ready, i.e. ContosoReady)
   * **Full name** - Rename to match short name
   * **App ID** - Confirm this ID: **1cef9a59-62ec-418a-9666-2b3afc2d2cb0**
     * **Note**: DO NOT CLICK THE GENERATE BUTTON
   * **Package Name** - Example: com.contoso.adoptionhub
   * **Version** - Enter 1.0.0
   * **Short description** - Feel free to use what is there or modify
   * **Full description** - Feel free to use what is there or modify (Note, cannot contain same text from Short description
   * **Developer/Company Name** - Replace with your Organization Name
   * **Website** - Replace with your public facing Organization website
   * **MPN ID** – Not applicable, leave blank
   * **Privacy statement** - Replace with your public facing Organization website
   * **Terms of use** - Replace with your public facing Organization website
   * **Branding section** - Keep the existing icons or replace with custom ones that you would like to use for the Adoption Hub. (Note - size requirements are firm)
   * **Loading Indicator** - leave unchecked
   * **Fullscreen mode** - leave unchecked

5. Under **Capabilities**, navigate to **Tabs**

[[/images/app_studio_tabs.PNG|Tabs]]

   * Notes before moving on
     * Each personal tab requires two links
       * Content URL - https://[domainUrl]/_layouts/15/teamslogon.aspx?SPFX=true&dest=[pageUrl]
         * Update the URL based on your own tenant details. Example URL would be https://contoso.sharepoint.com/_layouts/15/teamslogon.aspx?SPFX=true&dest=/sites/theperspective/SitePages/Home.aspx
           * Reference - [Embedding modern SharePoint pages in Microsoft Teams as personal apps (preview)](https://docs.microsoft.com/en-us/sharepoint/dev/features/embed-pages-to-teams)
       * Web URL - Direct URL from site
     * Each personal tab requires a unique Entity ID

  * Review/edit the following tabs in the section **Add a personal tab**
    * Tab name: **Technology Home**
      * Entity ID - Insert: **technologyhome** or rename to suit your needs 
      * Content URL - Use your IT Intranet Link - modified (see syntax guidance above)
      * Web URL - Use your IT intranet Link - cut and pasted
    * Tab name: **Instructor-led Training**
      * Entity ID - Insert: **instructorledtraining** or rename to suit your needs
      * Content URL - Insert your Trainings List Link - modified (see syntax guidance above)
      * Web URL - Insert your Trainings List Link - cut and pasted
    * Tab name: **MS Learning Pathways**
      * Entity ID - Insert: **mslearningpathways** or rename to suit your needs
      * Content URL - Insert your Learning Pathways Link - modified (see syntax guidance above)
      * Web URL - Insert your Learning Pathways Link
    * Tab name: **MS Teams How-To**
      * Entity ID - Insert: **msteamshowto** or rename to suit your needs
      * Content Url - Copy and then paste: **https://support.office.com/f1/topic/1d5c12d3-37cb-44a0-ab21-5539ce9ccd5a?NS=msftteams**
      * Web Url - **Copy and then paste: https://support.office.com/article/Microsoft-Teams-video-training-4f108e54-240b-4351-8084-b1089f0d21d7**
    * Tab name: Insert **Feedback Form**
      * Entity ID - Insert to suit your needs
      * Content Url – Insert the url from MS Forms, i.e. the Sharing link 
      * Web Url - Insert the url from MS Forms, i.e. the Sharing link 



6. Within the **Finish** section, click **Domains and permissions**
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
 
## Step 7: Publish the App to your tenant’s App Catalog 

### Publishing of the App occurs within the **App Studio** app.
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

## Step 8: Manage and pin the App to your Team’s environment 

**Note** - In this section we will review the options you have for Pinning custom Apps in Teams. It is important that you understand the behavior of Bots (like Timon) that are deployed in the Teams. [This article explains the scenarios under which Tenant Guests can see and interact with Bots](https://docs.microsoft.com/en-us/microsoftteams/non-standard-users#guest-users). 

Given these considerations:

1. **Option 1** - You may wish to Pin the custom within your Default Global App Setup Policy (Enables all Tenant users and Guests to interact with the Bot). 

1. **Option 2** - Limit your Bot to internal use only by configuring a new Org-Wide policy to only include employees (excludes Tenant guests).

  

### Management and distribution of the created Teams App is managed within the **Teams Admin Center** 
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

## Step 9: Add a Bot to your Adoption App to transform it to your Adoption Hub

One of the most exciting features of a Teams custom App created within the App Studio is the ability to add a Bot, one that can answer questions for you in a conversational fashion. If you have an existing Bot already in your Teams environment, you can easily add it by following the steps ahead in **9b**. If you don't have a Bot, we are super excited to introduce you to **Timon (pronounced Team-on!)** here in Step 9a! 

### 9a - You haven't met a Bot yet like Timon! 

Our colleague Erik Olsson has spent the last two years building an amazing conversational support Bot for MS Teams and other M365 solutions. Not only does this bot answer over 100 questions, it will also hand you off to an Adoption Champion within your environment to assist you even further! And you can your Question and Answers pairs to Timon as well. 

Regarding the handoff to a live Champion, give that aspect some thought as you work through the **Timon Deployment Guide**, as you will be instructed to identity an existing Team and Channel for the live handoff, as well as a Channel for feedback from your user community about the Bot. We recommend leveraging your existing Champions Team for the live handoff. And if you don't have a Champions Team, what a great time to build one and recruit some Champions (Enthusiastic power users) to aid your community. 

[[/images/timon_handoff_feedback_2.PNG|Handoff and feedback]]

1. Erik's **Sway** will tell you more about Timon and the included **Deployment Guide** will step you through how to deploy Timon into your environment. Once you have completed those steps, come back here to **Step 9b**  _and add Timon to your now transformed Adoption Hub app!!!_

### [Timon Deployment Guide](https://aka.ms/TimonGH) ###

[[/images/timon_2.PNG|Say Hi to Timon]]

### 9b - Add your existing Bot or Timon to your Adoption Hub

**Note** - Be sure to reference [this section](https://github.com/akporzondek/adoption_hub/wiki/Deployment-Guide_Adoption-Hub/_edit#step-8-manage-and-pin-the-app-to-your-teams-environment) for information on the options you have for Pinning a Bot like Timon and determining who should have access to the Bot, i.e. only internal employees or Tenant guests as well.

1. If you have an existing Bot already created or if you have juts finished with the installation of Timon, then you may be familiar with the **Bot Framework ID** that is associated with the Bot. That is the one piece of information you will need to add the Bot to your Adoption Hub. Below is an example of where to locate the **Bot ID** from within the manifest file. The manifest file can be opened with Notepad, so that you locate the needed **Bot ID**.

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