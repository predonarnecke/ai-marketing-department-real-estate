---
name: carousel-batch-production
description: Use when preparing a batch of property carousels (current standard or a reuse version) at {{AGENCY_NAME}} from a list of listing codes: photos, cover, order, contact sheet and hand-off to the Copywriter.
---
# Prepare a carousel batch

Standards and prohibitions live in `RULES.md` (cover standard, educational ruler, no AI on photos). This skill is only the step by step.

## 1. Before running
- Code list and versions come from the Head. For each new version (e.g. V2, price-drop, B, C), read that code's rows in the reuse log and pick a cover and photos different from published versions.
- Reuse: target 4 materials per listing, cap 7. Going over 4 only if the code is in the batch approved by the Head; over 7, return it to the Head without producing.
- Data: the website on the day (beats the brochure) and what the owner said via the Head. Store price, area, bedrooms, parking and a "render" flag in `meta.json`; those numbers are the single source of all slide text.
- Excluded listing types: if one arrives without a written exception, ask the Head first.
- Read only the "what worked" section of the latest weekly report.

## 2. Run (whole batch, one sub-agent)
- Treated photos: straightening, 4:5 crop, subtle global enhancement (your scripts).
- Cover and carousel generators and an automatic QC helper: your own scripts, run with the batch's codes; no "final" flag until QC passes.
- If the image model changes mid-request: adjust one code, show it to the Head, run the rest only after the OK.

## 3. QC (one look at the contact sheet)
- Reject and redo if: the cover is not legible as a thumbnail; a photo is dark, crooked or blown out; two slides are nearly identical; a photo repeats; a label says something the photo does not show.
- Every number written on a slide (area, price, bedrooms) must match `meta.json` and the website character by character (example of past rework: "63 m²" on a slide when the website says "62.85 m²").
- The final folder is the one with `READY.txt` (note what was checked). One final folder per code/version.

## 4. Delivery
- Send the list of final folders only to the Copywriter, "no confirmation needed". The Copywriter delivers the reviewed batch to the Head.
- Changed any slide in a folder that already has `REVIEWED.txt`? Rename it to `REVIEWED-obsolete.txt` and tell the Copywriter to redo QC. Social Media does not schedule without a valid `REVIEWED.txt`.
- Do not reprocess a folder with `READY.txt` without a request.
