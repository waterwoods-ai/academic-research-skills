# Gates and Registers (Custom — Security Track)

> The Day-0 gate and the four gates a project passes, the two registers that track its claims and
> the objections to them, and the rules that keep a check independent. Run it
> WITH `research_loop_protocol.md`: that file says what each stage must
> produce; this one says what must hold before the project moves on.
> Until 2026-12-09 this content sat inside a multi-agent lab protocol (roles,
> file ownership by role, a role-by-role check matrix, briefs between agents).
> The PI removed the orchestration on that day. What remains applies to any
> agent, working alone or beside others; it assigns nothing to anyone.

## Principles

1. **No result is judged only by the session that produced it.** An
   independent check runs in a fresh session that sees the artifact and not
   the producer's reasoning. Where another model family is available, use it
   for reviews, and for the final review before submission.
2. **Retrieval, not recollection.** A novelty or prior-art judgment counts only
   with a retrieved source (title, authors, year, identifier). "I know of no
   such work" from memory is a lead to search, never a verdict. In earlier
   rounds, reviewers judging novelty from memory missed published work twice.
3. **A reviewer gets artifacts, not conclusions.** A review brief names the
   files under review. Each objection cites the file and section it rests on,
   plus a retrieved paper for any novelty objection. An objection without a
   citation does not count.
4. **The PI decides.** Agents propose; the researcher has final authority over
   the research question, security scope, design freezes, compute launches,
   interpretation and claims.
5. **Files, not chat.** Every result, check and decision is a file. Direction
   files (`research_plan.md`, `research_question.md`, `contribution_card.md`,
   `claims.md`) change only after the PI's decision is written into
   `decisions.md` in the PI's own words, with the date and what it supersedes.
   A frozen plan changes only through a logged RE-FREEZE decided by the PI.
   An unexplained change to any file is an incident: find what changed it
   before trusting the file.

Use the research loop's file names; macOS treats `RESEARCH_QUESTION.md` and
`research_question.md` as one file, so never create upper-case duplicates.

## What gets an independent check

| Item | The check must contain |
|---|---|
| Day-0 card | A fresh session given only the card and the sources it names tries to kill the topic with a retrieved source or an architectural argument (`day0_stop_loss_gate.md` D5); a fresh session also confirms or overturns every KILL before it stands (Verdict) |
| Research plan | Feasibility against the resources and compute budget; a testable success criterion per phase; then PI approval |
| Literature search | A missing-paper attack with retrieved citations |
| Novelty of ideas and candidates | An attempt to invalidate it with a retrieved paper; no citation, no objection. The objection changes the claim only after the overlap perusal shows the paper delivers it |
| Threat model | The 11 fields and three stress tests of `threat_model_workbench.md` |
| Method and formalization | Correctness, complexity and convergence proven or cited (iron rule 5) |
| Hypotheses | Fundamentals stated, decomposed into sub-claims (iron rule 5) |
| Experiment design | Feasibility, statistics, fairness to every baseline and candidate, disjoint held-out |
| Implementation | Code read against the method and threat model; the pre-run checks of S5 |
| Result analysis and statistics | Recomputed from raw outputs in the ledger, not from summaries |
| Result interpretation | Each claim challenged against its evidence in `claims.md` |
| Related work | Every cited difference checked against the cited paper |
| Paper text | Sentence-level citation audit: SUPPORTED / PARTIALLY SUPPORTED / UNSUPPORTED |
| Paper argument and writing | The writing and argument audit (`writing_argument_audit.md`): every issue located, rated and classed TEXT / EXPERIMENT / IDEA-LEVEL; the auditor rewrites nothing |
| Review simulation | A second reading of the same draft; disagreements listed |
| Research standard check (`research_standard_check.md`) | Every row scored 2 points at an artifact; a zero in a core row is reported to the PI before anything else |
| Reproducibility | Clean-checkout re-run of the 4-check audit |
| Final review | The record states whether the session had seen the earlier review rounds; if it had, the review is a final check, not a blind one |

## Claims register (`claims.md`)

One line per claim the paper will make, from the Contribution Card to
submission:

```
C01 | <the claim, as it will read in the paper>
    | evidence: <ledger run ids; table or figure; statistical test>
    | status: PROPOSED / PILOT-SUPPORTED / CONFIRMED / NARROWED / REFUTED / DROPPED
    | checked by: <session or model, date> | limitations: <what the evidence does not cover>
```

