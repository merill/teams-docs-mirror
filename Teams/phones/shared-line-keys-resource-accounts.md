---
title: Use shared line keys on Teams phones - Microsoft Teams | Microsoft Learn
description: Learn to use shared line keys on Teams phones to answer, place, pick up, and join calls for a Teams Phone resource account.
canonicalUrl: https://learn.microsoft.com/en-us/microsoftteams/phones/shared-line-keys-resource-accounts
platformId: 9289ed94-16ed-b97c-10dc-54a61399e8b2
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftTeams
page_type: conceptual
breadcrumb_path: /microsoftteams/breadcrumb/toc.json
ms.suite: office
feedback_system: Standard
feedback_product_url: https://aka.ms/TeamsFeedback
recommendations: true
author: officedocspr5
ms.author: odocspr
manager: roykuntz
ms.date: 2026-11-25T00:00:00Z
ms.topic: how-to
ms.service: msteams
ms.subservice: itpro-devices
ms.localizationpriority: medium
ai-usage: ai-assisted
document_id: c3fe97e9-a612-e3d1-8c0e-d30365e99445
document_version_independent_id: c3fe97e9-a612-e3d1-8c0e-d30365e99445
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness-pr/blob/live/Teams/phones/shared-line-keys-resource-accounts.md
site_name: Docs
depot_name: office.OfficeDocs-MicrosoftTeams
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-MicrosoftTeams/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: phones/shared-line-keys-resource-accounts
moniker_range_name: ''
source_path: Teams/phones/shared-line-keys-resource-accounts.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness/blob/public/Teams/phones/shared-line-keys-resource-accounts.md
---

# Use shared line keys on Teams phones - Microsoft Teams

Note

Call delegation on resource accounts is available only for customers participating in the private preview. A general availability date hasn't been set.

With call delegation for resource accounts, also known as shared line appearance on resource accounts or office shared line, Teams phones can show a shared call on the same numbered line. Line keys show whether a line is idle, ringing, in use, or on hold. Use the keys to answer a call, make a call for the resource account, pick up a held call, or join an active call, depending on the permissions your admin assigns.

## Before you begin

Use a Teams phone already configured with shared line keys for the resource account you support. If you don't see the shared lines, contact your admin. For resource account settings and delegate permissions, see [Set up call delegation for resource accounts](../call-delegation-resource-accounts-setup).

## How line numbers are assigned

This article uses a resource account named **Front desk**, which could be the main number for a retail store. The common area phones at the front counter are its delegates. If each phone has four keys assigned to this resource account, the keys represent lines 1 through 4 for **Front desk**. Your phones use your resource account's name instead.

- A shared call presented to delegates uses a free line. Phones with a key for that line show the call on the same numbered line.
- A call keeps its line number when you put it on hold, pick it up from another phone, or join it.
- When a call ends, its line becomes free again.

The number of line keys on your phone doesn't set the number of calls the resource account can present to delegates. For more information about that limit, see [How calls are routed with call delegation for resource accounts](../call-delegation-resource-accounts-routing).

## Manage calls on a shared line

| Task | What to do |
| --- | --- |
| Answer an incoming call | Press the ringing line key or select **Answer**. The other delegate phones stop ringing for that call |
| Make a call for the resource account | Press an idle shared line key and dial the number. The call uses the resource account's number as caller ID |
| Pick up a held call | Press the shared line key for the held call. You need permission to pick up held calls |
| Join an active call | Press the shared line key for the active call. You need permission to join active calls |