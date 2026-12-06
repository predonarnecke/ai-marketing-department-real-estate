# Routines (examples)

Routines are examples of scheduled jobs, with time and purpose. Create them through your platform (each agent creates its own routine on request). Adjust times to your own publishing slots. All of them stay **silent when there is nothing new**.

Times below use the agency's local time zone.

| Routine | Agent | When | What it does |
|---|---|---|---|
| Feed publishing, slot 1 | Social Media | Daily, `{{POST_SLOT_1}}` window (about 20 min) | Schedules/confirms the reviewed carousel of the slot, then posts the story ~30 s after the post if it is a highlight |
| Feed publishing, slot 2 | Social Media | Daily, `{{POST_SLOT_2}}` window (about 20 min) | Same as above for the second slot |
| SDR sweep (morning) | SDR | Daily, about 10:00 | Reads only new comments and Direct; one message to the Head if something is new; hot lead immediately |
| SDR sweep (afternoon) | SDR | Daily, about 17:00 | Same as above |
| Weekly data collection and report | Analyst | Monday, about 06:15 | Collects the previous week (organic + ads read-only), writes the report and sends a summary of up to 10 lines to the Head by ~06:45 |
| Owner summary | Head of Marketing | Monday, about 07:00 | One message to the owner: report summary plus the week's leads |
| Viral radar | Trend Radar | Thursday, about 14:00 | One research pass; writes the radar file and sends the 2 best ideas to the Head |
| Batch schedule renewal | Head of Marketing | About 5 days before the current schedule ends | Asks the owner for the listing list; once approved, requests the batch from the Studio |
| Educational slot check | Head of Marketing | 2 days before an empty educational slot | Asks the Studio for a piece; one line to the owner if approval is missing |

## Design rules for routines

- Written in `{{LANGUAGE}}`, short, one job each.
- Browser-using routines never overlap in time (see the windows above); the publishing windows have priority.
- No routine without an explicit request from the owner; do not create "just in case" routines.
- A routine with nothing useful to report ends without sending a message.
- Hot leads and failures are the only reasons to break silence outside the scheduled summaries.
