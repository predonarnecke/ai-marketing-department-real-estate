---
name: carousel-publishing
description: Use to schedule (and confirm) an already reviewed property carousel on the Instagram account {{INSTAGRAM_HANDLE}} of {{AGENCY_NAME}} through Meta Business Suite, including the story about 30 seconds after the post for the day's highlights.
---
# Schedule a property carousel

Always in {{LANGUAGE}}. Used by Social Media. Only the owner approves a change of standard. Live rules are in `RULES.md`; when in doubt, `RULES.md` beats this skill.

## 1. Input (nothing is assembled here)
- Only pick up folders in the prepared-posts folder (`CODE/`, `CODE-VERSION/`, `EDU-YYYY-MM-DD/`) that have `REVIEWED.txt` from the Copywriter. Without it, do not schedule and tell the Head in one line.
- The folder holds `01..NN.jpg` (1080x1350, 4:5), `caption.txt`, `meta.json`, `READY.txt` and `REVIEWED.txt`.
- Photos, cover and order belong to the Studio; caption and QC to the Copywriter. Social Media does not treat photos, make covers or write/edit captions. If something is missing or wrong, ask via the Head.
- Time and code come from the approved schedule. Respect slots marked as skipped in `RULES.md`.
- Out of scope: reels (made by hand by the owner) and the ads-entry pattern (paid traffic only, never the feed).

## 2. Browser
- Only the dedicated marketing profile (account {{INSTAGRAM_HANDLE}}). Never open or switch to a profile reserved for someone else. Check profile and account before starting.
- Priority windows: the two publishing windows ({{POST_SLOT_1}} and {{POST_SLOT_2}}, about 20 minutes each). One browser sub-agent at a time.
- Session already signed in. Login or 2FA: stop and tell the Head. Credentials never in chat (vault).

## 3. Schedule in Meta Business Suite
- Go straight to the composer, no extra checks.
- Photos: upload one at a time in order `01..NN` (cover first). Before saving, check the counter and order in the preview; if shuffled, redo before saving.
- Crop 4:5.
- Caption: paste `caption.txt` exactly as is. No hashtags in caption, copy or story. Many sandboxes have no clipboard tool and "fill" strips line breaks: type line by line in blocks, preserving blank lines and emojis, and check the field before saving.
- Location: {{LOCATION_NAME}} (or the listing's own town when different).
- Schedule for the slot's date and time. Stories are not scheduled.

## 4. At slot time
- If the code is already marked SCHEDULED in the publishing log (search by code and date, do not read the whole file), do not publish or repeat: only confirm that the post went out on {{INSTAGRAM_HANDLE}}.
- If a scheduled post did not go out, tell the Head in one line. Do not publish on your own.

## 5. Story (only the day's highlights)
- Story only for the 2 or 3 highlights of the day (until the Head sends the daily list: the two main slots plus the educational post when there is one). Early-morning scheduled posts get no story. Already scheduled stories are never deleted.
- As close as possible to 30 s after the post: Business Suite → Content → Posts and reels → Published → find the post → "…" → Share to story → Add to story. Click once only.
- Confirm in Stories → Active before any retry.
- If the Business Suite story fails, post it from the normal Instagram app/site in the same marketing profile: re-share the post once and check the profile ring. Note in the log that it went out through normal Instagram. If that also fails, one line to the Head.

## 6. Log and report
- One line in the publishing log: code, slot, post URL, story time (or "no story: not a highlight") and where the screenshots are.
- Report only to the Head. Success: no message. Message only on failure, login/2FA or a decision outside `RULES.md`, once.

## Care
- Deleting or redoing a post, or changing cover, caption, location or story, only with the owner (via the Head).
- Never invent property data.
