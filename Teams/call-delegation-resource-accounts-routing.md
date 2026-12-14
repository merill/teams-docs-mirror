---
title: How calls are routed with call delegation for resource accounts - Microsoft Teams | Microsoft Learn
description: Learn how forwarding, Teams Phone Agent and auto attendant call flows, and concurrent call limits affect calls to a Teams Phone resource account with delegates.
canonicalUrl: https://learn.microsoft.com/en-us/microsoftteams/call-delegation-resource-accounts-routing
platformId: 3cd3ef4e-07b9-e954-7c2d-ab62af4c626b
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
ms.topic: concept-article
ms.service: msteams
ms.subservice: teams-calling
ms.localizationpriority: medium
audience: Admin
ai-usage: ai-assisted
document_id: 738b0482-4d9f-afe8-e1f3-357c58267a34
document_version_independent_id: 738b0482-4d9f-afe8-e1f3-357c58267a34
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness-pr/blob/live/Teams/call-delegation-resource-accounts-routing.md
site_name: Docs
depot_name: office.OfficeDocs-MicrosoftTeams
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-MicrosoftTeams/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: call-delegation-resource-accounts-routing
moniker_range_name: ''
source_path: Teams/call-delegation-resource-accounts-routing.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness/blob/public/Teams/call-delegation-resource-accounts-routing.md
---

# How calls are routed with call delegation for resource accounts - Microsoft Teams

Note

Call delegation on resource accounts is available only for customers participating in the private preview. A general availability date hasn't been set.

This article explains how incoming calls are handled with call delegation for resource accounts, also known as shared line appearance on resource accounts or office shared line. Unless noted, the examples assume the delegates are common area phones that are signed in and idle.

## Standalone resource account

A standalone resource account isn't associated with a Teams Phone Agent, auto attendant, or call queue. It doesn't support time-of-day routing. Set **Call forward type** to **Delegates** to ring delegates with permission to receive calls.

| Call forward type | Unanswered settings | What happens |
| --- | --- | --- |
| **Delegates** | A person | Eligible delegates ring. If no one answers within the configured ring time, the call forwards to that person |
| **Delegates** | A phone number | Eligible delegates ring. If no one answers within the configured ring time, the call forwards to that number |
| **Delegates** | Another resource account | Eligible delegates ring. If no one answers within the configured ring time, the call transfers to that resource account |
| **Delegates** | Shared voicemail via an auto attendant resource account | Eligible delegates ring. If no one answers within the configured ring time, the auto attendant can route the caller to shared voicemail |
| Direct forwarding to a destination | Not applicable | The call goes straight to the forwarding destination without ringing delegates first |

## Resource account associated with a Teams Phone Agent or auto attendant

Set the resource account's **Call forward type** to **None** if you want the Teams Phone Agent or auto attendant to handle incoming calls. Choose **Ring delegates first** separately for the business-hours, after-hours, and holiday call flows.

| Call forward type | Ring delegates first | Unanswered settings | What happens |
| --- | --- | --- | --- |
| **None** | On for the active call flow | An unanswered destination is configured | Eligible delegates ring without the Teams Phone Agent or auto attendant playing its opening menu. If no delegate answers, the call follows the configured unanswered route |
| **None** | Off | Not applicable | The regular Teams Phone Agent or auto attendant call flow runs |
| Direct forwarding to a destination | On or off | Not applicable | Forwarding takes precedence. The Teams Phone Agent or auto attendant call flow doesn't run |

## Send calls to delegates from a voice app

A Teams Phone Agent or auto attendant can use a menu option to direct callers to a standalone resource account that's configured to ring its delegates. This is separate from ringing delegates assigned to the Teams Phone Agent or auto attendant's own resource account.

## Concurrent call limit

**Maximum concurrent calls** controls how many calls the resource account can present to delegates at once. The limit applies to the resource account, not to each phone. If the limit is reached, extra incoming calls aren't presented to delegates. Configure an unanswered destination and verify that calls reach it when the limit is reached.

The number of line keys assigned to a phone doesn't change the concurrent call limit. For more information about what the keys show, see [Use shared line keys on Teams phones](phones/shared-line-keys-resource-accounts).