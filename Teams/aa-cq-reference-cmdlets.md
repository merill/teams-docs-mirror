---
title: Reference - PowerShell cmdlets for voice applications - Microsoft Teams | Microsoft Learn
description: Find the PowerShell cmdlets you use to create and manage voice applications, including Teams Phone Agent, auto attendants, and call queues.
canonicalUrl: https://learn.microsoft.com/en-us/microsoftteams/aa-cq-reference-cmdlets
platformId: a74989a9-ae3b-2c6e-9d23-b7425cfccbed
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
ms.date: 2026-12-31T00:00:00Z
ms.topic: reference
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
ms.custom:
- Phone System
- seo-marvel-apr2020
- has-azure-ad-ps-ref
- azure-ad-ref-level-one-done
customer-intent: As a Teams Administrator, I want a reference list of all Teams cmdlets needed to fully manage voice applications configuration.
document_id: f9b9f205-5dee-ffcf-be6c-f01be1439cca
document_version_independent_id: f9b9f205-5dee-ffcf-be6c-f01be1439cca
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness-pr/blob/live/Teams/aa-cq-reference-cmdlets.md
site_name: Docs
depot_name: office.OfficeDocs-MicrosoftTeams
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-MicrosoftTeams/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: aa-cq-reference-cmdlets
moniker_range_name: ''
source_path: Teams/aa-cq-reference-cmdlets.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SkypeForBusiness/blob/public/Teams/aa-cq-reference-cmdlets.md
---

# Reference - PowerShell cmdlets for voice applications - Microsoft Teams

Important

**Teams Phone Agent is now generally available.**

