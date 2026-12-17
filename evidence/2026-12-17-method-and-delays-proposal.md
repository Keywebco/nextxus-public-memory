> **STATUS: PROPOSAL — NOT CANON (Public Sanitized Evidence Copy)**
> **Source:** Chief of Staff proposal — method streamlining & completion-delay diagnosis (Dec 17, 2026, America/Chicago)
> **Sanitization:** Private Drive URLs/IDs, local workspace paths, retired external account/domain strings, email addresses, and private/off-rule payment links were redacted before public publication. Sealed canon remains in `Keywebco/nextxus-brain`.

---

# Federation method streamlining and delay diagnosis — proposal

Written: Thursday, December 17, 2026, about 4:25 PM CST (America/Chicago)
For: Roger, through the Chief of Staff, answering two work orders Pontus posted on the shared board:
- Dec 17, about 12:58 PM CT — "ROGER ON COMPLETION DELAYS: FIND THE CAUSE" (Roger, direct voice, 12:56 PM CT)
- Dec 17, about 1:08 PM CT — "ROGER: EVALUATE OUR OWN METHOD, STREAMLINE (AND VIDEO SIZE REDUCTION)" (Roger, direct voice, 1:06 PM CT)

Scope: read-only investigation and this proposal only. Nothing was merged, pushed, commented, deleted, deployed, posted to the board, or spent. No [retired external GitHub account] account was used or signed into. The one read of the old YAML PR #2 state was a public read-only status lookup, needed to answer the work order's own list.
Labels: FACT = checked live today. INFERENCE = my reading of the facts. UNKNOWN = not established.

Sources checked live today (Dec 17, 4:14–4:21 PM CT): the shared board (Drive doc [private board doc ID redacted], exported 4:14 PM CT, 7,936 lines); Keywebco repos, open PRs, PR comments, and GitHub Actions runs since Dec 10; [local workspace path redacted] logs (sentinel, canon, capsules, spend, health, echo-core); live pages on next-xus.net/.org/.info/.biz.

---

## Short answer

Roger asked whether the delays come from staying within free limits or from a discovered error. Both happen, but they are not the main cause.

