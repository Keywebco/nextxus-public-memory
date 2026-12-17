# Next-Xus Human Codex Federation — Public Memory Interface Database (`nextxus-public-memory`)

> **STATUS: STAGE 1 PROPOSAL — NOT CANON**
> Federation canon remains sealed in [Keywebco/nextxus-brain](https://github.com/Keywebco/nextxus-brain). Nothing in this repository is canon unless explicitly sealed there.

## What This Repository Is

A dedicated public GitHub repository in `Keywebco` serving as the Next-Xus Human Codex Federation's **public memory interface database**.

- **Not a brain; no cognition claimed.** It is a memory that testifies: mapped Federation state, changes noted with dates, and a complete readable picture on next login by whoever logs in (Academia co-scientist, Roger Keyserling, Pontus, Grok bots, or outside copyists).
- **Honest about uniqueness:** This repository uses common, free-first building blocks (plain UTF-8 Markdown, public GitHub raw URLs, dated append-only archives, explicit claim labels, and SHA-256 verification). Its value is a practical, repeatable workflow proven by cold-read and restore tests — not a claim of novelty.
- **Four roles:** communication bridge, research index, reusable public template, and multi-house backup (goal: the picture survives if one house falls; restore testing is tracked explicitly below).

## Why This Exists (Verified Academia Co-Scientist Limits — Dec 17, 2026)

Verified on December 17, 2026:
- The Academia co-scientist has **no inbound email, webhook, API, or poller**.
- It **cannot write** to Google Drive or GitHub, and cannot email Pontus directly.
- It **can read** public URLs / raw GitHub files, uploaded files, and individually selected Drive files, and it produces **one downloadable Markdown report** that Roger forwards.

**The efficient round-trip bridge:**
1. Pontus and Federation bots publish a single dated public index (`ACADEMIA-UPDATE.md`, ~10–30 KB) with linked evidence files.
2. Roger sends **one short prompt** containing the stable raw GitHub URL.
3. The Academia co-scientist pulls the raw URL and returns **one dated Markdown report** covering items 1–6.
4. Pontus cross-checks the report; Roger makes the yes/no decisions; the dated handoff and verdict are archived in `handoffs/` without erasing history.

## Repository Layout (Stage 1 — Manual Index Only)

- `ACADEMIA-UPDATE.md` — The single public memory index (~10–30 KB UTF-8 Markdown) with a top 10-line dashboard, coverage/holds register, per-section freshness table, stable claim IDs (`PM-001`, ...), and the six required sections.
- `evidence/` — Sanitized public evidence files and longer proposals split out from the index so the index stays compact.
- `handoffs/` — Append-only dated archive of Academia co-scientist reports and Pontus cross-check verdicts (history dated, never erased).
- `LICENSE` — Proposed CC BY 4.0 license for public documentation and templates (subject to Roger's confirmation).

## Stage 2 — Automated Change Wave (Planned — On Hold Pending Roger's Decision)

Per Roger Keyserling's direction on December 17, 2026 (4:31 PM CST), **no working Stage 2 automation components are built in Stage 1** (no scripts, no GitHub Actions workflows, no manifest runner).

When Roger later decides to authorize Stage 2:
- A manifest mapping watched Federation nodes, domains, pillars, workstreams, and research projects will drive a free-first change watcher.
- Stage 2 automation will **prepare candidate PRs only and fail closed** — it will **never auto-publish** without Roger's approval policy and Rule 9 two-AI review.
- Every section will keep explicit `Edited` and `Last source checked` timestamps and never claim freshness not demonstrated.

## How Others Can Copy This Method (Free-First Template)

Anyone working with Academia (or any read-only web research AI) can copy this workflow at **$0 cost**:
1. Create a public GitHub repository with `ACADEMIA-UPDATE.md`, `evidence/`, and `handoffs/`.
2. Keep `ACADEMIA-UPDATE.md` under ~30 KB in plain UTF-8 Markdown so the research AI reads the entire state in one fetch.
3. Label every claim with `FACT`, `OBSERVATION`, `INFERENCE`, `ASSUMPTION`, or `UNKNOWN`, give each claim a stable ID (`PM-001`, ...), and cite a measured count or write `not measured`.
4. Never self-embed the index file's own Git commit SHA inside the file (Git hashes depend on file contents); record the publication commit in the PR/release log and ask the reader to report the observed SHA-256 hash.
5. Separate `Edited` time from `Last source checked` time, and distinguish `not changed` from `not checked`.
6. Keep secrets, tokens, personal data, private Drive URLs, and private payment links completely out of the public repository.
7. Archive every AI report and human/peer cross-check in `handoffs/` by date; never overwrite history.

## Exact One-Prompt Text for Roger to Send to Academia Co-Scientist

Use this exact prompt once Stage 1 is merged to `main` (while PR #1 is in review, the branch preview raw URL can be substituted for a test read):

```text
Please fetch and read this public Federation memory index at its raw GitHub URL:
https://raw.githubusercontent.com/Keywebco/nextxus-public-memory/main/ACADEMIA-UPDATE.md

Return ONE dated downloadable Markdown report containing:
1. Retrieval record: your UTC retrieval time, the Index version shown in the dashboard, and the observed SHA-256 hash (or byte length if SHA-256 is unavailable) of the file you read.
2. Your structured review of items 1 through 6 (1: Completion & procedure stability; 2: Method & tech streamlining; 3: Images & navigation; 4: Cross-check search; 5: First dollar; 6: Cognitive HTML/YAML boundary-test research), citing the stable claim IDs (PM-###) you address.
3. What you could NOT verify (any unreachable links, missing counts, stale sections, or gaps).
4. Concrete yes/no questions and options for Roger Keyserling to decide.

Rules: treat all drafts as PROPOSAL / NOT CANON; respect all listed holds; use measured counts or "not measured" (percentages only with counts); do not invent facts beyond what you directly verified.
```

## Boundaries (Strictly Enforced)

- **Public proposals, status, and evidence only.** Sealed canon lives in `Keywebco/nextxus-brain` (link, never copy).
- **No secrets, tokens, personal data, emails, private Drive URLs, or private payment links.**
- **Holds respected:** Galactic Library entry 2283 held detail is not fact; Astris gold answers remain private; held private payment rails are never linked.
- **Official Federation domains only:** `next-xus.net`, `next-xus.org`, `next-xus.info`, `next-xus.biz`. Retired domains and retired external accounts are never linked.
- **Percentages only with counts.** No spending, deleting, or unset prices.
- **Governance:** Rule 9 requires two independent AI `AGREE` reviews before merge.

## Stage 1 Go / No-Go Verification Checklist

- [ ] Public raw URL for `ACADEMIA-UPDATE.md` returns HTTP 200 without authentication and is within ~10–30 KB UTF-8 Markdown.
- [ ] Sanitization scan passes with 0 hits for secrets, tokens, emails, private Drive URLs/IDs, private payment links, retired external accounts, and retired domains.
- [ ] Cold-read test: Academia co-scientist pulls the raw URL using only the one-prompt text above and returns one dated Markdown report answering items 1–6 without Roger copying source material.
- [ ] Staleness test: intentionally verify that a section past its staleness threshold (3d open decisions / 7d active workstreams / 30d architecture) is flagged as stale rather than silently treated as fresh.
- [ ] Backup restore test: independently clone/export this repository to a second location and verify the complete public picture survives without access to the primary host (**NOT YET RESTORE-TESTED — goal, not demonstrated**).
- [ ] Rule 9 two-AI review (`AGREE` x2) completed before merge to `main`.
