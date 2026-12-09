# Research Standard Check (Custom — Security Track)

> One scorecard that verifies a project against the standard the four venues share:
> a novel, important security contribution, supported by rigorous and transparent
> evidence. It adds no new work product. Each row points at an artifact the research
> loop already produces, so the check shows what is missing, and where.
> Source: the reusable standard for top-tier security research the PI supplied on
> 2026-12-09 (twelve areas, scored 0 to 2), mapped onto this track's artifacts.
> It replaces the 7-dimension, 5-point readiness scorecard of S7.

## What it is for, and what it is not

- **It finds gaps. It does not predict acceptance.** A high total cannot compensate
  for a central claim that is not novel, not important or not supported.
- **It does not replace** the 14 rejection anchors (they attack the work; this checks
  that every part of the argument exists), the Phase-0 compliance check (the
  manuscript against the venue's rules) or the venue verdict in the venue's own
  decision terms (`major_revision_playbook.md` §1).
- **Conference rules are a separate matter.** Page limits, required appendices,
  artifact dates, anonymity, ethics forms and AI-use rules change by year and cycle.
  They are read from the target edition's call (`big4_venue_profiles.md`) and
  checked in Phase-0, not scored here, except as part of row 12.

## Scoring

| Score | Meaning |
|---|---|
| 0 | Missing or unsupported |
| 1 | Partly addressed; needs more evidence or precision |
| 2 | Clear, specific and supported |

**A 2 needs a pointer.** The scorer writes the file and section, or the ledger, run
or round id, that supports the row. A row with no pointer scores at most 1. A row
that cannot be judged yet at this stage is `n/a (not yet)` and is left out of the
total.

**The content is judged, not the file name.** An artifact kept under another name,
or spread over several files, counts. The scorer says which file it treated as which
artifact. The names in the table below are this track's defaults.

**A pointer names the version it was checked against.** Evidence produced for an
earlier claim, design or manuscript (an overlap card written before the claim
changed, a compliance table for an older PDF) earns at most 1 until it is redone for
the current one.

**0 or 1.** A 0 means nothing in the files addresses the row, or the only support is
the project's own statement that it is done. A 1 means the row is addressed and
something specific is missing; the scorer names it.

## The twelve rows

Rows 3 to 6 are the **core rows**.

| # | Area | A 2 means | Where the evidence is |
|---|---|---|---|
| 1 | Important security problem and clear scope | The problem, who or what is at risk, and evidence that it matters beyond the motivating example | Gap card v3 (cause, practice); `research_question.md`; the framing chain of `security_framing_protocol.md` |
| 2 | Specific research question and falsifiable claims | The main contribution in one or two sentences; each claim has a result that would weaken or falsify it | `research_question.md`; `claims.md`; the pre-registration card (numeric success criteria) |
| 3 | Explicit, justified threat model and assumptions **(core)** | Goal, access, capabilities, knowledge, constraints and success condition stated and justified for the deployment; knowledge levels evaluated separately where they change the claim. For a defense, the custom-fit test asks whether the threat model was shaped so that the defense works | The 11 fields and three stress tests of `threat_model_workbench.md` |
| 4 | Convincing novelty against the closest prior work **(core)** | The closest papers perused against the current claims; what this study establishes that they could not. A difference that is only a new name, a new dataset or a combination of known parts cannot score 2; it scores 0 when the closest work was not identified or already delivers the claim | Gap card v3 (closest 3 perused, overlap cards); the Gate 1 record; `method_change_provenance.md` for a changed mechanism |
| 5 | Sound method and appropriate baselines **(core)** | Method, assumptions, baselines, measurements and analysis fit the question; no design choice inflates the result; baselines are current and configured at their best | Contribution Card; frozen Validation Plan; `evidence_bar.md` Part B |
| 6 | Evaluation directly tests the main claims **(core)** | Every claim in the abstract maps to an experiment run under the conditions the paper promises, with variations and failure cases | `claims.md` mapped to ledger ids; the core experiment; the pre-registration hash |
| 7 | Realism and relevance of the experimental setting | Each result carries its evidence setting and what that setting does and does not support; real systems where the claim needs them. The scorer reports the two separately (labelling, realism) and scores the weaker | Ledger evidence-setting field; `evidence_bar.md` (real systems) |
| 8 | Results, failures and limitations reported honestly | All targets reported, not the winning subset; "not evaluated" kept apart from "evaluated and unsuccessful"; each limitation stated once | Ledger verdicts (MET / UNMET / INCONCLUSIVE / NOT RUN); `claims.md` limitations; `abandoned.md` |
| 9 | Ethics, disclosure and possible misuse | Stakeholders, harm, consent and disclosure analysed at project start and kept current; misuse and deployment risk addressed | `AUTHORIZED_RESEARCH.md`; the disclosure record; the Ethics Considerations draft |
| 10 | Artifacts and reproducibility | Code, data, configurations and scripts regenerate every table and figure; what cannot be shared is explained with another way to assess the claim; the artifact link works (Phase-0 P0-2 is scored here) | The pre-submission 4-check audit; the artifact package; the Open Science appendix |
| 11 | Paper argument and presentation are clear | A general security reviewer follows problem, contribution, assumptions and evidence without guessing | The writing and argument audit (`writing_argument_audit.md`) with no Critical item open; the skim test and the P1 to P7 argument of `security_paper_conventions.md`; the cold read |
| 12 | Fit with the chosen conference | The primary contribution is security or privacy and matches the venue's scope and track; the edition's rules have been read. For a venue with no profile in `big4_venue_profiles.md` (every tier-2 venue), the scorer reads the edition's call and records which rules it read | Phase-0 rows P0-4, P0-5 and P0-8; `big4_venue_profiles.md` |

## When it runs

| Point | Rows | Rule |
|---|---|---|
| **Gate 1** (before any build) | 1, 2, 3, 4, and 5, 6, 9, 12 as designed (the closing experiment and the ethics analysis exist on paper) | No zero in a core row; a zero sends the project back to the stage that owns the row |
| **Gate 4** (before drafting) | All twelve | No zero in a core row; no drafting until it is repaired or the PI overrides |
| **Portfolio check** (when the PI asks) | Before Gate 1: rows 1 to 4 and 9. Between Gate 1 and a draft: the Gate 1 rows. From a draft onward: all twelve | Reported in the portfolio file; changes no gate |

**The zero rule is binding.** A zero in novelty, threat model, method or evaluation
means the research design needs work before the paper is polished. The gate does not
pass. The finding is triaged as S7 does: an EXPERIMENT finding becomes a planned run,
an IDEA-LEVEL finding goes back to S6 or S3; for row 4 the gap goes back to S1.5.
The PI may override; the override is recorded in `decisions.md` in the PI's words,
with the row and the reason.

A zero in any other row becomes a numbered task that must be closed before
submission. A 1 becomes a task with no deadline attached by this check.

## Who scores

A session that did not build the work: a fresh session that sees the files and not
the producer's reasoning, of a different model family when one is available
(`gates_and_registers.md`, principle 1). It may be handed a list of pointers, never
an argument. The scorer answers the ten questions below in one line each before
scoring.

## Ten questions before the score

| # | Question | Feeds row |
|---|---|---|
| 1 | What is the paper's single main claim? | 2 |
| 2 | What is the closest prior work, and exactly how does this paper advance beyond it? | 4 |
| 3 | Which assumptions does the result depend on? Is any hidden or unrealistic? | 3 |
| 4 | Does the evaluation test the claim under the conditions the paper promises? | 6 |
| 5 | Are the baselines strong and fairly configured? | 5 |
| 6 | Could another researcher reproduce or independently assess the central result? | 10 |
| 7 | What is the strongest counterargument a reviewer could make? | 4, 5, 6 |
| 8 | What result or experiment would change the conclusion? | 2, 6 |
| 9 | Does the paper distinguish "not evaluated" from "evaluated and unsuccessful"? | 8 |
| 10 | Is this a good fit for the target conference's security focus? | 12 |

## Output

Append each run to `reviews/standard_check.md` in the project:

```
STANDARD CHECK | <project> | <date> | <Gate 1 / Gate 4 / portfolio> | scored by <role, agent>
Ten questions: <one line each>
 #  Area                                    Score  Evidence (file and section, or ledger id) / what is missing
 1  Security problem and scope              ?
 2  Research question, falsifiable claims   ?
 3  Threat model and assumptions (core)     ?
 4  Novelty vs closest prior work (core)    ?
 5  Method and baselines (core)             ?
 6  Evaluation tests the claims (core)      ?
 7  Realism of the setting                  ?
 8  Honest results and limitations          ?
 9  Ethics, disclosure, misuse              ?
10  Artifacts and reproducibility           ?
11  Clarity of the argument                 ?
12  Venue fit                               ?
Total: ?/<2 x rows scored>   n/a rows: <list>   Core rows 3 4 5 6: ? ? ? ?
Zero in a core row: <none | row, and where the project goes back to>
Tasks: <numbered, one per row scored 0 or 1>
PI decision: <pass / back to stage / override, with the PI's words>
```

The portfolio file carries, per project, the date, the total, the four core
scores and the open tasks of the latest run.
