## Prerequisites (not all required)

To begin, you will need:
* [M365 Learning Pathways](https://docs.microsoft.com/en-us/office365/customlearning/) or existing intranet site for adoption and learning
* Optional - Engagement with MS Retail Store Training program, also known as Customer Success Training (Contact CSM/Account Team)
* Individual(s) responsible for Azure Active Directory administration - [Azure Active Directory Admin](https://portal.azure.com/) (portal.azure.com)
* Individual(s) responsible for Microsoft Teams administration - [MS Teams Admin](https://admin.teams.microsoft.com/) (admin.teams.microsoft.com)
* Access to [App Studio](https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/build-and-test/app-studio-overview), a Microsoft App for creating Teams Apps within Teams
* AdoptionApp.zip
## Step 1: Deploy M365 Learning Pathways (Optional)
1. [Microsoft 365 Learning Pathways](https://docs.microsoft.com/en-us/office365/customlearning/custom_setupoptions) is a customizable, on-demand learning solution designed to increase usage and adoption of Microsoft 365 services in your organization. It makes an excellent addition to the **AdoptionApp **given the broad range of learning topics it covers. 
2. Ensure set up completed within your tenant, or 
3. Provision M365 Learning Pathways into your tenant using one of the [available setup options](https://docs.microsoft.com/en-us/office365/customlearning/custom_setupoptions)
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

[[/images/app_studio_manifest_1.PNG|Manifest Editor]]

3. Select **AdoptionApp** ([version])**.zip** from where you saved the provided file
 
4. Under **Details**, navigate to **App Details**

[[/images/app_studio_get_details.PNG|Get details]]
