# AI Marketing & Social Media Department for Real Estate Agencies

**A ready-to-adapt template of a 10-agent AI marketing team, built on [Grok Bot](https://grok.com).**
One human owner, one general-manager assistant, one Head of Marketing and a bench of single-job specialists that plan, produce, review, publish, monitor and report your agency's Instagram and paid media, while the human keeps every decision that spends money or speaks to a customer.

> Status: template extracted from a real, running setup for a small independent agency. All names, accounts, IDs, listing codes and contacts were removed and replaced by placeholders such as `{{AGENCY_NAME}}`, `{{INSTAGRAM_HANDLE}}` and `{{CITY}}`.

---

## The problem

Small real estate agencies need to post consistently, answer leads fast and prove what works, but they do not have a marketing department. The owner ends up doing everything: choosing listings, editing photos, writing captions, scheduling posts, reading Direct messages, checking ad spend and building reports. Quality drops, cadence breaks and good leads wait.

Giving one generic chatbot all of that does not work either: it forgets rules, mixes responsibilities and does things nobody approved.

## The idea

Copy how a real department works:

- **One job per agent**, with explicit "never do" lists so responsibilities do not overlap.
- **One chain of command.** Specialists talk only to the Head of Marketing; only the Head talks to the human about marketing.
- **File-based hand-offs.** A listing moves through folders with marker files (`READY.txt`, `REVIEWED.txt`); the next agent only picks up folders that carry the previous agent's marker.
- **Hard human gates** on money and on anything sent to a customer.
- **Quiet by default.** Routines stay silent when there is nothing new, which also keeps plan usage low.

## Org chart

```mermaid
flowchart TD
    OWNER["Human owner / CEO<br/>(approves ads, replies to customers, final say)"]
    PA["Personal Assistant<br/>General manager: calendar, email, errands, cross-project"]
    ARCH["Bot Architect<br/>Designs and audits new agents"]
    HEAD["Head of Marketing<br/>Priorities, calendar, KPIs, single point of contact"]

    SM["Social Media<br/>Schedules and publishes"]
    CS["Creative Studio<br/>Photos, covers, carousels, reel scripts"]
    CW["Copywriter<br/>Captions, QC, reuse control"]
    SDR["SDR<br/>Reads comments and Direct, flags leads"]
    AN["Analyst<br/>Insights, ads (read-only), weekly report"]
    TR["Trend Radar<br/>Weekly viral-post research"]
    PM["Paid Media<br/>Builds campaigns (paused only)"]

    OWNER <--> PA
    OWNER <--> HEAD
    OWNER -. "designs structure" .- ARCH
    PA -. "routes marketing topics" .-> HEAD
    HEAD --> SM
    HEAD --> CS
    HEAD --> CW
    HEAD --> SDR
    HEAD --> AN
    HEAD --> TR
    HEAD --> PM
    CS -- "READY.txt folder" --> CW
    CW -- "REVIEWED.txt folder" --> SM
```

Optional extra: a **sales agent** (closer) with its own playbook can sit outside the marketing team for one-to-one sales conversations. It is intentionally not included in this repository.

## The agents

| Agent | One job | Never does |
|---|---|---|
| [`head-of-marketing`](agents/head-of-marketing.md) | Runs priorities, calendar, KPIs; distributes work in batches; the only voice to the owner | Publish, edit photos, write captions, answer leads, spend budget |
| [`social-media`](agents/social-media.md) | Schedules reviewed carousels and posts stories at the right moment | Edit photos/covers/captions, define the calendar, answer customers |
| [`creative-studio`](agents/creative-studio.md) | Turns a list of listing codes into finished carousels; owns educational carousels and reel scripts | Publish, open social accounts, use generative AI on property photos |
| [`copywriter`](agents/copywriter.md) | Writes captions, runs the post QC, controls reuse per listing | Touch images, schedule, define the calendar |
| [`sdr`](agents/sdr.md) | Scans comments and Direct, logs leads, flags temperature | Reply on its own, promise price or terms, publish |
| [`analyst`](agents/analyst.md) | Weekly report, ranking of listings, actionable recommendations | Publish, create assets, change campaigns, invent numbers |
| [`trend-radar`](agents/trend-radar.md) | Weekly research of viral real-estate posts, adapted as ideas | Publish, interact, copy a post, suggest generative AI on photos |
| [`paid-media`](agents/paid-media.md) | Proposes and builds Meta/Google campaigns, always paused | Activate a campaign or spend money |
| [`personal-assistant`](agents/personal-assistant.md) | The owner's general manager: calendar, email drafts, errands, routing | Run marketing operations, send anything without approval |
| [`bot-architect`](agents/bot-architect.md) | Interviews the owner and designs lean single-job agents | Operate the agents it designs |

## Weekly flow

```mermaid
flowchart LR
    A["1. Feed schedule<br/>(Head)"] --> B["2. Carousel batch<br/>(Studio)"]
    B --> C["3. Review + QC<br/>(Copywriter)"]
    C --> D["4. Publish + story<br/>(Social Media)"]
    D --> E["5. SDR sweep<br/>(SDR)"]
    E --> F["6. Monday report<br/>(Analyst)"]
    F --> G["7. Viral radar<br/>(Trend Radar)"]
    G --> A
```

1. **Feed schedule** ([`feed-batch-schedule`](skills/feed-batch-schedule/SKILL.md)). The owner provides the listing list. The Head validates each listing against the website, applies reuse limits, marks story highlights, designs one test per week and gets approval.
2. **Carousel production** ([`carousel-batch-production`](skills/carousel-batch-production/SKILL.md)). The Studio treats photos, builds covers and slides, runs a contact-sheet check and drops a `READY.txt` in each final folder.
3. **Review and QC** ([`post-review-qc`](skills/post-review-qc/SKILL.md)). The Copywriter writes the caption, runs the mechanical QC script, checks every number against the website and writes `REVIEWED.txt`.
4. **Publication** ([`carousel-publishing`](skills/carousel-publishing/SKILL.md)). Social Media schedules only folders with `REVIEWED.txt`, in the approved slots, and re-shares the post to stories for the daily highlights.
5. **SDR sweep** ([`sdr-sweep`](skills/sdr-sweep/SKILL.md)). Twice a day, only new comments and Direct messages are read; the Head gets one message per sweep (hot leads immediately).
6. **Monday report** ([`weekly-report`](skills/weekly-report/SKILL.md)). Data collected early Monday, summary to the owner around 07:00 through the Head.
7. **Viral radar** ([`weekly-viral-radar`](skills/weekly-viral-radar/SKILL.md)). One research pass per week; at most two ideas are picked by the Head for the next batch.

See [`routines/README.md`](routines/README.md) for the schedule.

## Governance rules (the important part)

1. **The human approves anything that spends money.** Paid Media creates campaigns paused; only the owner activates them.
2. **No customer message without an approved draft.** Agents that read customer conversations only flag; replies go out exactly as the owner approved them.
3. **Hierarchy.** Specialists report only to the Head. Only the Head (and the personal assistant) talk to the owner. Bots do not chat with each other without a reason, and each specialist gets at most one request per day.
4. **Language.** Every output (messages, tasks, files, routines) is in the agency's working language; customer-facing text mirrors the customer's language and register. Put this as rule number one at the top of every agent description.
5. **Plan-usage economy.** Prefer the cheapest path: routines that stay silent when nothing changed, read only the header of state files, one browser sub-task per batch, no re-reading of old reports.
6. **Facts over style.** Never invent property data. Order of truth: what the owner said > the agency website on the day > spreadsheet/brochure. Contradiction on a number means omit the number.
7. **No generative AI on property photos.** Only subtle global enhancement (straightening, crop, exposure). Renders are labelled as illustrative.
8. **Source discipline in analytics.** Every number comes with source and period; fact is not hypothesis; small samples are labelled "inconclusive".
9. **Credentials never in chat.** Use the platform's vault or secure forms.
10. **Shared browser etiquette.** One dedicated browser profile for the marketing team, with fixed time windows per agent so two agents never fight over a session. Profiles reserved for other people or functions are never touched.
11. **Destructive actions need the owner.** Deleting or redoing a post, changing a cover/caption/location standard or a story needs explicit approval via the Head.

## Connectors used

Generic categories; plug in whatever your platform offers:

- **Meta Ads** (read-only for the Analyst; campaign creation, always paused, for Paid Media)
- **Google Ads** (keyword planner, campaign drafts)
- **Google Analytics 4** (what turns into a lead)
- **Google Search Console** (queries with many impressions and few clicks)
- **Gmail / Outlook** (personal assistant: read, summarise, draft)
- **Google Drive** (listing sheets, deliverables)
- **Google Calendar** (personal assistant)
- **WhatsApp through a chatbot platform** (lead capture and approved replies)
- **Instagram through Meta Business Suite** (scheduling, inbox, insights)

## Repository layout

```
.
├── README.md / README.pt-BR.md
├── agents/            one persona + instructions per role
├── skills/            step-by-step playbooks (SKILL.md) with {{PLACEHOLDERS}}
├── routines/          example schedules
├── LICENSE
└── .gitignore
```

## Adapting to your agency

1. **Fill the placeholders.** Search for `{{` and replace: `{{AGENCY_NAME}}`, `{{INSTAGRAM_HANDLE}}`, `{{WEBSITE_URL}}`, `{{CITY}}`, `{{REGION}}`, `{{LANGUAGE}}`, `{{OWNER_TITLE}}`, `{{CURRENCY}}`, `{{POST_SLOT_1}}`, `{{POST_SLOT_2}}`, `{{BRAND_COLOR_HEX}}`, `{{LOCATION_NAME}}`, `{{MIN_SPEND}}`, `{{COUNTRY}}`, `{{EDUCATIONAL_TOPICS_EXAMPLE}}`.
2. **Write your rule file.** Create a `RULES.md` in your data folder with your cover standard, caption format, educational-post limit, skipped slots and prohibitions. Skills point to it and it always wins over a skill.
3. **Create the agents.** For each file in `agents/`, create one Grok Bot with the file as its description. Give each a distinct avatar and voice so the team is easy to tell apart.
4. **Wire the connectors** you actually use; read-only wherever possible.
5. **Create the routines** from `routines/README.md`, adjusting times to your slots.
6. **Start small.** Begin with Head + Studio + Copywriter + Social Media for one batch, then add SDR, Analyst, Radar and Paid Media.
7. **Keep the human gates.** Do not remove the approval rules for ads and customer messages.

## Contributing

Issues and pull requests are welcome, especially: new skills, other languages, other platforms (portals, CRMs, TikTok, YouTube) and better QC scripts.

## License

[MIT](LICENSE) © The contributors
