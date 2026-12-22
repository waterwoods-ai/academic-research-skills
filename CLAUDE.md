# Security Track Overlay (user-owned, dev branch)

This fork adapts ARS for **security-conference research** (CPS security,
IoT security, AI/ML security). The upstream suite assumes ML/journal
conventions; the rules below override those defaults. Upstream's own
instructions live in `.claude/CLAUDE.md` and still apply where not
overridden here.

## Default assumption

Unless the user says otherwise, every paper task targets a security venue:
the Big 4 (IEEE S&P, NDSS, ACM CCS, USENIX Security) or a tier-2 venue from
the tracked list. Since 2026-10-06 this is built into the suite (the routing
core in every skill and the session-start announcement). When the stock ARS
defaults apply instead is decided only by the opt-out rule in
`security-track/SKILL.md` § Activation.

## Required reading before paper work

Before planning, outlining, drafting, reviewing, or revising a paper, read
the relevant files from `security-track/references/`:

| Task | Read first |
|---|---|
| Venue choice, submission planning | `big4_venue_profiles.md` + `deadlines_current.md` |
| Writing / outlining / revising | `security_paper_conventions.md` |
| Peer-review simulation (`/ars-reviewer`, reviewer skill) | `security_reviewer_personas.md` |
| Ranking / tier questions | `conference_ranking_2025.json` |
| Reviewer comments / rebuttal / revision / re-review | `major_revision_playbook.md` |
| Literature search / coverage expansion | `perspective_retrieval_protocol.md` |

## Overrides of stock ARS defaults

- **Citations:** IEEE/ACM numeric style, NOT APA 7.0. Two-column
  conference LaTeX, hard page limits — not journal word counts.
- **Structure:** Intro / Threat Model / Design / Implementation / Eval /
  Discussion / Related Work / Ethics — not IMRaD. A paper without an
  explicit threat-model section is incomplete.
- **Reviewer panel:** when the paper targets a security venue, the
  `academic-paper-reviewer` panel MUST use the five personas in
  `security_reviewer_personas.md` (PC Chair, CPS, IoT/embedded,
  Adversarial-ML, threat-model skeptic) instead of journal-field personas,
  the target venue's exact decision vocabulary (see
  `security-track/references/major_revision_playbook.md` §1 — only NDSS
  still has a Major Revision), and the standard rejection anchors in that file.
  This composes with — does not replace — the stock review process
  (5 independent reviewers, synthesis, integrity gates).
- **field_analyst_agent:** for security papers, skip journal-field
  detection and configure the panel from the personas file directly.

## Deadlines are never recalled from memory

Quote deadlines ONLY from `security-track/references/deadlines_current.md`.
If its `Fetched` timestamp is older than 7 days, refresh first:
`python3 security-track/scripts/fetch_deadlines.py`. If the fetch fails,
say the calendar is stale — do not fill in dates from model memory.

## Repo conventions (own product; upstream is a reference)

- Since 2026-10-06 this repository is maintained as its own product (Tom's
  decision). The security track and the other user-owned skills are part of
  the suite, and any file may be edited, upstream-owned or not. Nothing is
  merged from upstream any more.
- All work is on `dev`. `main` is frozen at the last merged upstream commit
  and serves only as a comparison baseline.
- Upstream updates are reviewed and ported by hand: `git upstream-review`,
  then port what is worth having. The procedure, the last reviewed upstream
  change and the review log are in `UPSTREAM.md`.
- Upstream is CC-BY-NC 4.0: keep its attribution (LICENSE, NOTICE.md,
  CITATION.cff, author credits) and keep the work non-commercial.
- Every skill is a full member of the suite and passes the suite's own lints:
  registered in `.claude/CLAUDE.md`, the marketplace and plugin manifests, the
  `MODE_REGISTRY.md` count and `scripts/check_data_access_level.py`, and
  carrying the routing-core block and a Version Info table.
- Agent prompts for our skills live in `novelty-engine/roles/` (the `agents/`
  inventory lints still apply), and our skills add no slash commands.

## Review & execution conventions

- **All review output goes to `ars-review/`.** Every `ars-reviewer` / re-review
  round writes its decision + numbered task list, the Phase-0 compliance table,
  the panel reports, and the manuscript snapshot under `ars-review/round-N/`
  next to the manuscript — never only to chat. This keeps re-review
  zero-argument and the review history auditable (see
  `security-track/SKILL.md` § Review Workspace).
- **Local Python runs in `~/.venv`.** When a task needs to run Python locally
  (the review-workspace validator, the knowledge-index / behavior linters,
  `fetch_deadlines.py`, or any review/experiment helper), activate the shared
  `~/.venv` first (`source ~/.venv/bin/activate`) — not system Python or an
  ad-hoc venv. Remote GPU experiments keep their own compute environment.

## Research disposition (standing rule)

- **Aim = novelty + improving existing methods.** Position the work as
  advancing/extending prior work — cited as the baseline to beat and build on,
  never as an exercise in exposing other researchers' faults in their
  published papers. A systematic break of a class of defenses paired with the
  hardening that restores it is this constructive form, and its hardening may
  compose known mechanisms (`security-track/references/big4_operating_model.md`
  §2; PI, 2026-12-22).
- **A negative / unmet experimental result is a lead to investigate, never a
  stopping point.** Go deep for the ROOT CAUSE (a bug? a mis-tuned baseline? a
  wrong assumption? a mechanism gap?), fix it and improve — or rigorously
  establish whether the approach is genuinely workable. Do NOT settle with
  "let's just honestly report the negative"; reach that outcome only by
  evidence of unworkability, after the root cause is understood.
- **Algorithm-heavy work is checked against the math.** Correctness,
  complexity, and convergence are proven or cited from the underlying theory,
  never asserted. A hypothesis must state WHY it should hold (its
  fundamentals, from first principles or known results), be broken into
  sub-claims, and each part verified — never assumed whole.
- **Kill the topic before building it (Day-0 stop-loss gate, 2026-12-20).** No
  experiment script, container, build, dataset download or GPU job for a new
  topic or a pivot until its Day-0 card passes the five checks of
  `security-track/references/day0_stop_loss_gate.md`: architecture first,
  primary sources read in full to kill it first, a novelty sentence before any
  phenomenon or breadth gate, no pivot to a debugging by-product without a cold
  start, and a one-page pre-mortem attacked by a fresh session. Digging for a
  refuted hypothesis's root cause continues; promoting what the digging turned
  up into the next topic does not.
- This changes the DISPOSITION, not the integrity rules: numbers still come
  only from the ledger, claims stay calibrated to evidence, success criteria
  stay frozen, no goalpost-moving or cherry-picking
  (`research_integrity_protocol.md`). Dig deeper — never fabricate, never
  p-hack.
