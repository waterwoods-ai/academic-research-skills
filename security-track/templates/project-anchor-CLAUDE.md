# <Project Name> — Security Research (anchor file)

This directory is a CPS / IoT / AI-security research project targeting
Big-4 / tier-2 security venues. For ANY research or paper task here, load
and follow the **security-track** skill (academic-research-skills plugin)
and its research-loop protocol (S0–S8) BEFORE answering.

Project state (keep current):

- Target venue: <venue year, e.g. NDSS 2027>
- Research-loop stage: <S0–S8, e.g. S4 design frozen>
- Paper file: <path, e.g. ./paper.tex>
- Review workspace: ./ars-review/ (if present, re-review reads it)

Hard rules: conference deadlines ONLY from the skill's
deadlines_current.md; paper numbers ONLY from the experiment provenance
ledger; success criteria frozen at design freeze.

Roles in this project (if it runs as a multi-agent lab; see the skill's
lab_orchestration_protocol.md). The skill assigns no role to an agent: the PI
fills in who holds each role here. Write only your own role's files:
- Advisor and Reviewer #2 (builds nothing): <agent>
  research_plan.md, reviews/ (advisor_opinions.md, reject_reasons.md), ars-review/
- Researcher and coordinator: <agent>
  subplans/, decisions.md, research_question.md, contribution_card.md, claims.md,
  ideas_researcher.md, verification/, gap_registry.md, literature.md, literature/,
  paper/
- Experimenter: <agent>
  rq_cards.md, security/, novelty_engine/, candidate_cards.md, plans until frozen,
  method_changelog.md, code, tests/, ledger/, results/, artifact
One agent may hold several roles, but nobody checks their own work: a check
runs in a fresh session that sees the files and not the producer's reasoning,
and the final review uses a different model family when one is available.
Direction files change only on a decision recorded in decisions.md. A refused
request is never resent verbatim to another agent.
