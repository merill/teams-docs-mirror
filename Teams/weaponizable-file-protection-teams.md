---
layout: Conceptual
title: Weaponizable file protection in Microsoft Teams - Microsoft Teams | Microsoft Learn
canonicalUrl: https://learn.microsoft.com/en-us/microsoftteams/weaponizable-file-protection-teams
breadcrumb_path: /microsoftteams/breadcrumb/toc.json
uhfHeaderId: MSDocsHeader-MicrosoftTeams
ms.suite: office
feedback_system: Standard
feedback_product_url: https://aka.ms/TeamsFeedback
recommendations: true
author: LanaChin8
ms.author: v-lanchin
manager: v-jesserowe
ms.reviewer: yilyang
ms.date: 2026-12-03T00:00:00.0000000Z
ms.topic: how-to
ms.service: msteams
ms.subservice: msteams-admin
audience: admin
description: Learn how to manage weaponizable file protection for your users in Microsoft Teams.
ms.localizationpriority: high
search.appverid: MET150
f1.keywords:
- NOCSH
ms.collection:
- M365-collaboration
- remotework
- teams-security
- trust-pod
ms.custom:
- Security
locale: en-us
document_id: d9eda956-a869-7b4a-2b25-d2a6418a9cde
document_version_independent_id: d9eda956-a869-7b4a-2b25-d2a6418a9cde
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness-pr/blob/live/Teams/weaponizable-file-protection-teams.md
site_name: Docs
depot_name: office.OfficeDocs-MicrosoftTeams
page_type: conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-MicrosoftTeams/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: weaponizable-file-protection-teams
moniker_range_name: 
monikers: []
item_type: Content
source_path: Teams/weaponizable-file-protection-teams.md
cmProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/63959238-cb90-4871-a33d-4a5519097e47
spProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/78d87f42-5582-4a6b-90be-7db2f12b34e6
platformId: 19557364-f1bb-904f-9f54-c4ee347e5fe2
---

# Weaponizable file protection in Microsoft Teams - Microsoft Teams | Microsoft Learn

Enhanced security protection in Microsoft Teams automatically blocks messages that contain potentially weaponizable file types in chats and channels. This feature helps protect your organization from file-based attacks by preventing unsafe content from being shared in Teams conversations.

Weaponizable file protection is turned on by default, and all users in the organization have file protection applied to their Teams messages. As an admin, you can turn the feature off or on, and when it's on, use the Microsoft-recommended default list of blocked file extensions or define a custom list based on your organization's security needs.

## How weaponizable file type protection works in Teams

At a high level, here's how this feature works in Teams:

1. A user attempts to send a message containing an attachment with a weaponizable file type.
2. Teams automatically scans the message and identifies files with weaponizable extensions.
3. If a blocked file type is detected, Teams prevents the message from being delivered and displays notifications to both sender and recipients.

Note

Weaponizable file protection doesn't apply to users' chats with themselves.

## Turn off or turn on weaponizable file protection

You can turn off or turn on weaponizable file protection in the Teams admin center or by using PowerShell.

### Use the Teams admin center

To turn weaponizable file protection off or on:

1. Sign in to the [Teams admin center](https://admin.teams.microsoft.com/).
2. In the left navigation, go to **Messaging** &gt; **Messaging settings**.
3. Under **Messaging safety**, turn the **Weaponizable file protection** toggle **Off** or **On**.
4. Select **Save**.

### Use PowerShell

Use the [Set-CsTeamsMessagingConfiguration](/en-us/powershell/module/microsoftteams/set-csteamsmessagingconfiguration) cmdlet with the `-FileTypeCheck` parameter.

Examples:

```powershell
Set-CsTeamsMessagingConfiguration -FileTypeCheck "Disabled" -Identity Global
```

```powershell
Set-CsTeamsMessagingConfiguration -FileTypeCheck "Enabled" -Identity Global
```

## Default blocked file extensions

When weaponizable file protection is turned on, Teams blocks the following file extensions that are commonly associated with malware and security threats:

`ace, ani, apk, app, appx, arj, bat, cab, cmd, com, deb, dex, dll, docm, elf, exe, hta, img, iso, jar, jnlp, kext, lha, lib, library, lnk, lzh, macho, msc, msi, msix, msp, mst, pif, ppa, ppam, reg, rev, scf, scr, sct, sys, uif, vb, vbe, vbs, vxd, wsc, wsf, wsh, xll, xz, z`

The default list is automatically updated by Microsoft.

To define a custom list, see Customize file extensions blocked by weaponizable file protection.

## Customize file extensions blocked by weaponizable file protection

When weaponizable file protection is turned on, you can use the Teams admin center or PowerShell to customize which file extensions are blocked. Consider the following when using a custom list:

- Your organization no longer receives automatic updates to the Microsoft-recommended default list.
- You can select **Reset to default** to reset the configuration to the default list at any time to resume receiving automatic updates.

### Use the Teams admin center

To create a custom list of file extensions blocked by weaponizable file protection:

1. Sign in to the [Teams admin center](https://admin.teams.microsoft.com/).
2. In the left navigation, go to **Messaging** &gt; **Messaging settings**.
3. Under **Messaging safety**, turn the **Weaponizable file protection** toggle **On** (if it isn't already).
4. In the file extensions list, do the following:

    [![Screenshot of the file extension list, showing options to add and delete file extensions.](media/weaponizable-file-protection.png)](media/weaponizable-file-protection.png#lightbox)

    - To add a file extension, select **Add**. In the **Add extensions** pane, search for or enter the file extensions that you want to add, and then select **Add**.
    - To remove a file extension, select the check box next to the file extensions you want to remove, and then select **Delete**.
5. Select **Save**.

### Use PowerShell

Use the [Set-CsTeamsMessagingConfiguration](/en-us/powershell/module/microsoftteams/set-csteamsmessagingconfiguration) cmdlet with the following parameters:

- `-FileTypeCustomizationSetting`: Specifies which block list to use.

    - `MicrosoftRecommendedBlockList`: Uses the Microsoft-recommended default list
    - `CustomBlockList`: Uses a custom list with the file extensions specified in -FileTypeBlockList.
- `-FileTypeBlockList`: Specifies the file extensions to block when `CustomBlockList` is used. You can specify 1 to 250 file extensions, with a maximum of 30 characters per extension.

Example:

```powershell
Set-CsTeamsMessagingConfiguration -FileTypeCustomizationSetting CustomBlockList -FileTypeBlockList <file extensions> 
```

## User experience in Teams

Here’s an overview of the user experience. For more information, see [Make sure chats, links, and files are secure in Microsoft Teams](https://support.microsoft.com/teams/troubleshooting/make-sure-chats-links-and-files-are-secure-in-microsoft-teams).

### Sender experience

When a user sends a message that contains a weaponizable file, both the file attachment and the entire message content are blocked. As the sender, the user:

- Sees a blocked message indicator in the chat or channel.
- Receives a notification explaining why the message was blocked.
- Can edit the original message to remove the blocked file.
- Can resend the message after the blocked file is removed.

### Recipient experience

When someone attempts to send a message that contains a weaponizable file, the recipient:

- Sees an indication that the message was blocked due to security concerns.
- Can't view the blocked message content or download the file.
- Receives different levels of detail depending on their Teams client version.

### External collaboration

When collaborating with users from external organizations, weaponizable file protection follows these rules:

- If any organization in the conversation has weaponizable file protection enabled, the protection applies to everyone.
- Messages that contain blocked file extensions are blocked for all when any participating organization has the feature enabled.