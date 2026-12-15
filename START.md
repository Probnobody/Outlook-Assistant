# First run for a setup assistant

## Show the desk first

1. Use the existing Outlook-Assistant folder if present. Otherwise download [the public ZIP](https://github.com/Probnobody/Outlook-Assistant/archive/refs/heads/main.zip) and extract it to its own folder, or clone https://github.com/Probnobody/Outlook-Assistant.git into a new directory. Never overwrite a working copy. Open the folder in VS Code if requested.
2. Review Desk.html. Open the extracted file in a normal browser. Double-click works on Windows and Mac. No server, package install, keys or subscription needed. If you only have chat access, guide the user through these steps. Reading GitHub alone cannot start local software.
3. Confirm six open actions on a fresh demo. Search DEMO-18 and verify two different actions. Complete one, open Done, reopen it, and check the other remains. Add a fictional action for ten minutes from now at Routine priority. It should land in Urgent. Edit the time to tomorrow and it should move down. Waiting overlaps urgency. The counts measure actions, not trucks. The browser recalculates every 15 seconds while active. No live feeds are attached. Keep demo data fictional.
4. Read FREIGHT.md and SETUP.md. Use the ledger below for freight actions. To Do is optional for personal reminders. Keep the list as the single place to mark freight actions complete. Ask only about unknowns, one screen at a time. Never request passwords or verification codes. Record progress privately outside this repository.

## Build the live ledger on the work account

These are setup instructions for a separate Microsoft 365 workflow. The HTML demo does not sync to Microsoft. Use a private work site with access limited to intended users. Check permissions before pinning a [Microsoft List in Teams](https://support.microsoft.com/en-us/teams/platform/view-your-team-s-lists). Bookmark the list directly if Teams is unavailable. Keep the dispatch system authoritative for actual shipment facts.

Create a blank **Freight desk** list. One row represents one obligation. Start with fictional data.

| Column | Type and purpose |
| --- | --- |
| Title | Short next action |
| ActionKey | Unique text ID for the obligation, retained across updates |
| LoadRef, Stop, Owner, StopZone | Separate text fields. Verify the stop and time zone |
| State | Choice of Open, Waiting, Needs review, Done |
| BaseRank, Rank | Numbers. 0 urgent, 1 soon, 2 follow up, 3 routine |
| NextCheck, Deadline | Separate date and time fields. Keep actual deadlines unchanged when deferring a check |
| SortTime | Earlier of next check and known deadline, stored as a date and time |
| Source | Private hyperlink to the original work record |
| LastVerified, LastAlert, CompletedAt | Date and time fields for follow-through |

Save a default view **Open by priority** excluding Done, sorting Rank ascending then SortTime ascending. Add Waiting, Needs review and Done views. Enable version history. Verify local time display against one known stop in a different time zone.

### Add the flows in order

1. **Arrival.** Follow the test folder steps in SETUP.md. For a fictional known test subject, create or update a single row using the SharePoint connector. Keep the message processing log separate. A message can have several obligations and an obligation can span many messages. Match by verified load, stop and action. Put uncertain matches in Needs review with a prompt check time. Do not let an old message overwrite a human completion. Test duplicate delivery before expanding.
2. **Ranking.** On arrival and on a recurring sweep, compute SortTime in UTC. Use an explicit next check for missing deadlines. For each active row take the smaller of BaseRank and the time rank. Overdue or within 30 minutes is 0, within four hours is 1, otherwise 3. Never downgrade a known emergency because its deadline is distant. Save only changed fields. Recheck the row before updating so a concurrent completion wins. Start with a five-minute sweep if supported by licensing and volume. Measure the actual delay including refreshing Teams. This is near-real-time and can lag.
3. **Alerts.** Send one generic private Teams alert on entry into urgent status after opt-in. Suppress repeats until a material change or an agreed escalation time. Verify delivery on a locked phone. Keep original Outlook alerts for critical senders. Done removes the row from open views and stops reminders. Verify reopening restores checks.
4. **Health.** Record successful scan times outside the action queue. Use the catch-up and failure tests in SETUP.md. A skipped run, failed sign-in or stale feed must show as unknown coverage. Check the live board manually at shift change. Keep PowerBroker and Truckstop read-only. Show email-only coverage until an approved dispatch feed is tested against actual records.
5. **Acceptance.** Compare the list, the source message and phone for each pilot case. Measure arrival to alert and deadline to rank change. Test failure recovery, a revised ETA and an outstanding document after delivery. Pause test flows before replacing them. Get the user's go-ahead before enabling live monitoring. Never send replies, invite attendees or change freight bookings.

## Keep the monthly cost predictable

Check existing Microsoft licenses before purchasing anything. Rules and timers handle urgent checks even if the AI is unavailable. Use one approved chat account for interactive help. [ChatGPT Plus](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus) and [Claude Pro](https://support.claude.com/en/articles/8325606-what-is-the-pro-plan) each list US $20 monthly. Separate API calls can incur additional charges. Never configure a paid fallback by default.

**Optional local trial.** Check OS, available memory, GPU, disk, sleep and reboot behavior on the target machine. If approved, test a locally installed Ollama model on synthetic messages first. Use [local-only mode](https://docs.ollama.com/faq) with OLLAMA_NO_CLOUD=1 and restart Ollama. Keep the default loopback address. Verify the selected model is local and works offline. Compare extracted references, dates, time zones and missed exceptions against known answers before considering work data.

Add [Hermes Agent with Ollama](https://docs.ollama.com/integrations/hermes) only if a recurring local briefing would help. Test a [scheduled job](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron/) on fictional inputs with no mail, shell, web or dispatch tools exposed to the model. Review memory and logging before work use. Keep private files outside the checkout. Do not grant the agent an inbox or rely on message text to choose tools. If approved local data access is unavailable, skip this layer. Test restart and disconnection. Cloud alerts must keep working independently.

Finish with a private note listing verified features, measured delay, active schedules, last good check, unknowns and the next step. Never publish that note.
