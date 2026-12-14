---
title: Configure an Exchange hybrid organization - Microsoft Teams | Microsoft Learn
description: Learn how to configure an Exchange hybrid organization for use with Microsoft Teams to ensure Group memberships are synchronized.
canonicalUrl: https://learn.microsoft.com/en-us/microsoftteams/exchange-hybrid-organization
platformId: 3c277c63-2ed5-04f2-8904-b7f0b849fd3d
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftTeams
page_type: conceptual
breadcrumb_path: /microsoftteams/breadcrumb/toc.json
ms.suite: office
feedback_system: Standard
feedback_product_url: https://aka.ms/TeamsFeedback
recommendations: true
author: DivySri-RK
ms.author: divyasrirk
manager: jtremper
ms.date: 2017-09-25T00:00:00Z
ms.topic: article
audience: admin
ms.service: msteams
ms.subservice: msteams-admin
f1.keywords: NOCSH
ms.localizationpriority: medium
search.appverid: MET150
ms.collection: M365-collaboration
ms.custom: seo-marvel-apr2020
document_id: 20c0a619-c505-73a3-d815-58b384dc9a61
document_version_independent_id: 78b91880-6d1e-a9dc-6099-7a0a15b96a4a
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness-pr/blob/live/Teams/Exchange-hybrid-organization.md
site_name: Docs
depot_name: office.OfficeDocs-MicrosoftTeams
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-MicrosoftTeams/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: exchange-hybrid-organization
moniker_range_name: ''
source_path: Teams/Exchange-hybrid-organization.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness/blob/public/Teams/Exchange-hybrid-organization.md
---

# Configure an Exchange hybrid organization - Microsoft Teams

Generally, you should not have to configure any Exchange Online functionality for use with Microsoft Teams. However, for Exchange Hybrid scenarios, there are steps necessary to ensure Group memberships are synchronized between Exchange Server (on-premises) and Exchange Online. This involves enablement of Group Writeback functionality in Microsoft Entra Connect along with various initialization scripts: [Configure Microsoft 365 Groups with on-premises Exchange hybrid](/en-us/exchange/hybrid-deployment/set-up-microsoft-365-groups).