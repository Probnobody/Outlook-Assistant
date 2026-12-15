# Freight desk pilot

Use this with [the Outlook setup](SETUP.md). The goal is to answer three questions during a busy shift. Which shipments need intervention? What did I promise someone? What am I waiting for?

## First day on the work computer

1. Check the product name in PowerBroker’s About screen. If it is McLeod PowerBroker, check which Truckstop features already appear there. [Truckstop lists McLeod integrations](https://marketplace.truckstop.com/partners/mcleod-software) for load and truck posting and search, carrier monitoring and onboarding, and rate information. These features depend on the company's setup. A connection between those products gives a chat assistant no access by itself.
2. Identify the authoritative dispatch record, which loads she handles, whether she covers a team mailbox, and which alerts already reach Outlook. Check whether she works on quotes, carrier coverage, shipment tracking, paperwork or a mix. Keep only relevant rules. Confirm who covers urgent issues after hours.
3. Start with Outlook and the tools she already uses. Compare one fictional training load or an approved read-only example against the dispatch screen. If the assistant sees only email, label the report **Email only • dispatch status unchecked**. No new email does not establish that freight is moving on time.
4. If notices are missing, look for existing reports or built-in alerts before adding software. Consider a supported read-only connection later. Keep customer names, routes, rates, documents, contacts and load references in company systems. Never copy live examples into this repository.

## Decide what deserves an interruption

| Priority | Examples | Action |
| --- | --- | --- |
| Interrupt now | Carrier cancels with pickup at risk, ETA beyond the receiving window, rejected delivery, urgent hold, suspicious reroute or payment change | One private phone alert. Open the original and check dispatch. Verify changed instructions through a known contact. |
| Act this shift | Quote or tender expires, pickup confirmation missing, promised customer update due, driver waiting near a documented detention threshold | Set a task for the next action before the cutoff. Escalate if the remaining time no longer allows a response. |
| Follow up | Missing proof of delivery, bill of lading, receipt or signed rate confirmation with time remaining | Name the person responsible and set a specific check-in. Raise priority if billing or a shipment is blocked. |
| Review together | Routine tracking confirmations, load board matches and general offers | Group by load in the next brief. Surface exceptions and explicit deadlines separately. |

An urgent alert can simply say “Shipment needs attention. Check the freight queue now.” Keep details off the lock screen. Acknowledge in the private task list. Re-alert on a material change or missed check-in. Follow the company's escalation process if the responsible person is unavailable. Never message a customer or carrier automatically.

## Add this to the briefing prompt

```text
Act as my freight desk assistant. Start with what is at risk and my next three actions. State the sources checked and last successful check. Keep non-freight deadlines in a separate section.

Group by exact load reference, then stop and action. Check the customer reference, route and dates for conflicts. Never merge on city, sender or subject alone. Split emails covering multiple loads. Put missing or conflicting matches in Needs review. Retain each distinct obligation even when several appear in one thread.

For each open action show load ID, stop, problem, confirmed appointment window, latest reported ETA and timestamp, owner, next step, deadline, next check and source link where available. Keep quotes, proposals, estimates and confirmed appointments distinct. Show stop-local time with zone and my local equivalent if known. Flag a missing zone. Do not assume detention terms, free time, rates or deadlines.

Check later messages for corrections. If dispatch and email disagree, show both and ask for verification. Draft a short factual reply when useful. Never promise an ETA, accept a tender, negotiate a rate, book a truck, post a load, change dispatch records, release freight, send mail or invite anyone.

End with Waiting on others, overdue paperwork, promises due before the next shift, and any gaps in coverage. Don't close an item because a message was read or a draft exists.
```

## A fictional shift

**07:40 Central · DEMO-18 · Delivery at risk**  
Receiving closes at 10 AM Central. The carrier now estimates 10:45 AM Central. Confirm the ETA with dispatch and ask receiving about options. A customer update is due at 8 AM Central. Set a 7:55 AM reminder. Keep the original appointment until a replacement is confirmed.

**Draft for review**  
“We’ve received an updated estimate that falls outside the delivery window. We’re checking availability with receiving. Is there a later window available today?”

**DEMO-21 · Delivered, proof still missing**  
Close the delivery check only after verification. Leave the proof-of-delivery task open until the document is received and matched to the correct shipment.

## Put the rules into practice

- At shift start, compare the open PowerBroker board with the brief and To Do. Include loads carried over from the previous shift. Flag missing coverage even when the inbox is quiet.
- During the shift, use the Outlook flow for predictable exceptions. Test a fictional cancellation from a known test sender. A subject filter cannot compare an ETA with a stop window. Use verified structured data or human review for that comparison.
- Use To Do for calls, cutoffs and documents. Use the work calendar for confirmed appointments she needs to attend or actively monitor. Avoid duplicating every truck stop on her calendar. Keep shipment schedules in the dispatch system.
- At handoff, list each unresolved load, last verified status, owner, next check time with zone and promised update. Keep waiting items visible until the outcome is verified.
- Before rollout, test a duplicate cancellation, two loads on the same lane, a changed appointment across time zones, a proposed time without a zone, and a missing document after delivery. Expect one alert for the duplicate, distinct records for both loads, review of changes, no guessed time and an open document task.
