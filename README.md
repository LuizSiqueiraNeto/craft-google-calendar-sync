# Craft ↔ Google Calendar with Apps Script

**V46 beta** synchronizes Craft tasks with a dedicated Google Calendar. The complete script is in [Code.gs](Code.gs). V46 requires a Craft API key and a successful connection check before it enables synchronization. [Upgrading from V45?](#upgrade-from-v45)

> **Beta software:** Start with a test Craft space and calendar. Synchronization can edit tasks and reminders, create or move events, and delete events linked to tasks removed from Craft. Back up important data before using it with your main space and calendar.

## License and responsibility

This project is released under the [MIT License](LICENSE). Anyone may copy, modify, use, distribute, or sell it, including for commercial purposes. The copyright notice and license text must remain in copies or substantial portions of the software. The software is provided **as is**, without warranty; the authors disclaim liability for data loss, damage, or other claims arising from its use, as stated in the license. This disclaimer does not guarantee the same legal effect in every jurisdiction.

The beta label describes its testing status; it does not restrict any permission granted by the MIT License.

## How it works

Craft holds the task; Google Calendar displays its time block. The script reads tasks and reminders through the [Craft API](https://connect.craft.do/api-docs/space), reads events through Apps Script `CalendarApp`, and compares both sides with last sync markers in event descriptions. The link uses the task block ID, not its title.

| In Craft | In Google Calendar |
| --- | --- |
| Scheduled date without a time | All-day event |
| Scheduled date and timed reminder | Event on that date at that time |
| `#min15`, `#min30`, `#min45`, or `#min60` in task text | Duration of 15, 30, 45, or 60 minutes |
| Timed task without a duration tag | Defaults to 15 minutes and adds `#min15` to the task |
| Open, completed, or canceled task | Event title starts with ❇️, ✅, or ❎ |
| Recurring task | Next occurrence keeps the same task ID; a completed or canceled occurrence may remain as calendar history |

The script searches 14 days back and 14 days ahead (`SYNC_DAYS_AHEAD`). Events outside this window are not included in normal searches. It uses the calendar's time zone; keep that consistent with Craft's intended time zone.

### Links, conflicts, and deletion

- Event descriptions contain `[CRAFT_BLOCK_ID:...]` and `LAST_SYNC_*` markers. Keep these markers intact.
- Moving or resizing a timed event can update the date, reminder, and duration tag in Craft. Changing a Craft duration tag adjusts the event.
- Moving a one-off timed task to another day in Craft moves its linked event and timed reminder together, keeping the reminder's local clock time. This also repairs an older task whose scheduled date moved while its reminder stayed on the previous event date.
- Moving an all-day event changes the task date after an initial run records `LAST_SYNC_DATE`.
- Completing or canceling a recurring occurrence can preserve its old event as history and create the next one. Completing it in Craft is the more predictable approach.
- A completed one-off task can remain as a historical Calendar event without a Craft reminder. The script does not recreate a reminder for a completed task or a time that has already passed.
- XML-like presentation tags around or inside Craft task text are omitted from Calendar event titles, while their text content remains. Existing linked events receive the cleaned title on the next sync.
- When both sides change before a run, conflict resolution depends on the field. Avoid editing the same item simultaneously.
- Deleting a Craft task can remove its linked pending event. Deleting only the calendar event may cause the script to recreate it while the Craft task exists.

Craft distinguishes a scheduled task date from a **timed reminder**. This script reads both. The reminders API is experimental and subject to the conditions of your Craft connection; see the [Craft API documentation](https://connect.craft.do/api-docs/space).

Craft may reject setting a reminder to a time that has already passed. In that case the sync reports the failed task in Apps Script **Executions**; choose a future time in Craft and run it again.

## Upgrade from V45

1. Keep the existing Apps Script project, calendar and event markers. If you customized the calendar name in the old code, record it for the `CALENDAR_NAME` property. Preserve `REMOTE_SYNC_TOKEN` if you use a shortcut.
2. Pause any scheduled calls or shortcuts during the upgrade. Replace the entire script with [Code.gs](Code.gs) and save it **before** changing the connection properties. A previously deployed web app can still run its old code until you update the deployment.
3. Follow [the setup steps](#setup) using the existing calendar. Run `testCraftConnection`, verify the space and calendar in the execution log, then run `activateSync`. Existing triggers can resume as soon as activation succeeds. Run `syncCraftWithGoogleCalendar` and inspect **Executions**. Keep your existing trigger if it already watches the right calendar.
4. For Apple Shortcuts, update the existing deployment under **Deploy → Manage deployments → Edit → New version → Deploy**. Keeping the deployment and `REMOTE_SYNC_TOKEN` preserves the shortcut URL. Verify one call, then resume scheduled calls. Revoke the old Craft connection when it is no longer needed.

## Setup

### 1. Prepare Craft and Google Calendar

Create a Craft API connection with **API key authentication** and access to the whole space. The script reads connection metadata, blocks, tasks and reminders. It also updates tasks and reminders. Check that the [reminders API](https://connect.craft.do/api-docs/space) is available. Create at least one test task so the connection check can verify task access.

Create a dedicated calendar in Google Calendar or reuse the calendar already linked to this space. Give it a unique name. V46 stops if the name matches zero or multiple calendars. Check the calendar time zone before you start.

### 2. Configure, test and activate

Create a standalone [Apps Script project](https://script.google.com/) or open your existing one. Replace the contents of `Code.gs` with [this script](Code.gs), save it and set the project time zone. Under **Project Settings → Script Properties**, add the following values.

| Property | Value |
| --- | --- |
| `CRAFT_API_BASE` | The HTTPS base URL of your Craft connection, for example `https://connect.craft.do/links/YOUR_ID/api/v1`. Omit query parameters. |
| `CRAFT_API_KEY` | The key for that same connection. The script sends it as a Bearer token. |
| `CALENDAR_NAME` | Optional. Defaults to `Task-Craft`. Set this to the exact name of your dedicated calendar if different. |

Keep the URL and key in [Script Properties](https://developers.google.com/apps-script/guides/properties). Only grant project edit access to people you trust with those values. Keep them out of source code, screenshots, logs and shortcut URLs.

1. Run `testCraftConnection` and grant the requested permissions. This read-only check reports the space name, task count, reminder count and calendar. Verify them before continuing. If linked events exist in the search window, at least one must match a visible task. The check does not exercise write access.
2. Run `activateSync`. It repeats the checks and saves a configuration fingerprint in `CRAFT_V46_ACTIVE`. It does not create triggers or change tasks or events.
3. Run `syncCraftWithGoogleCalendar`. Inspect the test task, the dedicated calendar and **Executions** before installing a trigger.

Changing the connection URL, API key, space, calendar name or calendar ID invalidates activation. Check the settings and repeat steps 1–3. To pause V46, remove `CRAFT_V46_ACTIVE` from Script Properties. Triggers remain installed, so disable them separately if you want to stop execution attempts.

**Troubleshooting**

- **HTTP 401 or 403** — Verify that the URL and key belong to the same connection and that the connection has the required permissions.
- **Redirect blocked or HTTP 404** — Check the direct API URL and the resource being requested.
- **No visible tasks or no matching events** — Check the selected space and the calendar. Avoid clearing event markers to bypass the check.
- **Incomplete task list** — Sync stops when Craft reports another task page. This protects linked events from deletion based on a partial list.

### 3. Install the Google Calendar change trigger

After the first successful sync, run `installCalendarChangeTrigger` **once** from the Apps Script editor and approve its permissions. It finds the dedicated calendar by its configured name, reads its actual calendar ID, and installs an `onEventUpdated` trigger for `syncCraftWithGoogleCalendar`. Running the installer again does not add a duplicate for the same calendar and function. If the calendar name matches zero or multiple calendars, it stops with an error; choose a unique name. If you later switch to another calendar, remove the old trigger in Apps Script's **Triggers** panel and run the installer again.

You can instead create the same installable trigger in the Apps Script **Triggers** panel: function `syncCraftWithGoogleCalendar`, event source **Calendar**, event type **Event updated**, dedicated calendar. Do not use both methods to create separate triggers for the same calendar.

The [Google Calendar change trigger](https://developers.google.com/apps-script/guides/triggers/events) reports that the calendar changed but does not identify the event or the kind of change. This script scans its sync window each time; it does not use the Calendar advanced service's incremental `nextSyncToken` mechanism. Changes made solely in Craft do not fire this trigger. For those, run the function manually, add a time trigger, or use the optional URL below.

### 4. Optional sync URL

Publishing this source code on GitHub does **not** create a web app for each user. To call a personal copy from Apple Shortcuts, deploy that copy as an [Apps Script web app](https://developers.google.com/apps-script/guides/web). The `doGet(e)` handler checks a separate `REMOTE_SYNC_TOKEN` before starting the sync. Never use your Craft API key as the shortcut token.

1. Complete the setup above and run `syncCraftWithGoogleCalendar` manually at least once to grant permissions. Then run `prepareRemoteAccess` once in the editor. It creates `REMOTE_SYNC_TOKEN` in **Project Settings → Script Properties**. Copy that value privately; the deployment ID is **not** the token.
2. Select **Deploy → New deployment**. Choose **Web app** as the deployment type, **Execute as: Me**, and **Who has access: Anyone** for a request that does not rely on a signed-in Google session. Authorize and deploy. This publishes the current saved code as a versioned web app.
3. Copy the **Web app URL** ending in `/exec`. Append `?token=` and your own `REMOTE_SYNC_TOKEN` value, with no spaces. For example, replace both placeholders in:

   ```text
   https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec?token=YOUR_REMOTE_SYNC_TOKEN
   ```

4. In Apple Shortcuts on Mac, iPhone, or iPad, add a **URL** action containing that complete URL, followed by **Get Contents of URL** with method **GET**. Run the shortcut once and inspect the returned text. A `Show Result` action is useful while testing. You can then use the shortcut in your preferred automation.
5. Keep the complete URL and token private. **Anyone with both can start a sync under your Google account.** Query tokens can appear in browser history, logs, or screenshots. If exposed, replace `REMOTE_SYNC_TOKEN` in Script Properties with a new random value of at least 32 characters and update every shortcut using it.

The response is plain text: `OK` means the run finished; `PENDING` means some Craft reminders still need another attempt; `RECENT` means a remote run was skipped because another one ran within 30 seconds; `BUSY` means a sync already holds the lock. `NOT_CONFIGURED`, `ACCESS_DENIED`, or `ERROR` indicate a setup or execution problem. Inspect **Executions** in Apps Script for details. Check the response text, since this script also returns error messages as text.

The Calendar trigger uses saved code, while the `/exec` URL uses a published version. To update **the same URL** after a code change, create a new version under **Deploy → Manage deployments → Edit → New version → Deploy**. See the [deployment guide](https://developers.google.com/apps-script/concepts/deployments).

## Quick check

1. Create a Craft test task for tomorrow with a future reminder and `#min15`.
2. Run the sync. Check its date, time, duration, and linked block ID in the event description.
3. Move the event to another future time and run the sync. Check the Craft date and reminder.
4. Move the one-off task to another future day in Craft while keeping its time. Run the sync and check that the same Calendar event and the Craft reminder both moved to that day. Run it again to confirm there is no duplicate.
5. Change the Craft tag to `#min30`, run the sync, and check the calendar event duration.
6. After installing the calendar trigger, move the test event once more and inspect **Executions** in Apps Script. The trigger may take some time to run; confirm the final state in Craft.
7. For all-day events created by earlier versions, run V46 once to record their reference date before testing a calendar move.

## Sharing and maintenance

- Publish only this credential-free copy. Do **not** include older script versions, Git history containing them, real Craft connection URLs, remote tokens, `/exec?token=...` URLs, personal IDs, or screenshots with private data.
- If the Craft connection URL or remote token is exposed, revoke or recreate the connection and replace the token in Script Properties and automations.
- Include `LICENSE` alongside `Code.gs` and `README.md` when publishing.
- Check [Apps Script quotas](https://developers.google.com/apps-script/guides/services/quotas) and [Craft API limits](https://connect.craft.do/api-docs/space) for your task volume.

This is a personal project and is not affiliated with Craft or Google.
