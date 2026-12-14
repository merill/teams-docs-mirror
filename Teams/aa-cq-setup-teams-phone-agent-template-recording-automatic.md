---
title: Setup - Automatic Recording for Teams Phone Agent - Microsoft Teams | Microsoft Learn
description: Learn how to create an automatic recording template for Teams Phone Agent and apply it to record and transcribe inbound calls.
canonicalUrl: https://learn.microsoft.com/en-us/microsoftteams/aa-cq-setup-teams-phone-agent-template-recording-automatic
platformId: e0b51fb8-6e6e-d230-2924-448e7c1f4e22
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftTeams
page_type: conceptual
breadcrumb_path: /microsoftteams/breadcrumb/toc.json
ms.suite: office
feedback_system: Standard
feedback_product_url: https://aka.ms/TeamsFeedback
recommendations: true
author: pavellatif
ms.author: pavellatif
manager: roykuntz
ms.reviewer: colongma
ms.date: 2026-11-30T00:00:00Z
ms.topic: how-to
ms.tgt.pltfrm: cloud
ms.service: msteams
ms.subservice: teams-calling
search.appverid: MET150
ms.collection:
- M365-voice
- m365initiative-voice
- highpri
- tier1
audience: Admin
ms.localizationpriority: medium
f1.keywords: CSH
ms.custom:
- ms.teamsadmincenter.autoattendants.overview
- Phone System
- seo-marvel-apr2020
customer-intent: As a Teams administrator, I want to set up an automatic recording template for Teams Phone Agent and apply it to record and transcribe inbound calls.
document_id: 28188493-9052-1c56-a994-a4d3911de285
document_version_independent_id: 28188493-9052-1c56-a994-a4d3911de285
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness-pr/blob/live/Teams/aa-cq-setup-teams-phone-agent-template-recording-automatic.md
site_name: Docs
depot_name: office.OfficeDocs-MicrosoftTeams
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-MicrosoftTeams/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: aa-cq-setup-teams-phone-agent-template-recording-automatic
moniker_range_name: ''
source_path: Teams/aa-cq-setup-teams-phone-agent-template-recording-automatic.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness/blob/public/Teams/aa-cq-setup-teams-phone-agent-template-recording-automatic.md
---

# Setup - Automatic Recording for Teams Phone Agent - Microsoft Teams

This article is for IT pros and Teams administrators who want to create an automatic recording template for Teams Phone Agent and assign the template to a Teams Phone Agent to record and transcribe inbound calls.

## Planning and licensing review

### Planning

- [Overview of Teams Phone Agent, Auto Attendant, and Call Queue](aa-cq-plan-overview)
- [Recording calls](aa-cq-plan-recording#automatic-recording-for-teams-phone-agent)
- [Getting started](aa-cq-reference-getting-started)

### Licensing

- [Teams Phone Agent](aa-cq-reference-prerequisites-licensing#teams-phone-agent)
- [Auto Attendant and Call Queue](aa-cq-reference-prerequisites-licensing#base-licensing)

## Known issues

- Changes to the SharePoint site structure, file names, or permissions can cause access issues, permission errors, or automatic recording failures.
- To assign an automatic recording template to a Teams Phone Agent or manage its authorized users list, the Teams administrator must also be a SharePoint site administrator for the site used by the template. See [Teams Phone Agent management and SharePoint interaction](aa-cq-setup-teams-phone-agent-template-recording-automatic#teams-phone-agent-management-and-sharepoint-interaction) on how to avoid this issue.

## Prerequisites

- Ensure SharePoint site creation is enabled in the tenant (default is on). See [Manage site creation in SharePoint](/en-us/sharepoint/manage-site-creation).
- The SharePoint host must exist and must have been visited at least once before you create the template.

## Teams Phone Agent management and SharePoint interaction

The Teams administrator creating the automatic recording template becomes the SharePoint site admin of the template's associated site.

Tip

Microsoft recommends that all other Teams administrators be configured as SharePoint site admins. This will prevent issues when trying to reuse the SharePoint site in other templates or when trying to manage the authorized users on Teams Phone Agent with an automatic recording for template assigned.

## Automatic Recording template for Teams Phone Agent

An automatic recording template for Teams Phone Agent defines where, in SharePoint, recordings and transcripts will be stored as well as the prompts played to callers to let them know that recording is enabled.

An automatic recording template for Teams Phone Agent can be reused across multiple Teams Phone Agents.

### Create the automatic recording template for Teams Phone Agent

To create an **Automatic Recording** template in the [Teams admin center](https://go.microsoft.com/fwlink/p/?linkid=2066851):

1. Expand **Voice**.
2. Select **Templates and resources**.
3. Select **Templates**.
4. Select **Automatic Recording** as the template type.
5. Select **Add** to create a new Automatic Recording template.
6. Enter a **Name** for the template.
7. Enter a **Description** for the template.
8. Call recording is enabled by default. Disable call recording if required.
9. Transcription is enabled by default. Disable transcription if required.
10. Use the **Default** announcement or configure a **Custom announcement**.
    - The default announcement is: `This call will be recorded.`
    - Teams Phone Agent only supports the **greeting message** option.
11. Enter the **SharePoint host name**.
    - Example: contoso.sharepoint.com
    - The host must already exist and must have been visited in a standard browser before you create the template.
    - **This setting can't be modified once the template is created.**
12. Enter the **SharePoint site name**.
    - The site must be provisioned through the template creation process. Manually created SharePoint sites aren't supported and might cause access or permission errors. You can reuse sites provisioned through this process across multiple Automatic Recording for Teams Phone Agent templates.
    - **This setting can't be modified once the template is created.**
13. Select a user, preferably a Teams administrator, to be the **Recording Document Owner**.
    - This user can access the recording if there's a problem uploading it to SharePoint.
    - This access is only for upload failure situations.
14. Select **Save**.

### Assign the template to the Teams Phone Agent

1. In the [Teams admin center](https://go.microsoft.com/fwlink/p/?linkid=2066851), go to **Voice** &gt; **Auto attendants**.
2. Select the Teams Phone Agent you want to have automatic recording for.
3. On the **Templates** tab, scroll to find the **Automatic recording template** section.
4. Select the automatic recoding template template from the dropdown.
5. Select **Submit**.