# remote-job-boards

An agent skill for remote job hunters: it turns your role, region and pay model into a short list of the right job boards from a tagged 40-site directory, a small weekly routine, and a scam check on any listing, recruiter message or apply link before you apply. Shortlists and checks only; it never applies for you. Works with Claude Code, Cursor and similar agents.

```
npx skills add arm-pz/remote-job-boards
```

Also on ClawHub: https://clawhub.ai/arm-pz/skills/remote-job-boards

Or copy this folder into your agent's skills directory (`~/.claude/skills/`, `.agents/skills/`, `.cursor/skills/`). It needs `python3` (standard library only) for the picker and the scam checker.

Check it loaded: the skill `remote-job-boards` appears in your agent's skill list.

## Ask it things like

- "Which remote job boards should I use? I'm a React developer in Germany, free ones are fine."
- "I'm a freelance designer. Where do I find remote clients?"
- "A recruiter messaged me on Telegram offering $60/hr with no experience needed. Is it real?"
- "Which crypto and web3 job sites are worth checking?"
- "Set me up a weekly routine for finding remote marketing roles without losing my day to it."

## What it does

1. Asks for five facts: role family, how you want to work (full-time, contract, freelance), where you can work from, free or paid, and whether crypto roles are in.
2. Runs `scripts/pick_boards.py` over `references/boards.json` and returns 3 "start here" boards and up to 3 more, each with the reason it fits and what it costs.
3. Opens the picks if it can, and says which it checked and which it took on trust.
4. Writes a small routine: alerts and email lists first, then a short daily skim, then one board added or dropped a week.
5. Vets a listing on request with `scripts/listing_check.py`: pay-to-hire fees, buy-equipment-and-be-reimbursed, fake cheques, offers with no interview, wallet or seed-phrase requests, scripts to run, chat-app-only recruiters, free-mail senders and lookalike domains. Then lists the manual checks it cannot do.

## What it does not do

- Search the boards or know what is open today. It picks where to look.
- Rewrite your resume or cover letter: use `applicant-kit`.
- Judge your resume: use `recruiter-lens`.
- Track applications and follow-ups: use `application-pilot`.
- Plan your career or negotiate pay: use `career-track`.
- Apply, message a recruiter or fill a form. You do.
- Call a listing "safe". A clean check means no flags found, nothing more.

## Credit

The directory of 40 boards and the scam checklist come from FoxyhitsW ([@FoxyhitsW](https://x.com/FoxyhitsW)), who compiled them in an X Article, [How to land a remote job in any industry](https://x.com/FoxyhitsW/status/2129129112963043563). This skill restates them in its own words, tags each board by role, work mode and region, and adds the picker and the checker. The tags are our reading of each site on 5 Dec 2026, not data from the boards.

## Nearby skills

Several GitHub projects scrape remote job feeds or score a single posting, such as [aaksa/remote-job-hunter-skill](https://github.com/aaksa/remote-job-hunter-skill), [luisedu/job-hunt-skill](https://github.com/luisedu/job-hunt-skill) and [bluem0nday/job-scam-check](https://github.com/bluem0nday/job-scam-check). This one is smaller on purpose: it picks the few boards that suit you from a curated directory and vets listings offline, with no scraping, no accounts and no network calls. Pair it with any of them. No other GitHub repo, skills.sh listing or ClawHub skill used the exact slug `remote-job-boards` when this was checked on 5 Dec 2026 (several plain link lists share the name).

## What is in it

| File | Purpose |
| --- | --- |
| `SKILL.md` | Ground rules, procedure and pre-send checklist |
| `references/boards.json` | 40 boards tagged by role, work mode, region, cost and crypto |
| `references/playbook.md` | Answer format, routine, manual scam checks, limits |
| `references/trigger-cases.md` | Should-trigger and should-not-trigger cases |
| `scripts/pick_boards.py` | Ranked shortlist for a profile |
| `scripts/listing_check.py` | Offline scam-sign scan of a listing, sender and links |
| `scripts/test_remote_job_boards.py` | Self-check: `python3 -I scripts/test_remote_job_boards.py` |
| `evals/evals.json` | Eight eval prompts |

## Test results (0.1.0)

- Script self-check: 37 tests pass (`python3 -I scripts/test_remote_job_boards.py`).
- `check_skill.py`: 0 fail, 1 warn (PyYAML not installed; 809 description characters, 80 body lines).
- Board URLs: 36 of 40 answered HTTP 200 from a plain request on 5 Dec 2026; 3 returned 403 to a script (Welcome to the Jungle, Upwork, Jobgether) and FlexJobs did not connect. They were not opened in a browser.
- Trigger cases: 12 reviewed by hand from the description, 0 executed in a live agent session.

## Licence

MIT-0. See `LICENSE`.

Part of [Skillsmith](https://skillsmith.tech).
