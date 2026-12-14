---
title: Planning - Agents and Queues for Teams Phone Agent - Microsoft Teams | Microsoft Learn
description: Learn how Agents and Queues connects Copilot Studio voice agents to Teams Phone Agent for workflows such as billing and order status.
canonicalUrl: https://learn.microsoft.com/en-us/microsoftteams/aa-cq-plan-teams-phone-agent-agents-queues
platformId: c04fd160-fd13-3b92-9ae7-46f63e514daa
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
ms.topic: concept-article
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
customer-intent: As a Teams Administrator, I want to learn about the Agents and Queues option for Teams Phone Agent so I know when and how to use it within my organization.
document_id: 26b5a65b-1b99-6e00-1242-d34e59575ae9
document_version_independent_id: 26b5a65b-1b99-6e00-1242-d34e59575ae9
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness-pr/blob/live/Teams/aa-cq-plan-teams-phone-agent-agents-queues.md
site_name: Docs
depot_name: office.OfficeDocs-MicrosoftTeams
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-MicrosoftTeams/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: aa-cq-plan-teams-phone-agent-agents-queues
moniker_range_name: ''
source_path: Teams/aa-cq-plan-teams-phone-agent-agents-queues.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness/blob/public/Teams/aa-cq-plan-teams-phone-agent-agents-queues.md
---

# Planning - Agents and Queues for Teams Phone Agent - Microsoft Teams

Important

**Teams Phone Agent is now generally available.**

Submit a brief [Teams Phone & Voice AI Interest](https://go.microsoft.com/fwlink/?LinkId=2375305) intake form to indicate your interest in exploring Teams Phone Agent & Voice AI capabilities for your business.

**We want your feedback**

Help us improve Teams Phone Agent. [Share your feedback](https://go.microsoft.com/fwlink/?LinkId=2375134) on our planning and setup documentation, the Teams admin center experience, Teams Phone Agent features, or tell us about features and improvements you'd like to see.

This article is for IT pros and Teams administrators who want to learn about the **Agents and Queues** option for Teams Phone Agent.

## Agents and Queues

### Microsoft Copilot Studio

Note

Teams Phone supports Contact Center Intelligence voice agents (also referred to as the Customer conversation agents in Microsoft Copilot Studio) and Microsoft Copilot Studio agents built using the standard harness.

With Teams Phone Agent's integration with [Microsoft Copilot Studio (MCS)](/en-us/microsoft-copilot-studio/), organizations can create custom voice agents in MCS to attach to their Teams Phone Agent.

- Create specialized workflows, such as billing, prescription refill, and order status.
- Build in escalation flows that redirect to destinations such as users and call queues by using Tags.

Customers experience a seamless handoff between Teams Phone Agent and the MCS custom voice agent.

MCS custom agents that are published to the Teams Phone channel automatically appear in the **Agents and Queues** list.

## Licensing requirements

- [Auto Attendant and Call Queue](aa-cq-reference-prerequisites-licensing#base-licensing)
- [Teams Phone Agent](aa-cq-reference-prerequisites-licensing#teams-phone-agent)
- [Teams Phone Agent with Microsoft Copilot Studio](aa-cq-reference-prerequisites-licensing#teams-phone-agent-with-microsoft-copilot-studio)

## Known issues

None.