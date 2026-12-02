---
layout: Conceptual
title: Manage intelligent recap for Teams meetings - Microsoft Teams | Microsoft Learn
canonicalUrl: https://learn.microsoft.com/en-us/microsoftteams/manage-intelligent-recap-meetings
breadcrumb_path: /microsoftteams/breadcrumb/toc.json
uhfHeaderId: MSDocsHeader-MicrosoftTeams
ms.suite: office
feedback_system: Standard
feedback_product_url: https://aka.ms/TeamsFeedback
recommendations: true
ms.author: huhu
author: Chibaheit
manager: jiazha
ms.reviewer: xiale
ms.date: 2026-12-02T00:00:00.0000000Z
ms.update-cycle: 180-days
ms.topic: how-to
ms.service: msteams
ms.subservice: meetings
audience: Admin
ms.localizationpriority: medium
search.appverid: MET150
f1.keywords:
- CSH
ms.custom: 
ms.collection:
- magic-ai-copilot
description: Learn how to use meeting policies to manage intelligent recap and expiration of AI summary documents for Microsoft Teams meetings.
locale: en-us
document_id: 5c30ad6d-387d-c551-3d12-69f138a6bdd9
document_version_independent_id: 5c30ad6d-387d-c551-3d12-69f138a6bdd9
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness-pr/blob/live/Teams/manage-intelligent-recap-meetings.md
site_name: Docs
depot_name: office.OfficeDocs-MicrosoftTeams
page_type: conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-MicrosoftTeams/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: manage-intelligent-recap-meetings
moniker_range_name: 
monikers: []
item_type: Content
source_path: Teams/manage-intelligent-recap-meetings.md
cmProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/63959238-cb90-4871-a33d-4a5519097e47
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/46e3c7c4-fe77-4a6e-b40a-44c569819fa5
spProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/78d87f42-5582-4a6b-90be-7db2f12b34e6
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/d0c6fab8-2d7d-4bb0-bf40-589e08d7c132
platformId: cd273114-1dd5-8428-2d2b-c023532586a5
---

# Manage intelligent recap for Teams meetings - Microsoft Teams | Microsoft Learn

**APPLIES TO:**![Image of a checkmark for yes](/en-us/office/media/icons/success-teams.png)Meetings ![Image of an x for No](/en-us/office/media/icons/cancel-teams.png)Events ![Image of an x for No](/en-us/office/media/icons/cancel-teams.png)Calls

As an admin, you use Teams meeting policies to control intelligent recap for meetings created by organizers who are assigned the policy. You can enable or disable intelligent recap for meetings with or without a saved transcript without changing the **Copilot** setting in the policy.

Where the meeting type controls are available, you can also set different default values for meetings with saved transcripts and meetings without a saved transcript. For meetings without a saved transcript, you can also set when AI summary documents expire.

Changes to the intelligent recap policy apply to newly created meetings. The meeting type controls apply when `AllowIntelligentRecap` is `$true`. Existing recaps from meetings with saved transcripts aren't affected by policy changes.

## Enable intelligent recap

Intelligent recap is enabled by default in Teams meeting policies.

If you previously turned it off, use the [Set-CsTeamsMeetingPolicy](/en-us/powershell/module/microsoftteams/set-csteamsmeetingpolicy) cmdlet and set `-AllowIntelligentRecap` to `$true`.

```powershell
Set-CsTeamsMeetingPolicy -Identity "SalesMeetingPolicy" -AllowIntelligentRecap $true
```

Enabling intelligent recap doesn't override the settings for each meeting type or the [prerequisites](intelligent-recap-without-saving-transcripts#prerequisites) for intelligent recap without saving transcripts. These prerequisites include a Microsoft Copilot license, the **Copilot** meeting option set to **Only during the meeting**, and no recording or persistent transcription started. For more information about how to configure the Copilot policy setting, see [Manage Microsoft Copilot in Teams meetings and events](copilot-teams-transcription).

## Turn off intelligent recap

To turn off intelligent recap for both meeting types, use the [Set-CsTeamsMeetingPolicy](/en-us/powershell/module/microsoftteams/set-csteamsmeetingpolicy) cmdlet and set `-AllowIntelligentRecap` to `$false`.

```powershell
Set-CsTeamsMeetingPolicy -Identity "SalesMeetingPolicy" -AllowIntelligentRecap $false
```

This setting takes precedence over the meeting type controls. The intelligent recap option isn't available in **Meeting options** for meetings where the policy turns it off. This setting doesn't turn off Copilot.

## Configure intelligent recap by meeting type

You can use the Teams admin center or PowerShell to configure intelligent recap by meeting type.

Note

The meeting type controls are currently rolling out and might not be available in your tenant yet. These controls apply to newly created meetings when `AllowIntelligentRecap` is `$true`.

### Use the Teams admin center

1. In the left navigation of the Teams admin center, go to **Meetings** &gt; **Meeting policies**.
2. Select the policy you want to change.
3. Under **Copilot and other AI**, choose one of the **Intelligent recap** options: **For all meetings**, **Only for transcribed meetings**, or **Off**.

    | Preset option | Meetings without a saved transcript | Meetings with a saved transcript |
    | --- | --- | --- |
    | **For all meetings** | On by default. Organizers can turn it off. | On by default. Organizers can turn it off. |
    | **Only for transcribed meetings** | Off. Organizers can't turn it on. | On by default. Organizers can turn it off. |
    | **Off** | Off. Organizers can't turn it on. | Off. Organizers can't turn it on. |
4. Select **Save**.

### Use PowerShell

Use `-IntelligentRecapForEphemeralMeetings` for meetings without a saved transcript and `-IntelligentRecapForTranscribedMeetings` for meetings with a saved transcript. You can configure the two settings independently.

To set intelligent recap to off by default for meetings without a saved transcript while allowing organizers to turn it on, run:

```powershell
Set-CsTeamsMeetingPolicy -Identity "SalesMeetingPolicy" `
    -IntelligentRecapForEphemeralMeetings DefaultDisabledUserOverrideEnabled
```

For meetings with a saved transcript, use `-IntelligentRecapForTranscribedMeetings` with the same value. The Teams admin center shows **Custom configuration** for these settings, not **Off**.

## Configure expiration for AI summary documents

Note

This setting currently applies only to AI summary documents from meetings without a saved transcript. Support for setting expiration for documents from meetings with a saved transcript is in development.

Teams stores AI summary documents in the Meetings folder of the meeting organizer's OneDrive. By default, they expire after 120 days. You can change the expiration period in the Teams admin center or by using PowerShell.

### Use the Teams admin center

1. In the left navigation of the Teams admin center, go to **Meetings** &gt; **Meeting policies**.
2. Select an existing policy or create a new one.
3. Under **Copilot and other AI**, next to **Set a default expiration time for Intelligent Recap .docx files for non-transcribed meetings**, enter the number of days that documents are retained. You can specify a value from **1** to **9999** days, or **-1** for no expiration.
4. Select **Save**.

### Use PowerShell

Use the [Set-CsTeamsMeetingPolicy](/en-us/powershell/module/microsoftteams/set-csteamsmeetingpolicy) cmdlet with the `-IntelligentRecapDocxFileExpirationDays` parameter.

The following example sets the default expiration time to 180 days.

```powershell
Set-CsTeamsMeetingPolicy -Identity "SalesMeetingPolicy" -IntelligentRecapDocxFileExpirationDays 180
```