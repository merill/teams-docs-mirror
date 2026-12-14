---
title: Setup - Authorized Users - Microsoft Teams | Microsoft Learn
description: Learn how to set up authorized users so they can change voice applications settings without access to the Teams admin center.
canonicalUrl: https://learn.microsoft.com/en-us/microsoftteams/aa-cq-setup-authorized-users
platformId: d910b3a9-867d-960f-0df4-e608ef17cd84
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftTeams
page_type: conceptual
breadcrumb_path: /microsoftteams/breadcrumb/toc.json
ms.suite: office
feedback_system: Standard
feedback_product_url: https://aka.ms/TeamsFeedback
recommendations: true
author: CLYVR
ms.author: colongma
manager: roykuntz
ms.reviewer: colongma
ms.topic: how-to
ms.tgt.pltfrm: cloud
ms.service: msteams
ms.subservice: teams-calling
audience: Admin
ms.date: 2026-11-30T00:00:00Z
ms.collection:
- M365-voice
- m365initiative-voice
- highpri
- tier1
f1.keywords: CSH
ms.custom:
- ms.teamsadmincenter.voice.voiceapplications.overview
- ms.teamsadmincenter.autoattendants.overview
- ms.teamsadmincenter.callqueues.overview
- Phone System
- seo-marvel-apr2020
ms.localizationpriority: medium
search.appverid: MET150
customer-intent: As a Teams Administrator, I want to set up authorized users so they can change voice applications configurations without access to the Teams admin center.
document_id: bdc17ac9-a82b-8705-fc77-5d0ecdcb2b56
document_version_independent_id: bdc17ac9-a82b-8705-fc77-5d0ecdcb2b56
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness-pr/blob/live/Teams/aa-cq-setup-authorized-users.md
site_name: Docs
depot_name: office.OfficeDocs-MicrosoftTeams
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-MicrosoftTeams/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: aa-cq-setup-authorized-users
moniker_range_name: ''
source_path: Teams/aa-cq-setup-authorized-users.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness/blob/public/Teams/aa-cq-setup-authorized-users.md
---

# Setup - Authorized Users - Microsoft Teams

This article is for IT pros and administrators who want to delegate Teams Phone Agent, Auto attendant, and Call queue change capabilities to users in their organization. This article describes the necessary steps to create an Authorized user.

Before you read this article, read [Plan for authorized users](aa-cq-plan-authorized-users) to understand the licensing and prerequisites for Auto Attendant and Call Queue authorized users.

An **authorized user** is a Teams user that a Teams admin center administrator authorizes to make configuration changes to voice applications. The user doesn't need to have access to the Teams admin center portal nor be assigned any administrative roles.

With the Queues App in Teams, you can give authorized users more control. They can set call routing for business hours, after hours, and holidays, and view real-time and historical metrics. For more information, see Set up Queues app for authorized users.

