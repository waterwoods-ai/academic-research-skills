# Lab Orchestration Protocol (Custom — Security Track)

> How several AI agents share one research project as a small security lab, so
> that no critical result rests on a single agent. Run it WITH
> `research_loop_protocol.md`: that file says what each stage must produce;
> this one says which role produces it, which role checks it, and which role
> may write which file.
> Role design: the researcher's `orchestration.md` (adopted 2026-10-05).
> **Roles are functions, not tools.** Since 2026-12-09 this protocol assigns
> no role to a named agent or product (Tom's decision); each project records
> who holds which role (§ Assigning the roles).

## Principles

1. **Planning, building and judging are split.** The Advisor plans and
   reviews but builds nothing: it writes no code, runs no experiment and
   writes no paper text. The Experimenter builds and runs. The Researcher
   coordinates, verifies and writes. No role is the only judge of its own work.
2. **No critical result has a single owner.** Every item has a primary role
   and an independent checker (matrix below). A checker never checks its own
   contribution.
3. **Retrieval, not recollection.** A novelty or prior-art judgment counts only
   with a retrieved source (title, authors, year, identifier). "I know of no
   such work" from memory is a lead to search, never a verdict. In earlier
   rounds, reviewers judging novelty from memory missed published work twice.
4. **The reviewer stays out of creation.** The Advisor does not generate
   ideas, write code or write the paper, so its attacks on them are
   independent. Its own plan is checked by the Researcher, and the PI approves
   it.
5. **The PI decides.** Agents propose; the researcher has final authority over
   the research question, security scope, design freezes, compute launches,
   interpretation and claims.
6. **Files, not chat.** Every hand-off is a file. Each file has one writer.

## Roles

| Role | The questions it asks | Owns |
|---|---|---|
| **Principal Investigator** (you) | What contribution are we actually trying to make? | Decisions: direction, scope, plan approval, freezes, compute go, claims |
| **Advisor; Reviewer #2** | What is the full research plan? What is my professional opinion at this gate? Why should this paper be rejected? | The full research plan, written at the very start and revised once the research question is fixed; a professional opinion at every gate; attacks on novelty (with retrieved papers), threat model, methodology, statistics, evaluation and contribution; the review rounds; the reject-reasons register; the sentence-level citation audit; the final review before submission |
| **Researcher; coordinator** | How does the plan break into doable sub-plans? Is the method sound? Is it novel? What do the results show? | Sub-plans and task briefs; literature (scouting, systematic review, Elicit and Zotero, retrieval subagents); its own ideas; methodology verification; novelty verification by retrieval; result analysis and the claims register; the research question, contribution card and paper; recording the PI's decisions |
| **Experimenter** | What is the actual attacker/defender problem? What novel method solves it? Does it work? | Ideas; threat model and attack surface; novel-method proposals (`novelty-engine`); experiment plans until frozen; implementation, runs on the GPU host under its resource limits, the run ledger, results, the method changelog, the artifact |

**The Advisor builds nothing**, so it can review code and results it did not
produce. Review briefs are artifact-only: they name the files under review,
and each objection must cite the file and section it rests on, plus a
retrieved paper for any novelty objection. An objection without a citation
does not count.

**Final review (HOWTO Step 17).** By the Advisor. If it runs in a session that
has seen the review rounds, it is a final check, not a blind one, and its
record says so.

**Two sources of ideas.** The Researcher and the Experimenter generate ideas
separately, each in its own file. Neither verifies the novelty of its own
ideas: the Researcher verifies the Experimenter's by retrieval, the Advisor
verifies the Researcher's.

## Assigning the roles

The skill assigns no role to an agent. Each project names the agent that
holds each role in its anchor file (`CLAUDE.md` / `AGENTS.md`, block "Roles
in this project"; templates in `templates/`), and the PI may change the
assignment at any time by editing that block.

- **One agent may hold several roles; a check is never folded.** A check runs
  in a fresh session that sees the artifact but not the producer's reasoning.
- **Different model families are independent sources of error.** Where more
  than one family is available, give the Advisor role to a different family
  from the roles it reviews, and use a different family for the final review.
- **A brief names the role**, never assumes it from the tool that receives it.

## Who writes which file

Use the research loop's file names; macOS treats `RESEARCH_QUESTION.md` and
`research_question.md` as one file, so never create upper-case duplicates.

| Writer | Files |
|---|---|
| Advisor | `research_plan.md`; `reviews/` (`advisor_opinions.md`, `reject_reasons.md`); the review files of each `ars-review/round-N/` (decision, compliance, snapshot) |
| Researcher | `subplans/`, `decisions.md`, each round's `changelog.md` and `response.md`, `ars-review/cold-read.md`, `research_question.md`, `contribution_card.md`, `claims.md`, `ideas_researcher.md`, `verification/` (methodology and novelty reports), `gap_registry.md`, `literature.md`, `literature/`, `paper/` |
| Experimenter | `rq_cards.md`, `security/` (threat model, attack surface, defense assumptions, hypotheses, adversarial cases), `novelty_engine/`, `candidate_cards.md`, `screening_plan.md` and `validation_plan.md` until frozen, `method_changelog.md`, code (`src/`, `experiments/`), `tests/`, the run ledger (`ledger/`), `results/`, the artifact |

- **Direction files change only on a recorded decision.** `research_plan.md`,
  `research_question.md`, `contribution_card.md` and `claims.md` change only
  after the Researcher writes the PI's decision into `decisions.md` in the
  PI's own words, with the date and what it supersedes. Then the file's writer
  edits it. Other roles propose changes in their reports.
- **Frozen plans** change only through a logged RE-FREEZE decided by the PI.
- **An unexplained change** to any file is an incident: find the writer before
  trusting the file (`ide-agent-orchestration` coordination notes list where
  each agent's tool calls are logged).
- **Existing projects** keep their layout and file names (for example
  `ideas_claude.md`); record each folder's writer in the project's `AGENTS.md`.

## Independent-check matrix

| Item | Primary | Independent checker | The check must contain |
|---|---|---|---|
| Full research plan | Advisor | Researcher | Feasibility against the resources and compute budget; a testable success criterion per phase; then PI approval |
| Sub-plans | Researcher | Advisor | Every plan item covered; nothing added that the plan does not ask for |
| Literature search | Researcher | Advisor | Missing-paper attack with retrieved citations |
| Novelty of the Experimenter's ideas and candidates | Researcher (retrieval) | Advisor | An attempt to invalidate it with a retrieved paper; no citation, no objection. The objection changes the claim only after the overlap perusal shows the paper delivers it |
| Novelty of the Researcher's ideas | Advisor (retrieval) | Experimenter | A second, independent retrieval |
| Threat model | Experimenter | Researcher | The 11 fields and three stress tests of `threat_model_workbench.md` |
| Method and formalization | Experimenter | Researcher | Correctness, complexity and convergence proven or cited (iron rule 5) |
| Hypotheses | Experimenter | Researcher | Fundamentals stated, decomposed into sub-claims (iron rule 5) |
| Experiment design | Experimenter | Researcher | Feasibility, statistics, fairness to every baseline and candidate, disjoint held-out |
| Implementation | Experimenter | Researcher | Code read against the method and threat model; the pre-run checks of S5 |
| Result analysis and statistics | Researcher | Advisor | Recomputed from raw outputs in the ledger, not from summaries |
| Result interpretation | Researcher | Advisor | Each claim challenged against its evidence in `claims.md` |
| Related work | Researcher | Experimenter | Every cited difference checked against the cited paper |
| Paper writing | Researcher | Advisor | Sentence-level citation audit: SUPPORTED / PARTIALLY SUPPORTED / UNSUPPORTED |
| Review simulation | Advisor | Experimenter | A second reading of the same draft; disagreements listed |
| Standard conformance check (`research_standard_check.md`) | Advisor | PI | Every row scored 2 points at an artifact; a zero in a core row is reported to the PI before anything else |
| Reproducibility | Experimenter | Researcher | Clean-checkout re-run of the 4-check audit |
| Final review | Advisor | PI | The record states whether the session had seen the review rounds |

## Claims register (`claims.md`)

One line per claim the paper will make, from the Contribution Card to
submission:

```
C01 | <the claim, as it will read in the paper>
    | evidence: <ledger run ids; table or figure; statistical test>
    | status: PROPOSED / PILOT-SUPPORTED / CONFIRMED / NARROWED / REFUTED / DROPPED
    | checked by: <role, agent, date> | limitations: <what the evidence does not cover>
```

- CONFIRMED needs ledger evidence and a check by a role that did not
  produce it.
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

Reviewer #2 writes its objections here from Stage 2 onward:

```
R01 | <reason to reject> | dimension: novelty / threat model / methodology / statistics / evaluation / contribution
    | raised: <role, agent, date> | status: OPEN / FIXED / REBUTTED / LIMITATION | cleared: <role, agent, date>
```

FIXED and REBUTTED need evidence (a ledger run, a retrieved source, a proof).
LIMITATION needs the PI's approval and goes into the paper. Reviewer #2
confirms each clearance; the role that fixed it cannot. A reason about the
Advisor's own plan is confirmed by the Researcher instead. No serious reason
may be OPEN at submission. Once a draft exists, `ars-review/` rounds carry the
review and this register keeps the open items.

## Stages, owners and gates

The lab's stages run the research loop; the HOWTO step numbers are in brackets.

| Lab stage | Loop | Primary | Check / gate |
|---|---|---|---|
| Research plan [0.5] | — | Advisor writes `research_plan.md`; Researcher breaks Phase A into sub-plans | Researcher checks the plan; PI approves |
| 0 Problem selection [1a] | S0 | Researcher, with the PI | — |
| 1 Systematic literature review [1b] | S1 | Researcher | Advisor |
| 1.5 Gap deep-dive [1.5] | S1.5 | Researcher (`find-research-topic <gap>`, four tests, gap card v3) | Advisor (card, then the gap pre-review with the 14 anchors); PI decides DEEPENED / RESHAPED / FILLED / FILLED-FOR-US / DROPPED |
| 2 Ideas [2] | S1–S2 | Experimenter and Researcher, independently | — |
| 3 Novelty and gap verification [3] | S1–S2 | Researcher for the Experimenter's ideas, Advisor for the Researcher's; the Advisor's opinion; the standard conformance check, design rows | **Gate 1** |
| 4 Threat model [2–4] | S2 | Experimenter | Researcher — **Gate 2** |
| 5 Research question [4] | S2–S3 | Researcher writes `research_question.md` on the PI's decision | — |
| Plan revision [4.5] | — | Advisor revises `research_plan.md`; Researcher writes the sub-plans for Phases B–C | Researcher checks; PI approves |
| 6 Method proposal [5a–5b] | S3 | Experimenter; the Researcher may add candidates | Researcher (methodology, novelty); Advisor |
| 7 Experiment design [5b, 8] | S3–S4 | Experimenter; experiments listed in spend order, the direct core test first | Researcher |
| 8 Scientific review [6, 9] | S3–S4 | Advisor (Reviewer #2 and opinion) | PI freezes |
| 9 Implementation and pilot [7.5, 10] | S5–S5a | Experimenter | Researcher |
| 10 Confirmatory experiments [10–12.5] | S5–S6a | Experimenter | **Gate 3** |
| 11 Result analysis [12, 12.5] | S6–S7 | Researcher: the direction check (three questions, whole paper) first, then the local analysis | Advisor (opinion; the standard conformance check, all rows); `claims.md`; PI renews or re-centres |
| 12 Paper writing [13] | S8 | Researcher | Advisor — **Gate 4** first |
| 13 Reviewer #2 attack [14, 16] | S8 | Advisor | Experimenter |
| 14 Additional experiments [15] | S8 | Experimenter | Researcher |
| 15 Artifact and reproducibility [17.2] | S8 | Experimenter | Researcher |
| Final review [17] | S8 | Advisor | PI |

The HOWTO keeps Scientific review (Steps 6 and 9) before any GPU time, so a
flawed plan is caught before it costs compute.

**Gates.** No stage advances because an agent says it is done.

- **Gate 1 — novelty, before implementation:** more than 30 directly relevant
  papers checked; the closest 5 identified; the difference from each
  documented; the Advisor unable to invalidate the novelty with a retrieved
  paper, where every paper raised has been perused (overlap card) before any
  claim changed (iron rule 7); the gap the RQ rests on has status DEEPENED
  with its card v3, a closing experiment the lab can afford, a core that
  survived the gap pre-review (iron rule 8); no zero in a design row of the
  standard conformance check (`research_standard_check.md`).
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
  first (`security_framing_protocol.md`); the Advisor's professional opinion;
  the standard conformance check with all rows scored and no zero in a core
  row (`research_standard_check.md`). If these have no convincing answer, do
  not start writing.

## When an agent refuses

A refusal is never retried verbatim on another model, and never rephrased to
get past it. The coordinator reads what was refused and routes each part:

| Blocked portion | Route |
|---|---|
| Literature, explanation | Researcher |
| Threat model, attack-surface analysis | Experimenter |
| Defensive implementation | Experimenter |
| Analysis, statistics | Researcher |
| Planning, review | Advisor |
| Potentially sensitive execution, or anything outside `AUTHORIZED_RESEARCH.md` | **stop — PI review** |

The coordinator records the refusal, the routing and the PI's decision in
`decisions.md`.

Every project that runs attacks, even on a testbed, keeps an
`AUTHORIZED_RESEARCH.md` (template in `templates/`): environment, permitted,
not permitted, data handling, disclosure, approver and date. Agents work only
inside it; the paper's Ethics Considerations section is written from it.

## Briefing the agents

- Every agent loads the ARS and security-track skills (Claude Code and
  Codex through their plugins, opencode through the links in its skills
  folder), so a brief can name a skill or a reference file directly.
- **The suite is security-first** (routing core; opt-out only under
  security-track § Activation), so a brief does not restate the security
  conventions. It names the target venue, which sets the template, page
  limit, ethics requirements and decision terms.
- **Every brief states:** the role, the files the agent may write (that
  role's only), the stop point, and a short numbered reply format.
- **Reviewer #2 gets artifacts, not conclusions:** the plan, draft or results,
  never another agent's opinion of them.
- With the `ide-agent-orchestration` skill installed, the coordinator sends
  each brief through that agent's bridge and reads results from the files.
