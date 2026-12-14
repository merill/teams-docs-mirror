---
title: Setup - Shared Call History template for Auto Attendant - Microsoft Teams | Microsoft Learn
description: Learn how to set up a Shared Call History template for auto attendants and assign it to an auto attendant.
canonicalUrl: https://learn.microsoft.com/en-us/microsoftteams/aa-cq-setup-auto-attendant-template-shared-history
platformId: bced9d62-9bd4-527a-7480-c97fea067919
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
- ms.teamsadmincenter.callqueues.overview
- Phone System
- seo-marvel-apr2020
customer-intent: As a Teams Administrator, I want to learn how to set up a Shared Call History template for auto attendants.
document_id: 7c30e432-aac0-393b-7ea1-14a975ea7fd3
document_version_independent_id: 7c30e432-aac0-393b-7ea1-14a975ea7fd3
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness-pr/blob/live/Teams/aa-cq-setup-auto-attendant-template-shared-history.md
site_name: Docs
depot_name: office.OfficeDocs-MicrosoftTeams
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-MicrosoftTeams/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: aa-cq-setup-auto-attendant-template-shared-history
moniker_range_name: ''
source_path: Teams/aa-cq-setup-auto-attendant-template-shared-history.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness/blob/public/Teams/aa-cq-setup-auto-attendant-template-shared-history.md
---

# Setup - Shared Call History template for Auto Attendant - Microsoft Teams

This article is for IT pros and Teams administrators who want to set up Shared Call History for auto attendants.

## Planning and licensing review

### Planning

- [Shared Call History](aa-cq-plan-shared-call-history)

### Licensing

- [Auto Attendant and Call Queue](aa-cq-reference-prerequisites-licensing#base-licensing)
- [Queues App](aa-cq-reference-prerequisites-licensing#queues-app)

## Known issues

None.

## What's new in Auto Attendant (last six months)

- December 10, 2026
    - Selecting a [male or female voice](aa-cq-setup-auto-attendant#voice) is now available through Teams admin center.
- November 16, 2026
    - Dial by name enhanced search context for [multiple users with the same name](aa-cq-setup-auto-attendant#multiple-users-with-the-same-name)
- September 29, 2026
    - [Historical reporting](aa-cq-report-historical) updated.

## Shared Call History template

The Shared Call History template is used for both call queues and auto attendants.

This Shared Call History for auto attendants article describes the auto attendant options highlighted in the following image:

[![Screenshot showing the Shared Call History template with the auto attendant portion highlighted.](media/aa-cq/aa-cq-setup-auto-attendant-shared-history.png)](media/aa-cq/aa-cq-setup-auto-attendant-shared-history.png#lightbox)

See [Shared Call History for call queues](aa-cq-setup-call-queue-template-shared-history) for details on configuring Shared Call History for call queues.

## Auto attendants - shared voicemail

Authorized users and voicemail group members can see an evolving history of shared voicemails.

Note

Authorized users and voicemail group members require Queues App to see the Shared Call History for auto attendant information.

## Shared Call History templates

A Shared Call History template defines who can see the auto attendant shared voicemail history.

The same Shared Call History template can be used across multiple auto attendants.

When a Shared Call History template is changed, all the auto attendants that reference the template are also changed.

### Create the Shared Call History template

1. In the [Teams admin center](https://go.microsoft.com/fwlink/p/?linkid=2066851), go to **Voice** &gt; **Templates and resources**.
2. Select **Templates**.
3. Select **Shared Call History** as the template type.
4. Select **Add** to create a new Shared Call History template.
5. Enter a name for the template.
6. Enter a description for the template.
7. Select the appropriate **Auto attendant and shared voicemails permissions** level.
8. Select **Save**.

### Assign the template to the auto attendant

1. In the [Teams admin center](https://go.microsoft.com/fwlink/p/?linkid=2066851), go to **Voice** &gt; **Auto attendants**.
2. Select the auto attendant you want to configure Shared Call History for.
3. At any location where calls are redirected to **Voicemail**, the **Shared Call History template** is shown.
4. Select the appropriate Shared Call History template from the dropdown.
5. Select **Submit**.

Note

It's not possible to have a different Shared Call History template on the Business hours, After hours, or Holiday call flows if the same shared voicemail destination is used.