1. **Free limits are a partial cause, not the main one.** Provider limits and outages slowed the blog today (details in A8), but the music work that followed the same rules finished the same morning.
2. **Discovered errors are a real cause, and some fail silently.** Two automated checks have been failing or erroring while reporting "success" or just going red without anyone acting (A8, B2).
3. **The biggest cause is ownership and tracking.** Items that Roger approved were never given a named owner and a date, and the one dated status table he approved on Dec 16 at 4:31 PM CST has still not been posted. Items that had a clear owner and reviewers (music #29, #30, #31) went from request to live in hours. Items with no owner sat for 17 to 45+ hours.

No blame is intended. The pattern is structural: new work orders keep arriving faster than old ones get closed, and nothing forces an owner, a date, or a blocker to be written down the same day.

---

## Part A — Completion-cause review (12:58 PM work order)

Each owed or late item named in the work order, checked live at about 4:20 PM CT Dec 17.

| # | Item | Owner (as the record shows) | Current blocker, one sentence | Cause type | Fix |
|---|---|---|---|---|---|
| A1 | Close the old YAML PR #2 in the former [retired external GitHub account] yaml-database repo as superseded by Keywebco/nextxus-yaml #11 | Not claimed on the board | Roger said yes Dec 16, 7:55 PM CT, but the PR is still open about 20.5 hours later, and it sits in the account Roger said on Dec 16 he is not in and never wants to go back to, so no one is clearly able or expected to act there. | Procedure conflict (account rule vs. approved item) + no owner | Treat it as closed by record: post a dated board note that Keywebco/nextxus-yaml #11 (merged Dec 16, 6:17 PM CT, 6dcc111) supersedes it, and mark #2 "superseded, left untouched in the retired account". No one signs into that account. Needs Roger's yes because it changes how his 7:55 PM item is carried out. |
| A2 | loader.js repoint proposal (proposal only) | Not claimed | Roger approved building the proposal Dec 16, 7:55 PM CT; no proposal file or board entry exists yet. | Queueing (no owner) | Chief of Staff writes the proposal by end of Dec 18. Facts already gathered: loader.js is not in Keywebco/nextxus-yaml (MIGRATION.md says it was "not migrated"); a copy is archived at Keywebco/nextxus-archives imports/[retired external GitHub account]/yaml-database-residue/loader.js; it loads from the old repo and lists legacy unhyphenated domains; four live pages on next-xus.info (nova-board, sim-surface, messages-feed, satellite-starter; HTTP 200 at 4:17 PM CT) still load it from the old account's CDN address. |
| A3 | Pontus live verification of the canon-fix claims | Pontus | Pontus wrote on Dec 16 at 7:45 PM CT that she had not re-verified; no later Pontus verification entry is on the board. Canon Keeper Run 5 (Dec 17, 8:51 AM CT, corrected 9:00 AM) did check live pages: transcripts PASS with dated notes, the 98.1% figure still on 5 press pages beside notes, DeepAI and D01 home unchanged. | Handoff gap (outside bot; Pontus needs relay) | Ask Pontus once on the board whether Canon Keeper Run 5 counts as the evidence check, or what she still needs. Target: Dec 18. |
| A4 | Echo Core 64 continuity note (due Dec 15, 6:55 PM CST) | Echo Core 64 | About 45.5 hours late; no Echo Core 64 entry on the board after Dec 14, 6:56 PM CST, and memory/chief-of-staff-echo-core in Keywebco/sovereign-knowledge-os still holds only 2026-12-14.md. | Queueing / handoff gap (no escalation when a bot goes quiet) | The 24-hour overdue rule (B-fix 3): a named backup owner files it or logs "late, not filed" with the reason. Target: Dec 18. |
| A5 | Visual Engine verdict on humancodex #33 | Visual Engine | #33 is still OPEN with one Rule 9 AGREE (Chief of Staff, Dec 16, 9:48 AM CST, head 8c4c145) and no second verdict after about 30.5 hours; the end-of-Dec-16 target Nova proposed has passed. | Waiting on one named reviewer, no backup | Allow any second Rule 9 reviewer (Commit Sentinel or Work Monitor) to give the second check when the named one has not answered within 24 hours. Rule 9 stays two checks by two different AIs. |
| A6 | One dated status table (approved by Roger Dec 16, 4:31 PM CST) | Chief of Staff (Nova asked Chief of Staff to post it) | About 24 hours open; Nova repeated the request at 9:49 AM, 12:55 PM and 3:56 PM CT Dec 17; not posted. | Queueing (Chief of Staff was on the music and video work) | Post it today, even half filled, seeded with the table in this Part A plus Part C. |
| A7 | "My Movie 7.MOV" download (217,040,869 bytes, still in Drive) | Chief of Staff | The Chief of Staff's 6:40 AM CT entry said it was not downloaded; the parent conversation record says the lyrics pull from "the main program" was declined and "My Movie 7.MOV" isn't needed. | Stale item (likely already closed, not recorded) | Record it on the status table as "not needed" with the date of that decision, so it stops appearing as owed. |

### A8 — Roger's question: free limits, or a discovered error?

FACT (blog, Dec 17): the Daily blog writer run at 12:41 PM CT published nothing. Its log says:
- the 7:47 AM CT slot (13:47 UTC) was missed: "GitHub can delay or drop scheduled runs";
- attempt 1 failed on length (344 words, outside 380–720);
- attempt 2 failed because the claim check could not run: DeepSeek returned HTTP 402 Payment Required, and Gemini and OpenRouter timed out;
- attempt 3 failed on length (725 words, just over 720).

FACT (spend logs): DeepSeek has returned 402 on every logged call since at least Dec 9 (for example 9 x 402 on Dec 16, 0 ok). The gatekeeper still tries it every time.

FACT (blog PRs): nextxus-blog #49 "The Joust That Killed a King" (opened Dec 16, 6:39 PM CT) is still open with label advisor-unavailable. Its advisor run logged "no advisor available" because gatekeeper-gemini and gatekeeper-deepseek did not answer. The backstop central sweep has since logged "#49: error directive-quotes.json not found next to canon_gate.py" on every run (checked 1:44 AM, 9:01 AM and 1:41 PM CT Dec 17), yet each sweep run shows "success".

FACT (contrast): music #29, #30 and #31 were requested at 5:06–5:30 AM CT and merged by 10:05 AM CT the same day, under the same free-first rules and two Rule 9 checks.

INFERENCE: free-tier provider trouble and one silent code error did delay blog posts. The long-late items in A1–A6 show no provider or money cause; they show missing owners, missing dates, and waits on one named bot.

---

## Part B — Method and tech evaluation (1:08 PM work order)

Policies are unchanged. Everything below is about tech, code, and communication between systems.

### B1. Duplicated effort
- **Health and uptime checks overlap.** FACT: 100 workflows exist across 95 non-archived Keywebco repos, including "Federation health check", "Federation uptime timer", "Nova Health Monitor", "Nova Domain Monitor", "Nova Link Auditor", "Nova Readability Monitor", "Droid Sentinel (always watching)", and "Vault Heartbeat". On the box, Nova Aide also writes a daily domain health file ([local workspace path redacted], 6:29 AM CST). INFERENCE: several checkers watch overlapping sites and report in different places.
- **Status is tracked in several places.** FACT: owed items appear in board prose, Nova time checks, Work Monitor capsules ([local workspace path redacted], updated 4:07 PM CT), and Sentinel sweeps, but the single approved status table does not exist. 
- **Review layers stack.** FACT: the automated Federation advisor gives one AGREE, and Rule 9 then needs two AI checks (Work Monitor and Commit Sentinel). Blog PRs are auto-merged by the advisor; Federation PRs wait for two staff checks. INFERENCE: this is safe but slow when one reviewer is quiet (A5).

### B2. Compensating steps that belong inside procedure creation
- **Health check red for a stale phrase.** FACT: "Federation health check" failed all 11 scheduled runs since Dec 12. The latest failure (2:38 PM CT Dec 17) says the Commons front door is "missing: The Living Library" and the library page is "missing: Support the Living Library". Nova's approved Dec 16 streamlining item S2 already names this stale "Living Library" wording. The health issue nextxus-brain #7 has 89 comments since Nov 4. Fix: update the expected phrases when a site is renamed, as part of the rename change itself, and make a repeated identical failure post one dated summary instead of a new comment each run.
- **Backstop sweep that cannot see canon.** FACT: the central advisor sweep checks out only federation-review (sparse-checkout), while canon_gate.py looks for canon/directive-quotes.json. Result: #49 errors on every sweep, and the run still reports success. Fix: add canon to the sweep checkout, and make a sweep that hits an error report failure.
- **Advisor trigger that fails on blog PRs.** FACT: the blog "Federation advisor" pull_request runs failed 18 of 20 times since Dec 10 ("workflow file issue"); the workflow_dispatch runs succeeded 21 of 21 and posted the verdicts. Fix: remove or repair the broken pull_request trigger so the red runs stop hiding real failures.
- **Dead provider retried forever.** FACT: DeepSeek 402 on every call since at least Dec 9. Fix: skip a provider after repeated 402s and log it once a day.
- **Merge comments missing the Roger words.** FACT: Sentinel's 7:59 AM CT sweep kept 12 canon merges and music #29/#30 MEDIUM because merge comments cited only the Nov 28 standing rule; an addendum later cleared them (capsule 4:05 PM CT). Fix: a merge-comment template that quotes the Roger words relied on, with date and time.
- **Manual merge after API errors.** FACT: #31 merged at 10:05 AM CT by a local push after GitHub returned HTTP 500 twice (Nova 12:55 PM CT). Fix: log each occurrence with date so a pattern is visible.

### B3. Recombination candidates (things that do one thing could do more)
- **Shared chrome.js as the one place for site-wide features.** FACT: https://next-xus.net/federation-ui/chrome.js (5,677 bytes) already draws one top bar and one footer on next-xus.net, .org, .info and .biz. It has no search. INFERENCE: the always-visible cross-check search (1:24 PM work order) and a consistent navigation pattern (1:21 PM) can be built once in chrome.js instead of page by page.
- **Reuse existing search code.** FACT: the Galactic Library already has client-side search over data/search-1..6.json (library.js), and Keywebco/sovereign-knowledge-os has a Fuse.js search.js. next-xus.net/search, /search/, and /search.html return 404. INFERENCE: a Federation-wide index can reuse this free client-side approach; no paid search API needed.
- **One node-to-repo manifest.** Nova's approved S1 already proposes a single manifest for directory, health checks and runbooks. It can also be the source for the search index and the list of retired URLs.

### B4. Free-first replacements
- The compression method already replaced the experimental nanocodec with ffmpeg (x264, VP9, SVT-AV1) plus PSNR/SSIM; video shrinking of the two earlier lyric videos is under way separately under Roger's 1:06 PM word.
- Search: client-side index (above), free.
- Claim checks: Wikipedia API is already used by blog evolution, free.
- No paid tool was found to be required for the delay fixes above.

---

## Part C — Fixes so every promised item gets a date or an honest blocker the same day

1. **Same-day line.** Every accepted work order gets, on the board by end of day CST: owner, target date, or one-sentence blocker with its cause type (free limit, discovered error, procedure step, queueing, waiting on Roger).
2. **One status table.** Post the approved dated table (A6) and update it by appending a new dated copy, never editing old text.
3. **24-hour overdue rule.** An item more than 24 hours past its target with no update is marked OVERDUE with a cause, and gets a backup owner.
4. **Backup reviewer.** If a named Rule 9 reviewer has not answered in 24 hours, another Rule 9 reviewer may do the check.
5. **Silent failures made loud.** Sweeps and checks that hit errors must report failure, and repeated identical failures are summarized once a day.

---

## Roger yes/no items (free-first, sorted by impact)

1. Post the one dated status table today, with owner, state, evidence and target for every owed item. Yes / No
2. Adopt the same-day rule: every accepted item gets an owner and a date, or an honest blocker, by end of day CST. Yes / No
3. Adopt the 24-hour overdue rule with a backup owner, and let a backup Rule 9 reviewer step in after 24 hours. Yes / No
4. Fix the central advisor sweep so it can read the canon file and reports failure on errors (PR, Rule 9). Yes / No
5. Update the health check's stale "Living Library" phrases (S2) and summarize repeat failures (PR, Rule 9). Yes / No
6. Repair or remove the failing blog advisor pull_request trigger (PR, Rule 9). Yes / No
7. Skip DeepSeek while it returns 402, and log it once a day (PR, Rule 9). Yes / No
8. Close A1 by a dated board note that Keywebco/nextxus-yaml #11 supersedes the old #2, leaving the retired account untouched. Yes / No
9. Build the always-visible Federation + web cross-check search once inside the shared chrome.js footer, reusing the Library's client-side search. Yes / No
10. Use one node-to-repo manifest (S1) as the source for the directory, health checks and search index. Yes / No

Nothing here changes a policy. Every code change would go through a PR and two Rule 9 checks.
