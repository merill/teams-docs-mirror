---
title: Set up call delegation for resource accounts - Microsoft Teams | Microsoft Learn
description: Learn how to configure delegates and call handling for a Teams Phone resource account, and test the setup.
canonicalUrl: https://learn.microsoft.com/en-us/microsoftteams/call-delegation-resource-accounts-setup
platformId: 862342b9-2563-f6cb-407d-1d7763d9011c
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
ms.subservice: teams-calling
ms.localizationpriority: medium
audience: Admin
ai-usage: ai-assisted
document_id: 730a7083-5393-bd89-5368-a3d5231f9d3c
document_version_independent_id: 730a7083-5393-bd89-5368-a3d5231f9d3c
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness-pr/blob/live/Teams/call-delegation-resource-accounts-setup.md
site_name: Docs
depot_name: office.OfficeDocs-MicrosoftTeams
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-MicrosoftTeams/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: call-delegation-resource-accounts-setup
moniker_range_name: ''
source_path: Teams/call-delegation-resource-accounts-setup.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness/blob/public/Teams/call-delegation-resource-accounts-setup.md
---

# Set up call delegation for resource accounts - Microsoft Teams

Note

Call delegation on resource accounts is available only for customers participating in the private preview. A general availability date hasn't been set.

This article describes how to set up call delegation for resource accounts, also known as shared line appearance on resource accounts or office shared line. For an overview, see [Call delegation for resource accounts](call-delegation-resource-accounts).

## Prerequisites

- Make sure the resource account and its delegates meet the [licensing and phone number requirements](call-delegation-resource-accounts#licensing-and-phone-number-requirements). For background on resource accounts and licensing, see [Manage Teams resource accounts](aa-cq-manage-resource-accounts).
- To ring delegates directly, start with a standalone resource account. To ring delegates from a Teams Phone Agent or auto attendant call flow, start with the resource account associated with that app.
- Identify the delegates who should handle calls and what each delegate needs to do.

## Choose the resource account type

| If you want to | Use this resource account type |
| --- | --- |
| Ring delegates for every call, without a menu or schedule | Standalone |
| Ring delegates during business hours and let a Teams Phone Agent or auto attendant handle after hours and holidays | Resource account associated with a Teams Phone Agent or auto attendant |
| Let callers reach delegates through a redirect or menu option in a Teams Phone Agent or auto attendant | Standalone resource account as the redirect target |

## Add delegates

1. In the [Teams admin center](https://admin.teams.microsoft.com), go to **Voice** &gt; **Resource accounts**. Select an existing resource account. If you don't have a suitable account, create one:

    1. Select **Add**. In the **Add resource account** pane, enter a **Display name** and **Username**, choose the **Resource account type** for your scenario, and select **Save**.
    2. In the Microsoft 365 admin center, go to **Users** &gt; **Active users** and select the new resource account. On the **Licenses and Apps** tab, assign a **Microsoft Teams Phone Resource Account** license and select **Save changes**. Use a license from your no-cost allocation if one is available.
    3. In the Teams admin center, return to **Voice** &gt; **Resource accounts**. Select the new account, select **Assign/unassign**, choose the phone number type and the number, and select **Save**. Then select the resource account to continue.
2. On the **Delegates** tab, select **Add** and choose up to 25 delegates.
3. Set each delegate's permissions. Grant only the permissions they need: **Receive calls**, **Make calls**, **Join active calls**, or **Pick up held calls**. Receive calls is required for the shared line keys experience, so make sure it's turned on for every delegate who uses shared line keys.
4. Set **Maximum concurrent calls** for the resource account. This setting controls how many calls can be presented to delegates at the same time. It doesn't assign line keys to phones.

## Configure call handling

Use the steps for your resource account type.

### Standalone resource account

1. On the resource account, open **Call handling and forwarding**.
2. Under **Call answering rules**, set **Call forward type** to **Delegates**.
3. Under **Unanswered settings**, select the destination for calls that delegates don't answer and set how long to ring before forwarding.
4. Select **Save**.

To send unanswered calls to shared voicemail, forward them to a resource account whose auto attendant routes calls to shared voicemail.

### Resource account associated with a Teams Phone Agent or auto attendant

1. On the resource account, open **Call handling and forwarding** and set **Call forward type** to **None** so the Teams Phone Agent or auto attendant can handle the call.
2. Configure **Unanswered settings** for calls that delegates don't answer, and select **Save**.
3. Go to **Voice** &gt; **Auto attendants** and open the Teams Phone Agent or auto attendant.
4. Turn on **Ring delegates first** for each call flow where you want to ring delegates instead of starting with the Teams Phone Agent or auto attendant menu: business hours, after hours, or holidays.
5. Select **Submit**.

Calls that enter a flow with **Ring delegates first** turned off follow the regular Teams Phone Agent or auto attendant call flow.

Important

If **Call forward type** is set to direct forwarding on the resource account, the forwarding takes precedence and the Teams Phone Agent or auto attendant call flow doesn't run.

For details on how these settings interact, see [How calls are routed with call delegation for resource accounts](call-delegation-resource-accounts-routing).

## Assign shared line keys

If delegates use Teams phones with shared line keys, assign keys for the resource account on each delegate phone. **Maximum concurrent calls** applies to the resource account, while the key assignment controls how many keys each phone shows. See [Use shared line keys on Teams phones](phones/shared-line-keys-resource-accounts) for what delegates can do with the assigned keys.

## Verify the setup

1. Call the shared number and verify that the call reaches the delegates you expect. For a Teams Phone Agent or auto attendant, test the call flows you configured.
2. Answer on one phone and verify that the other delegate phones stop ringing.
3. If your phones have shared line keys and the delegates have pickup permission, put the call on hold and pick it up from another phone.
4. Leave a call unanswered and verify that it reaches the configured destination.
5. If a delegate has permission to make calls on behalf of the resource account, place a test call and verify the caller ID.

## Use PowerShell

To view resource account calling settings, use [`Get-CsUserCallingSettings`](/en-us/powershell/module/teams/get-csusercallingsettings). To change forwarding, unanswered settings, or the concurrent call limit, see [`Set-CsUserCallingSettings`](/en-us/powershell/module/teams/set-csusercallingsettings).

For the auto attendant call flow option, see `RingResourceAccountDelegates` in [`New-CsAutoAttendantCallFlow`](/en-us/powershell/module/teams/new-csautoattendantcallflow).