The authorized user can access these change configuration items through their Teams desktop client or Queues. For end user documentation, see [Manage your Call queue and Auto attendant greetings in Microsoft Teams](https://support.microsoft.com/office/52c741c6-8577-4faf-aa5a-c7853e0ab8f8).

For information on creating a Call queue or Auto attendant, see [Create a Call queue in Microsoft Teams](aa-cq-setup-call-queue) and [Set up a Microsoft Teams Auto attendant](aa-cq-setup-auto-attendant).

## Steps for setting up authorized users

To create an authorized user, you must complete the following steps:

- Step 1 - Assign licenses and enable users for voice
- Step 2 - Assign phone numbers to your users
- Step 3 - Create a Teams voice applications policy
- Step 4 - Assign the voice applications policy to the user
- Step 5 - Create an Auto attendant or Call queue and assign licensed resource accounts
- Step 6 - Assign authorized users to the relevant Auto attendant or Call queue
- Step 7 – Set up Queues app for authorized users (optional)

## Step 1: Assign licenses and enable users for voice

Note

In order for your users to use the Microsoft Teams Queues app, they need to have a Teams Phone and Teams Premium license assigned to them. For a complete list of authorized user settings that require a Teams Premium license, see [Manage Teams voice applications policies](aa-cq-manage-voice-applications-policies).

To assign a Teams Phone and Teams Premium license, do the following steps:

1. Use the Microsoft 365 admin center and go to **Billing** &gt; **Licenses**.
2. Select your Teams Phone license. On the product details page, select **Assign licenses** and assign the license to your users.
3. Select **Assign** once you're finished.
4. Repeat Steps 2 and 3 for a Teams Premium license.

Before you can enable voice for your users, you must assign a license to them first. To enable voice for your users, you can use the Teams admin center or PowerShell.

- In the Teams admin center, go to a **Users** &gt; **Manage users** and select the user you want to edit. Under the **Account** tab &gt; **Assigned phone number**, turn **Enterprise Voice** to **On** and select **Save**.
- For PowerShell, use the [Set-CsPhoneNumberAssignment](/en-us/powershell/module/teams/set-csphonenumberassignment) cmdlet and set the `-EnterpriseVoiceEnabled` parameter to `$true`.

## Step 2: Assign phone numbers to your users

If you haven't already done so, assign user phone numbers to your users. For more information, see [Manage phone numbers for users](assign-change-or-remove-a-phone-number-for-a-user).

## Step 3: Create a Teams voice applications policy

After assigning phone numbers to your users, you need to create a [Teams voice applications policy](aa-cq-manage-voice-applications-policies) that turns on the change functionality that the user needs and to assign that policy to the user.

## Step 4: Assign the voice applications policy to the user

Once you create your Teams voice applications policy, you need to individually assign it to users. To do this, you can use the Teams admin center or [Grant-CsTeamsVoiceApplicationsPolicy](/en-us/powershell/module/teams/grant-csteamsvoiceapplicationspolicy) cmdlet.

To learn about the different ways that you can assign policies to users, see [Assign policies to your users in Teams](policy-assignment-overview).

## Step 5: Create an Auto attendant or Call queue and assign licensed resource accounts

After assigning the voice applications policy to your users, if you haven't already done so, you need to create Auto attendants or Call queues that the user will be authorized to manage.

For more information, see [Set up Auto attendants](aa-cq-setup-auto-attendant) and [Set up Call queues](aa-cq-setup-call-queue).

## Step 6: Assign authorized users to the relevant Auto attendant or Call queue

The next step is assigning the user as an Authorized user to at least one Auto attendant or Call queue. There's a maximum of 15 authorized users per each Auto attendant or Call queue.

## Step 7: Set up Queues app for Authorized users (optional)

With Queues app, authorized users can access more configuration features and reports for Auto attendants and Call queues, such as call flow configuration for business hours, after hours, holidays, and real-time call queue and agent metrics. Queues app is available to authorized users with a Teams Premium and Teams Phone license.

For a complete list of features and licensing required for each, see [Manage voice applications policies](aa-cq-manage-voice-applications-policies).

For information on how to manage the Queues app, see [Manage the Queues app in Microsoft Teams](manage-queues-app).

## Authorized user examples

User 1 needs to be able to change Auto attendant business hours greetings and Call queue timeout shared voicemail greetings for *Auto attendant 1* and *Call queue 1*.

User 2 needs to be able to change Auto attendant after hours greetings for *Auto attendant 1*.

1. Create a *Teams voice applications policy* that enables the Auto attendant **Business Hours Greeting** and the Call queue **Timeout shared voicemail greeting**.
2. Assign this policy to User 1.
3. Create another *Teams voice applications policy* that enables the Auto attendant **After Hours Greeting**.
4. Assign this policy to User 2.
5. Assign both User 1 and User 2 as *Authorized users* for *Auto attendant 1*.
6. Assign User 1 as an *Authorized User* for *Call queue 1*.

Both User 1 and User 2 are now fully authorized users and have new configuration options available to them in their Teams desktop client once they sign out and sign back in.