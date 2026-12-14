---
title: Configure the Skype Meetings App to work with Teams - Microsoft Teams | Microsoft Learn
description: Admins can use the Microsoft Teams admin center to configure the Skype Meetings App to work with Teams
canonicalUrl: https://learn.microsoft.com/en-us/microsoftteams/configure-skype-meetings-app-to-work-with-teams
platformId: e4d3e692-5505-3100-2b23-bbaf5a6609bf
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftTeams
page_type: conceptual
breadcrumb_path: /microsoftteams/breadcrumb/toc.json
ms.suite: office
feedback_system: Standard
feedback_product_url: https://aka.ms/TeamsFeedback
recommendations: true
ms.reviewer: ''
author: wlibebe
ms.author: wlibebe
manager: pamgreen
ms.date: 2019-06-21T00:00:00Z
ms.topic: how-to
ms.service: msteams
ms.subservice: meetings
audience: admin
search.appverid: MET150
f1.keywords: NOCSH
ms.collection:
- M365-collaboration
- m365initiative-meetings
document_id: 2e412595-1a6e-8f12-dd7b-d268513632d3
document_version_independent_id: b7f1f24e-f21d-3258-ced9-67590fef9b45
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness-pr/blob/live/Teams/configure-skype-meetings-app-to-work-with-teams.md
site_name: Docs
depot_name: office.OfficeDocs-MicrosoftTeams
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-MicrosoftTeams/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configure-skype-meetings-app-to-work-with-teams
moniker_range_name: ''
source_path: Teams/configure-skype-meetings-app-to-work-with-teams.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness/blob/public/Teams/configure-skype-meetings-app-to-work-with-teams.md
---

# Configure the Skype Meetings App to work with Teams - Microsoft Teams

After a user is upgraded to Microsoft Teams, admins can use the Microsoft Teams admin center to specify the preferred app that users will use to join Skype for Business meetings.

To specify the Skype for Meetings App as the preferred app:

1. Sign in to the Microsoft Teams admin center.
2. In the left pane, under **Teams**, select **Teams upgrade settings**.
3. On the Teams upgrade page, under **App preferences**, select **Skype Meetings App** from the **Preferred app for users to join Skype for Business meetings** drop-down list.

    ![Choose Preferred app for users to join Skype for Business meetings.](media/teams-configure-skype-meetings-app-to-work-with-teams-image1.png)

## Known limitations

Users who use the Skype Meetings App with Teams are subject to the following limitations:

- Users can't change their video device.
- After a user is upgraded to Teams, if the user is in a meeting using the Skype Meetings App and then receives a call on Teams, the meeting in Skype Meetings App isn't placed on hold. Instead, the user is connected to both calls.

## More information

- [What is Skype Meetings App (Skype for Business Web App)](https://support.office.microsoft.com/article/what-is-skype-meetings-app-skype-for-business-web-app-1ff3d412-718a-4982-8ff2-a4992608cdb5)
- [Skype Meetings App minimum network requirements](/en-us/previous-versions/office/communications/mt845808%28v=ocs.16%29)