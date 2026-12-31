# DGCalendar

**English** · [한국어](README.ko.md) · [Website](https://dgcalendar.remerer.chatgpt.site/en/) · [Release notes](https://github.com/remerer/DGCalendar-releases/releases/tag/v0.1.7) · [Feedback](https://github.com/remerer/DGCalendar-releases/issues/new/choose)

See your events and tasks together on your Windows desktop. Add plans and check off tasks right on the monthly calendar. Use DGCalendar offline or connect Google Calendar and Google Tasks.

## Download v0.1.7

DGCalendar runs on **x64 PCs with Windows 10 (version 1809 or later) or Windows 11**. Both ZIPs have the same features and run without an installer.

| Download | Which one should I choose? |
| --- | --- |
| **[Standard ZIP](https://github.com/remerer/DGCalendar-releases/releases/download/v0.1.7/DGCalendar-0.1.7-win-x64.zip)** | Recommended for most PCs. If the app reports a missing Visual C++ runtime, install the [Microsoft Visual C++ Redistributable for x64](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist). |
| [Alternative ZIP](https://github.com/remerer/DGCalendar-releases/releases/download/v0.1.7/DGCalendar-0.1.7-win-x64-static-crt.zip) | Use this build if you cannot install the extra Microsoft component. |

Extract the **entire ZIP** to a new folder. Open the `DGCalendar` folder and run `DGCalendar.exe`. Keep the files together. Windows may show an unknown publisher warning because the app is unsigned.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/calendar-en-dark.png">
  <img src="docs/images/calendar-en-light.png" alt="DGCalendar monthly view in English with events, a multi-day trip, and tasks">
</picture>

*DGCalendar v0.1.7 with sample events and tasks. The app uses Korean when the Windows display language is Korean and English otherwise.*

## Choose where to save

Select the gear in the upper-right corner of the calendar to open **Settings**. You can also open it from the DGCalendar icon in the Windows notification area.

- **On this PC** — Start without signing in. Connecting Google later does not upload your local events or tasks.
- **With Google** — Open **Settings → Calendars → Connect Google**. Sign in through your browser, grant access to Calendar and Tasks, then choose which calendars to display. You don't need to set up an API key.

When you add an item, use **Save to** to choose this PC, a Google calendar, or a Google task list. DGCalendar syncs with Google every 15 minutes while connected. Select the refresh icon to sync sooner.

## Using the calendar

| To | Do this |
| --- | --- |
| Jump to a month | Select the arrow beside the month and year. Select the year to change it, then pick a month. **Today** brings you back. |
| Add an event or task | Select a date and click `+`, or double-click an empty part of a day. Use **Ctrl+Enter** to save. |
| Set a time or span several days | Clear **All day** to set times. For a multi-day event, open **Extend date range** and choose the last day to include. |
| Edit or delete | Select an item to open its details, then select the pencil or trash icon. |
| Complete or reopen a task | Select the circle to the left of its title to mark it complete. Select the check mark to reopen it. |
| Move or resize | Turn off **Settings → Behavior → Lock position and size**. Drag the top bar to move the calendar between monitors, or drag an edge or corner to resize it. |

### Quick entry

To type directly on the calendar, open **Settings → Behavior → Click actions**. Under **Empty space**, set **Double click** to **Quick event add** or **Quick task add**. Press **Enter** or click outside to save, or **Esc** to cancel.

## What's new in v0.1.7

In **Settings → Appearance**, choose **Light**, **Dark**, or **System** and adjust **Text size**. The calendar and its popups share the same theme. If you enable blur, it stays on as you move or resize the calendar. Outlines around text and icons fade as the background becomes more opaque.

Adjust **Intensity** under **Settings → Appearance → Background**.

| Intensity | Effect |
| --- | --- |
| **0** | Transparent background. |
| **1–50** | Accent colors get richer. With **Advanced visual effects** on, blur increases to its maximum at **50**. |
| **51–100** | Background opacity increases until the background is solid at **100**. |

In **Settings → Calendars**, choose **Event**, **Beside date**, or **Hidden** for each calendar. Use **Beside date** for anniversaries. For a holiday calendar, choose **Beside date** and check **Mark as holiday**.

Saturdays appear in blue, Sundays and holidays in red. Turn on **Shade weekends and holidays** in **Settings → Appearance** to highlight the entire day cell.

## Updating DGCalendar

In **Settings → About**, select **Check for updates** or enable **Update notifications** for a daily check. In v0.1.7, you install updates manually.

1. Download the ZIP from the [latest release](https://github.com/remerer/DGCalendar-releases/releases/latest).
2. Quit DGCalendar from the Windows notification area.
3. Extract the ZIP to a **new folder** and run `DGCalendar.exe` there. Your saved items and settings carry over.
4. If you use **Launch at Windows sign-in**, turn it on again under **Settings → Behavior** in the new copy.

## Help and privacy

You can report issues in English or Korean. To support the project from the app, select the coffee cup in **Settings → About**.

[Report a bug or suggest a feature](https://github.com/remerer/DGCalendar-releases/issues/new/choose) · [Privacy policy](https://dgcalendar.remerer.chatgpt.site/en/privacy) · [Support development](https://buymeacoffee.com/remerer)

<details>
<summary>Technical and distribution details</summary>

- DGCalendar stands for *Desktop with Google Calendar*. This repository hosts downloads and user guides. Both ZIPs include the .NET and Windows App SDK runtimes.
- The standard build uses the dynamic CRT. The alternative ZIP (`-static-crt.zip`) links the CRT statically into the Rust core. Both need the included `calendar_core.dll`.
- DGCalendar stores local data and settings in `%LOCALAPPDATA%\CalendarDesktop`. Google sign-in tokens and calendar data are encrypted for your Windows user account.
- The app executable and `calendar_core.dll` are unsigned. Compare the ZIP's SHA-256 hash with [SHA256SUMS.txt](https://github.com/remerer/DGCalendar-releases/releases/download/v0.1.7/SHA256SUMS.txt). The [release manifest](https://github.com/remerer/DGCalendar-releases/releases/download/v0.1.7/release-manifest.json) lists the files in each edition.

</details>

DGCalendar is an independent app and is unaffiliated with Google or Microsoft.
