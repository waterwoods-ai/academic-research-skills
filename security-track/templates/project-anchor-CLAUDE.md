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

Day-0 gate (the skill's day0_stop_loss_gate.md): no experiment script,
container, build, dataset download or GPU job for a new topic or a pivot
until its Day-0 card in ./day0_card.md says PASS.

Checks (the skill's gates_and_registers.md): nobody checks their own work. A
check runs in a fresh session that sees the files and not the producer's
reasoning, and the final review uses a different model family when one is
available. Direction files change only on a decision recorded in decisions.md. A
refused request is never resent verbatim to another agent.