- CONFIRMED needs ledger evidence and an independent check (principle 1).
- Every claim in the abstract, introduction and conclusion maps to a
  CONFIRMED id; a sentence with no id is removed, or registered and checked.
- REFUTED stays with its root cause (iron rule 6); NARROWED keeps the original
  wording beside the new one, so the paper cannot drift back.
- Every scope change carries the scope-direction line (`gap_deep_dive_protocol.md`
  Part B): scope v1 at Gate 4, scope now, direction NARROW / WIDEN / RESHAPE, the
  evidence, the PI's decision and what replaces the removed scope. Each review
  round reports the net scope change; two rounds that only narrow trigger a PI
  check against the gap card v3.

## Reject-reasons register (`reviews/reject_reasons.md`)

Every review writes its objections here, from the first review of the plan
onward:

```
R01 | <reason to reject> | dimension: novelty / threat model / methodology / statistics / evaluation / contribution
    | raised: <review, date> | status: OPEN / FIXED / REBUTTED / LIMITATION | cleared: <session or model, date>
```

FIXED and REBUTTED need evidence (a ledger run, a retrieved source, a proof).
LIMITATION needs the PI's approval and goes into the paper. A clearance is
confirmed by a session that did not make the fix. No serious reason may be
OPEN at submission. Once a draft exists, `ars-review/` rounds carry the
review and this register keeps the open items.

## Gates

No stage advances because an agent says it is done. The scientific review of
a plan comes before any GPU time, so a flawed plan is caught before it costs
compute.

- **Day-0 gate — before any engineering, for every new topic and every pivot:**
  the five checks of `day0_stop_loss_gate.md` (architecture first; primary
  sources read in full to kill the topic first; a novelty sentence before any
  phenomenon or breadth gate; no artifact-chasing pivot; a one-page pre-mortem
  attacked by a fresh session). Until the card says PASS, no experiment script,
  container, build, dataset download or GPU job. A KILL stands only after a
  fresh session confirms that its evidence meets the bar (and, on an active
  project, the PI); only the PI overrides a confirmed KILL, in `decisions.md`.
- **Gate 1 — novelty, before implementation:** more than 30 directly relevant
  papers checked; the closest 5 identified; the difference from each
  documented; an independent review unable to invalidate the novelty with a
  retrieved paper, where every paper raised has been perused (overlap card)
  before any claim changed (iron rule 7); the gap the RQ rests on has status
  DEEPENED with its card v3, a closing experiment the project can afford, a
  core that survived the gap pre-review (iron rule 8); no zero in a design row
  of the research standard check (`research_standard_check.md`).
  Also `topic_verification_gate.md` and the Phase 3.5 mechanism re-check.
- **Gate 2 — threat model, before experiments:** attacker goal, knowledge,
  capability and budget; defender assumptions; success criteria
  (`threat_model_workbench.md`).
- **Gate 3 — experimental validity, before a claim is CONFIRMED:** the direction
  check is on record for this result (knowledge, obstacle, direct evidence; Part C)
  and the PI renewed the direction; then appropriate
  baselines, multiple seeds, confidence intervals, ablation, sensitivity
  analysis, no leakage, fair hyper-parameters (S4 checklists,
  `research_integrity_protocol.md` §2, S5 pre-run checks).
- **Gate 4 — contribution, before polishing the paper:** why does the security
  community care; what was unknown before; is this a technique, measurement,
  system, dataset, attack, defense or finding; what would Reviewer #2 attack
  first (`security_framing_protocol.md`); the research standard check with
  all rows scored and no zero in a core row (`research_standard_check.md`).
  If these have no convincing answer, do not start writing.

## Refusals and authorization

A refusal is never retried verbatim on another model, and never rephrased to
get past it. Split the request: the parts that are plainly inside
`AUTHORIZED_RESEARCH.md` (literature, threat-model analysis, defensive
implementation, statistics) continue; execution against a target, or anything
outside that file, **stops for PI review**. Another model's willingness is not
authorization. The refusal and the PI's decision go into `decisions.md`.

Every project that runs attacks, even on a testbed, keeps an
`AUTHORIZED_RESEARCH.md` (template in `templates/`): environment, permitted,
not permitted, data handling, disclosure, approver and date. Work stays
inside it; the paper's Ethics Considerations section is written from it.
