**Q1: Who created the Adoption Hub?**

A. The Adoption Hub was an app created by a community of customers and CSM's.

***

**Q2: How long does it take to deploy Adoption Hub?**

A: On average, it takes approximately 2 to 3 hours to deploy the Adoption Hub, complete with the bot Timon. This is dependent on the [required prerequisites](https://github.com/akporzondek/adoption_hub/wiki/Deployment-Guide_Adoption-Hub#prerequisites-not-all-required) being in place. 

***

**Q3: Is there assistance available to deploy Adoption Hub and the Timon bot?**

A: Yes! Guided assistance is available on a complimentary basis via one of our partners **CrossFuze**. [Click here to learn more and to request assistance.](https://pages.crossfuze.com/microsoft-teams-adoption-hub-implementation-guidance-by-crossfuze)

***

**Q4: Can any site be pinned as a personal tab in the Adoption Hub?**

A: Modern SharePoint communications sites are eligible for pinning as personal tabs in the Adoption Hub. If you have other sites that you wish to publish, it is best to create links to those on your selected modern SharePoint communication site. 

***

**Q5: How do you pin a modern SharePoint communication site as a personal tab in the Adoption? (Note - this guidance also applies to publishing a SharePoint List in the Adoption Hub, for Instructor-Led training registration as an example)**

A: Example, you wish to pin the following modern SharePoint communication site as a personal tab in the Adoption Hub: https://contoso.sharepoint.com/sites/theperspective/SitePages/Home.aspx

To do so, fill in the in the Tab properties fields as follows ([See Step 4 in the Deployment Guide for additional information](https://github.com/akporzondek/adoption_hub/wiki/Deployment-Guide_Adoption-Hub#step-4-import-and-customize-the-teams-app))

* **Content URL:** https://contoso.sharepoint.com/_layouts/15/teamslogon.aspx?SPFX=true&dest=/sites/theperspective/SitePages/Home.aspx

* **Website URL:** https://contoso.sharepoint.com/sites/theperspective/SitePages/Home.aspx

Take note of the string that has been inserted in the middle of the your original Website URL which is required for the Content URL: **/_layouts/15/teamslogon.aspx?SPFX=true&dest=/**

***
**Q6: Is Learning Pathways automatically built in the Adoption Hub?**

A: No, Learning Pathways is an available learning portal that you first need provision into your tenant. Learning Pathways is easy to deploy and the [setup options for your organization can be found here](https://docs.microsoft.com/en-us/office365/customlearning/custom_setupoptions). Once you have provisioned Learning Pathways you can then pin it as a personal tab within the Adoption Hub by following [Step 4 in the Deployment Guide for additional information](https://github.com/akporzondek/adoption_hub/wiki/Deployment-Guide_Adoption-Hub#step-4-import-and-customize-the-teams-app).

***
**Q7: Why am I unable to find the **App Studio** app in my Teams app catalog?**

A: **App Studio** is a Microsoft Corporation app, however it is categorized in the Teams app catalog as a 3rd party app, If your Teams app policy restrict the use of all or certain 3rd party apps, you will need to modify the policies to allow the use of **App Studio** (at a minimum for whoever will be deploying the Adoption Hub).