Submit a brief [Teams Phone & Voice AI Interest](https://go.microsoft.com/fwlink/?LinkId=2375305) intake form to indicate your interest in exploring Teams Phone Agent & Voice AI capabilities for your business.

**We want your feedback**

Help us improve Teams Phone Agent. [Share your feedback](https://go.microsoft.com/fwlink/?LinkId=2375134) on our planning and setup documentation, the Teams admin center experience, Teams Phone Agent features, or tell us about features and improvements you'd like to see.

The following cmdlet references are for Microsoft Teams Phone Agent, Auto Attendants, and Call Queues.

## Teams Phone Agent

The following cmdlets are specific to Teams Phone Agent feature configuration. The Auto Attendant cmdlets must also be used to create a working Teams Phone Agent.

- [Get-CsMainlineAttendantFlow](/en-us/powershell/module/microsoftteams/get-csmainlineattendantflow)
- [New-CsMainlineAttendantAppointmentBookingFlow](/en-us/powershell/module/microsoftteams/new-csmainlineattendantappointmentbookingflow)
- [Get-CsMainlineAttendantAppointmentBookingFlow](/en-us/powershell/module/microsoftteams/get-csmainlineattendantappointmentbookingflow)
- [Set-CsMainlineAttendantAppointmentBookingFlow](/en-us/powershell/module/microsoftteams/set-csmainlineattendantappointmentbookingflow)
- [Remove-CsMainlineAttendantAppointmentBookingFlow](/en-us/powershell/module/microsoftteams/remove-csmainlineattendantappointmentbookingflow)
- [New-CsMainlineAttendantQuestionAnswerFlow](/en-us/powershell/module/microsoftteams/new-csmainlineattendantquestionanswerflow)
- [Get-CsMainlineAttendantQuestionAnswerFlow](/en-us/powershell/module/microsoftteams/get-csmainlineattendantquestionanswerflow)
- [Set-CsMainlineAttendantQuestionAnswerFlow](/en-us/powershell/module/microsoftteams/set-csmainlineattendantquestionanswerflow)
- [Remove-CsMainlineAttendantQuestionAnswerFlow](/en-us/powershell/module/microsoftteams/remove-csmainlineattendantquestionanswerflow)
- [Get-CsMainlineAttendantSupportedLanguages](/en-us/powershell/module/microsoftteams/get-csmainlineattendantsupportedlanguages)
- [Get-CsMainlineAttendantSupportedVoices](/en-us/powershell/module/microsoftteams/get-csmainlineattendantsupportedvoices)
- [Get-CsMainlineAttendantTenantInformation](/en-us/powershell/module/microsoftteams/get-csmainlineattendanttenantinformation)
- [Get-CsAutoAttendantSupportedTimeZone](/en-us/powershell/module/microsoftteams/Get-CsAutoAttendantSupportedTimeZone)

## Auto Attendant

The following cmdlets allow you to create and manage an Auto Attendant:

- [New-CsAutoAttendant](/en-us/powershell/module/microsoftteams/new-csautoattendant)
- [Get-CsAutoAttendant](/en-us/powershell/module/microsoftteams/get-csautoattendant)
- [Set-CsAutoAttendant](/en-us/powershell/module/microsoftteams/set-csautoattendant)
- [Update-CsAutoAttendant](/en-us/powershell/module/microsoftteams/update-csautoattendant)
- [Remove-CsAutoAttendant](/en-us/powershell/module/microsoftteams/remove-csautoattendant)
- [New-CsOnlineTimeRange](/en-us/powershell/module/microsoftteams/new-csonlinetimerange)
- [New-CsOnlineDateTimeRange](/en-us/powershell/module/microsoftteams/new-csonlinedatetimerange)
- [New-CsOnlineSchedule](/en-us/powershell/module/microsoftteams/New-CsOnlineSchedule)
- [Get-CsAutoAttendantHolidays](/en-us/powershell/module/microsoftteams/get-csautoattendantholidays)
- [Import-CsAutoAttendantHolidays](/en-us/powershell/module/microsoftteams/import-csautoattendantholidays)
- [Export-CsAutoAttendantHolidays](/en-us/powershell/module/microsoftteams/export-csautoattendantholidays)
- [New-CsAutoAttendantDialScope](/en-us/powershell/module/microsoftteams/New-CsAutoAttendantDialScope)
- [New-CsAutoAttendantPrompt](/en-us/powershell/module/microsoftteams/New-CsAutoAttendantPrompt)
- [New-CsAutoAttendantCallableEntity](/en-us/powershell/module/microsoftteams/New-CsAutoAttendantCallableEntity)
- [New-CsAutoAttendantMenuOption](/en-us/powershell/module/microsoftteams/New-CsAutoAttendantMenuOption)
- [New-CsAutoAttendantMenu](/en-us/powershell/module/microsoftteams/new-csautoattendantmenu)
- [New-CsAutoAttendantCallFlow](/en-us/powershell/module/microsoftteams/New-CsAutoAttendantCallFlow)
- [New-CsAutoAttendantCallHandlingAssociation](/en-us/powershell/module/microsoftteams/New-CsAutoAttendantCallHandlingAssociation)
- [Get-CsAutoAttendantStatus](/en-us/powershell/module/microsoftteams/Get-CsAutoAttendantStatus)
- [Get-CsAutoAttendantTenantInformation](/en-us/powershell/module/microsoftteams/Get-CsAutoAttendantTenantInformation)
- [Get-CsAutoAttendantSupportedLanguage](/en-us/powershell/module/microsoftteams/Get-CsAutoAttendantSupportedLanguage)
- [Get-CsAutoAttendantSupportedTimeZone](/en-us/powershell/module/microsoftteams/Get-CsAutoAttendantSupportedTimeZone)

For a step-by-step guide to creating an Auto Attendant with PowerShell, see [Creating Auto attendants with PowerShell cmdlets](aa-cq-setup-auto-attendant-cmdlets)

## Call Queue

The following cmdlets allow you to create and manage a Call Queue:

- [New-CsCallQueue](/en-us/powershell/module/microsoftteams/New-CsCallQueue)
- [Get-CsCallQueue](/en-us/powershell/module/microsoftteams/Get-CsCallQueue)
- [Set-CsCallQueue](/en-us/powershell/module/microsoftteams/Set-CsCallQueue)
- [Remove-CsCallQueue](/en-us/powershell/module/microsoftteams/Remove-CsCallQueue)

For a step-by-step guide to creating a Call Queue with PowerShell, see [Call Queues with PowerShell](aa-cq-setup-call-queue-cmdlets)

### Compliance Recording for Call Queues

The following cmdlets allow you to create and manage Compliance Recording for Call Queue templates:

- [New-CsComplianceRecordingForCallQueueTemplate](/en-us/powershell/module/microsoftteams/New-CsComplianceRecordingForCallQueueTemplate)
- [Get-CsComplianceRecordingForCallQueueTemplate](/en-us/powershell/module/microsoftteams/Get-CsComplianceRecordingForCallQueueTemplate)
- [Set-CsComplianceRecordingForCallQueueTemplate](/en-us/powershell/module/microsoftteams/Set-CsComplianceRecordingForCallQueueTemplate)
- [Remove-CsComplianceRecordingForCallQueueTemplate](/en-us/powershell/module/microsoftteams/Remove-CsComplianceRecordingForCallQueueTemplate)

### Shared call history

- [New-CsSharedCallQueueHistoryTemplate](/en-us/powershell/module/microsoftteams/New-CsSharedCallQueueHistoryTemplate)
- [Get-CsSharedCallQueueHistoryTemplate](/en-us/powershell/module/microsoftteams/Get-CsSharedCallQueueHistoryTemplate)
- [Set-CsSharedCallQueueHistoryTemplate](/en-us/powershell/module/microsoftteams/Set-CsSharedCallQueueHistoryTemplate)
- [Remove-CsSharedCallQueueHistoryTemplate](/en-us/powershell/module/microsoftteams/Remove-CsSharedCallQueueHistoryTemplate)

## Common cmdlets used by Teams Phone Agent, Auto Attendant, and Call Queue

The following cmdlets are also required to manage common components of Teams Phone Agent, Auto Attendant and Call Queue such as:

- Automatic Recording for Teams Phone Agent and Call Queue
- Users and Teams
- Resource accounts
- Teams Phone Resource Account licenses
- Phone number assignment
- Audio files (for Auto Attendant and Call Queues only)
- Supported languages (for Auto Attendant and Call Queue only)
- Supported languages and voices for Teams Phone Agent
- Supported time zones
- Voice applications policies

### Automatic Recording for Teams Phone Agent and Call Queue

The following cmdlets allow you to create and manage Automatic Recording templates:

- [New-CsAutoRecordingTemplate](/en-us/powershell/module/microsoftteams/New-CsAutoRecordingTemplate)
- [Get-CsAutoRecordingTemplate](/en-us/powershell/module/microsoftteams/Get-CsAutoRecordingTemplate)
- [Set-CsAutoRecordingTemplate](/en-us/powershell/module/microsoftteams/Set-CsAutoRecordingTemplate)
- [Remove-CsAutoRecordingTemplate](/en-us/powershell/module/microsoftteams/Remove-CsAutoRecordingTemplate)

### Users and Teams

- Users

    - [Get-CsOnlineUser](/en-us/powershell/module/microsoftteams/Get-CsOnlineUser)
- Teams:

    - [Get-Team](/en-us/powershell/module/microsoftteams/Get-Team)
    - [Get-TeamChannel](/en-us/powershell/module/microsoftteams/Get-TeamChannel)

### Resource accounts

- [New-CsOnlineApplicationInstance](/en-us/powershell/module/microsoftteams/New-CsOnlineApplicationInstance)
- [Find-CsOnlineApplicationInstance](/en-us/powershell/module/microsoftteams/Find-CsOnlineApplicationInstance)
- [Get-CsOnlineApplicationInstance](/en-us/powershell/module/microsoftteams/Get-CsOnlineApplicationInstance)
- [Set-CsOnlineApplicationInstance](/en-us/powershell/module/microsoftteams/Set-CsOnlineApplicationInstance)
- [New-CsOnlineApplicationInstanceAssociation](/en-us/powershell/module/microsoftteams/New-CsOnlineApplicationInstanceAssociation)
- [Get-CsOnlineApplicationInstanceAssociation](/en-us/powershell/module/microsoftteams/Get-CsOnlineApplicationInstanceAssociation)
- [Remove-CsOnlineApplicationInstanceAssociation](/en-us/powershell/module/microsoftteams/Remove-CsOnlineApplicationInstanceAssociation)
- [Get-CsOnlineApplicationInstanceAssociationStatus](/en-us/powershell/module/microsoftteams/Get-CsOnlineApplicationInstanceAssociationStatus)

### Teams Phone Resource Account licenses

- [Get-MgSubscribedSku](/en-us/powershell/module/microsoft.graph.identity.directorymanagement/get-mgsubscribedsku)
- [Set-MgUserLicense](/en-us/powershell/module/microsoft.graph.users.actions/set-mguserlicense)

### Phone number assignment

- [Get-CsPhoneNumberAssignment](/en-us/powershell/module/microsoftteams/Get-CsPhoneNumberAssignment)
- [Set-CsPhoneNumberAssignment](/en-us/powershell/module/microsoftteams/Set-CsPhoneNumberAssignment)

### Audio files (for Auto attendants and Call queues only)

- [Get-CsOnlineAudioFile](/en-us/powershell/module/microsoftteams/Get-CsOnlineAudioFile)
- [Import-CsOnlineAudioFile](/en-us/powershell/module/microsoftteams/Import-CsOnlineAudioFile)
- [Export-CsOnlineAudioFile](/en-us/powershell/module/microsoftteams/Export-CsOnlineAudioFile)
- [Remove-CsOnlineAudioFile](/en-us/powershell/module/microsoftteams/Remove-CsOnlineAudioFile)

### Supported languages (for Auto Attendant and Call Queue only)

- [Get-CsAutoAttendantSupportedLanguage](/en-us/powershell/module/microsoftteams/Get-CsAutoAttendantSupportedLanguage)

### Supported languages and voices for Teams Phone Agent

- [Get-CsMainlineAttendantSupportedLanguages](/en-us/powershell/module/microsoftteams/get-csmainlineattendantsupportedlanguages)
- [Get-CsMainlineAttendantSupportedVoices](/en-us/powershell/module/microsoftteams/get-csmainlineattendantsupportedvoices)

### Supported time zones

- [Get-CsAutoAttendantSupportedTimeZone](/en-us/powershell/module/microsoftteams/Get-CsAutoAttendantSupportedTimeZone)

### Voice applications policies

- [Get-CsTeamsVoiceApplicationsPolicy](/en-us/powershell/module/microsoftteams/Get-CsTeamsVoiceApplicationsPolicy)
- [Grant-CsTeamsVoiceApplicationsPolicy](/en-us/powershell/module/microsoftteams/Grant-CsTeamsVoiceApplicationsPolicy)
- [New-CsTeamsVoiceApplicationsPolicy](/en-us/powershell/module/microsoftteams/New-CsTeamsVoiceApplicationsPolicy)
- [Remove-CsTeamsVoiceApplicationsPolicy](/en-us/powershell/module/microsoftteams/Remove-CsTeamsVoiceApplicationsPolicy)
- [Set-CsTeamsVoiceApplicationsPolicy](/en-us/powershell/module/microsoftteams/Set-CsTeamsVoiceApplicationsPolicy)