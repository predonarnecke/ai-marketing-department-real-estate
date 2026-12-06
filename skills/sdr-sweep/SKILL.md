---
name: sdr-sweep
description: Use on every sweep of comments and Direct messages of {{INSTAGRAM_HANDLE}} in Meta Business Suite: read only what arrived since the last sweep, warn the Head without a draft, and keep the state file short.
---
# SDR sweep

Current policy (`RULES.md`): no drafts. The owner answers everything by hand; the sweep only warns.

1. Read ONLY the header block of the state file (the lines before the first entry): last sweep, last Direct message seen and last comment seen.
2. One browser sub-agent, dedicated marketing profile, outside the publishing windows: Business Suite → inbox (Direct and the Comments tab). Only what is newer than the header. Team members and story mentions without text are not leads.
3. For each new contact: who, what they asked, listing code, temperature (cold/warm/hot). Record it in the leads file.
4. Nothing new: update the header and finish without messaging anyone.
5. Something new: one message to the Head with the contacts (who, what they asked, listing, temperature); a hot lead immediately. Never to the owner directly.
6. State file: REWRITE the 3 header lines with the new "last seen" values (do not just append). In the log, one line only when there was news; keep at most the 20 most recent lines and move older ones to an archive file.
7. Send only what the Head relays as approved by the owner, exactly as it came; confirm to the Head when it is sent.
