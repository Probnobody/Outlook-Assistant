# Freight desk · Outlook Assistant

**[Download the practice ledger](https://github.com/Probnobody/Outlook-Assistant/archive/refs/heads/main.zip)** · Extract the ZIP and double-click **Desk.html**. It runs locally with six sample actions. Use fictional data only. Live mail, alerts and dispatch connections require setup on the work computer.

## Paste this into a desktop AI or a VS Code agent

```text
Set up my freight desk from https://github.com/Probnobody/Outlook-Assistant
Read START.md first and follow it. Open the practice ledger and test it. Then walk me through the Microsoft 365 pilot one screen at a time. Use my work Outlook, PowerBroker and Truckstop context. Keep freight systems read-only and replies draft-only. Use existing licenses first. No paid API or unattended work access without my approval. Tell me what actually works.
```

If the assistant cannot browse GitHub, open [START.md](START.md) and paste the contents. A chat-only assistant can guide you. An agent with file and desktop access can open the demo.

- [Startup, live ledger design and optional local AI](START.md)
- [Freight priorities and briefing prompt](FREIGHT.md)
- [Outlook, reminders, drafts and failure tests](SETUP.md)

For freight actions, use the Microsoft List as the completion record. To Do can hold personal reminders. Store all real data and progress notes privately outside GitHub.

## What you'll use each day

| When | Where to look | What to do |
| --- | --- | --- |
| Something needs attention now | A private Teams alert on your phone | Open Outlook and check the original. |
| Start of the day | Morning brief in your approved AI workspace | Review the top three actions, overdue items and calendar changes. |
| A reply is needed | Outlook Drafts or the chat draft | Check the latest message, recipients, facts and attachments. Send it yourself. |
| A request has a deadline | Microsoft To Do | Set a due date and a separate reminder. Tick it off when finished. |
| There's an appointment | Your existing work calendar | Review the time, time zone and conflicts before saving. |
| Before leaving | To Do and the afternoon brief | Finish, defer with a new check-in date, or mark what you're waiting for. |

Suggested briefing times are 8 AM and 4 PM on workdays in your own time zone. Adjust them to your schedule. Example with fictional mail:

> **Today by 2 PM** · Approve the revised proof. Printing pauses if approval is late. Open the latest thread before replying.  
> **Waiting** · Room confirmation is outstanding. Check again Thursday at 10 AM.  
> **Needs a decision** · The proposed call overlaps another meeting. No event added.

## Which option to choose

Start with the tools your employer already provides. Confirm Microsoft 365 Exchange Online first. Outlook can also display mail hosted elsewhere. [Power Automate cloud flows](https://learn.microsoft.com/en-us/power-automate/email-triggers) can monitor incoming Office 365 mail with the computer asleep. Delivery can be delayed. Keep Outlook notifications available for urgent senders.

- **Microsoft 365 Copilot** is the simplest first choice if already enabled in Outlook. Try [Prioritize my inbox](https://support.microsoft.com/en-us/outlook/copilot-outlook/prioritize-my-inbox) alongside the workflow. It skips some messages including meeting mail and mail routed to other folders.
- **ChatGPT** works well for interactive briefings and draft text. Check the [Outlook Email and Calendar apps](https://help.openai.com/en/articles/12512241-outlook-email-and-calendar-apps-in-chatgpt) separately. Verify scheduled access before relying on it.
- **Claude** is a good fit for recurring briefings if the organization approves its [Microsoft 365 connector](https://support.claude.com/en/articles/15183774-connect-to-microsoft-365) and [Cowork schedules](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork). Approval prompts can interrupt unattended runs.

Choose one approved AI. A personal subscription doesn't establish permission to process work email. If external AI is restricted, use the Microsoft rules and manual review steps. A new account doesn't inherit connections or schedules. Keep actual mail, names, settings, run history and progress notes in approved private work storage. Never paste them into GitHub issues.

**Next** · [Build the pilot and check it end to end](SETUP.md)
