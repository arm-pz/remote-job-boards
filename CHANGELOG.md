# Changelog

## 0.1.0 (2026-12-05)

- Initial release. Picks remote job boards for a profile (role, work mode, region, free or paid, crypto) from a tagged 40-board directory, gives a small weekly routine, and scans a listing, recruiter email and links for scam signs. Shortlists and checks only; never applies or sends.
- Source credit: FoxyhitsW (@FoxyhitsW), https://x.com/FoxyhitsW/status/2129129112963043563, restated in our own words. Board tags are ours.
- `scripts/pick_boards.py` ranks boards for a profile. `scripts/listing_check.py` flags pay-to-hire, equipment reimbursement, cheque deposits, offers with no interview, wallet or seed requests, run-this-script asks, bank details, chat-app-only contact, free-mail senders, domain mismatches, lookalike and punycode domains, and shorteners. A clean result is "no flags found", never "safe".
- Overlap check done against Skillsmith skills: complements `applicant-kit`, `recruiter-lens`, `application-pilot` and `career-track`; none of them picks boards or vets listings for scams.
- Tests: 37 script tests pass; `check_skill.py` 0 fail, 1 warn (PyYAML not installed); 12 trigger cases reviewed by hand, not executed in a live session; 8 eval prompts in `evals/evals.json`. 36 of 40 board URLs answered HTTP 200 to a script.
