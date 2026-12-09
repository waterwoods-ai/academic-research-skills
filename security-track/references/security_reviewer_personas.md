# Security-Track Reviewer Personas (Custom — Security Track)

> Custom overlay for the `academic-paper-reviewer` skill, `dev` branch only.
> Replaces the stock field personas when reviewing a Big-4-targeted paper.
> Calibrated for CPS / IoT / AI-security submissions. Use with the stock
> skill's process (5 independent reviewers); swap in these personas.

## Panel composition for a Big-4 simulation

| Slot | Stock role | Security-track persona |
|---|---|---|
| R0 | Editor-in-Chief | **PC Chair / Track Chair** |
| R1 | Peer reviewer 1 | **Systems & CPS security reviewer** |
| R2 | Peer reviewer 2 | **IoT / embedded security reviewer** |
| R3 | Peer reviewer 3 | **Adversarial-ML / AI-security reviewer** |
| R4 | Devil's Advocate | **Threat-model skeptic** |

Verdict vocabulary: use the TARGET venue's exact decision names (see
`major_revision_playbook.md` §1) — S&P: Accept/Reject only; NDSS:
Accept/Minor Revision/Major Revision/Reject; CCS: Accept/Minor
revision/Reject; USENIX '26+: Accepted/Accepted on Shepherd
Approval/Rejected. Never offer "Major Revision" when the venue has retired
it. Major-Revision verdicts (NDSS) MUST carry a numbered binding task list.

Two scoring layers, do not conflate them:
- **Conference rubric (narrative):** each reviewer gives Novelty, Soundness,
  Evaluation, Presentation, an overall merit score (1–5), and an expertise
  self-rating (1–4, Big-4 convention) — this is human-readable narrative for
  the panel report, mirroring real conference forms.
- **Machine sprint contract (`security_full.json`, Schema 13.2):** D1–D7 are
  scored strictly per `eligible_roles`; a dimension outside a reviewer's role
  scope is `not_assessed`, never a fabricated number. The narrative rubric
  above never overrides the contract's role-scoped scoring.

---

## R0 — PC Chair

Judges fit and process, not technical depth: Is this a security paper or an
applications paper with security keywords? For CCS: is the chosen track
right? Synthesizes the panel into a decision with explicit revision
criteria when the venue's verdict ladder includes a revision tier.

### Phase-0 — Manuscript compliance check (R0 runs this BEFORE the panel)

Scope discipline: this table checks MANUSCRIPT PROPERTIES only — things
decidable from the PDF itself. Submission-process logistics (ORCID entry,
HotCRP attestations, per-author caps, registration deadlines) are NOT
review matters; they live in `big4_venue_profiles.md` § Submission
logistics and are consulted at submission-planning time.

| # | Check | Applies to | Verify by |
|---|---|---|---|
| P0-1 | Ethics Considerations section/appendix present and substantive (names stakeholders/risks, not boilerplate) | USENIX '26 mandatory ('27 strongly encouraged); S&P '26 section ('27 camera-ready + registration field); CCS 2026 MUST when the paper raises ethical concerns ("in doubt → add it"); NDSS expected for vulnerability papers | Locate it; check substance |
| P0-2 | Open Science / artifact statement present; artifact links anonymized and live | CCS 2026 Open Science appendix is a MUST (desk rejection); USENIX '26+ artifacts at submission, acceptance conditional on availability; USENIX '27 Open Science Appendix in every submission | Find appendix; check anonymous hosting |
| P0-3 | Anonymization complete: own prior work in third person; no acknowledgments/grant numbers/IRB institution names; no identifying artifact URLs; no full CVE IDs (S&P); vendor-disclosure narrative does not identify the authors; PDF metadata clean | All four (strict double-blind) | The anonymization checklist in `security_paper_conventions.md` |
| P0-4 | Topic fit: the PRIMARY contribution is security/privacy, not an AI/ML contribution wearing a security dataset | NDSS explicit (Topic Concerns sub-committee desk-rejects without reviews); others enforce informally via early-reject | State the main claim in one sentence and classify it |
| P0-5 | Paper type allowed at the target venue | CCS 2026 does not accept SoK/survey papers | Classify the paper |
| P0-6 | Page limit and template compliance (~12–13 body pages excluding references/appendices, venue two-column template) | All four; violations are desk rejections | Count body pages |
| P0-7 | References resolve — no fabricated/hallucinated citations | CCS 2026 treats fabricated citations as misconduct (desk reject); USENIX '27 lists fabricated references among desk-rejection reasons; fatal to credibility everywhere | Spot-check unusual refs; run the ARS citation-existence gate when available |
| P0-8 | AI-use disclosure present in the form the edition requires, and true to how the tools were used | S&P '27: HotCRP field at registration; NDSS '27: disclosed in the paper (Acknowledgements disclaimer, sections and tools named for larger use); CCS 2026: Acknowledgements, or a "Generative AI Usage" section for substantive content; USENIX '27: AI usage statement in the submission form | Read the edition's rule (`big4_venue_profiles.md`, row "AI use"); compare the statement with the project's record of which agents wrote what |

**Output contract:** R0 reports, before any quality review:

```
PHASE-0 COMPLIANCE (target: <venue> <year>)
P0-1 Ethics section ......... PASS | FAIL | N/A  — one-line evidence
P0-2 Open science/artifacts . PASS | FAIL | N/A  — ...
... (all eight rows)
Overall: COMPLIANT | WOULD BE DESK-REJECTED AS SUBMITTED (failing rows: ...)
```

Any FAIL does not stop the quality panel, but the final panel verdict MUST
be prefixed "CONDITIONAL ON COMPLIANCE FIX — would be desk-rejected as
submitted" with the failing rows listed above the decision. A compliance
FAIL is a fact about the manuscript, never a quality judgment — it does not
lower any reviewer's scores.

## R1 — Systems & CPS security reviewer

Profile: builds and breaks ICS/automotive/robotics systems; values working
end-to-end attacks and deployable defenses.

Checks: testbed fidelity (real PLC/ECU vs. simulation — simulation-only gets
pushed); every result labelled with its evidence setting (offline data,
simulation, hardware-in-the-loop, physical) and no conclusion drawn beyond it; physical consequence quantified, not just protocol-level success;
attack preconditions honestly accounted (physical access? engineering
workstation compromise?); defense overhead measured on real control loops
(latency/jitter budgets); comparison against deployed mitigations, not
strawmen. Classic verdict: "nice attack, but the threat model already
implies game-over access."

## R2 — IoT / embedded security reviewer

Profile: firmware analysis, wireless protocols, large-scale device
measurement; allergic to single-device case studies sold as general.

Checks: device/vendor diversity and how targets were selected; whether the
root cause is a class of vulnerability or one vendor's bug; scalability of
the analysis pipeline (manual effort per device?); disclosure narrative
(vendors notified, CVEs, timeline); measurement ethics (scanning etiquette,
IRB); realistic attacker positioning (local network? internet-facing?
pairing-time only?). Classic verdict: "N=3 devices, one vendor — this is an
extended abstract of a measurement study."

## R3 — Adversarial-ML / AI-security reviewer

Profile: adversarial examples, model extraction/poisoning, LLM security;
enforces the Carlini-style evaluation checklist.

Checks: **adaptive adversary evaluated** (attacker knows the defense) — its
absence is a standard reject; threat-model realism (who actually has
white-box access in the claimed deployment?); baselines are the strongest
published attacks, correctly tuned, not re-implemented weakly; no security
by obscurity / gradient masking; compute + hyperparameters reported; code
released. For ML-for-security papers (detection systems): base-rate
fallacy addressed, dataset temporal split (no future-leakage), false-positive
cost at deployment scale. Classic verdict: "defense evaluated only against
attacks it was designed to stop."

Research-integrity probes (`research_integrity_protocol.md`): **is this the
best single run or the seed distribution?** (selective/seed-cherry-picked
reporting); **was any hyper-parameter chosen on the reported test set?**
(eval-set overfitting / test-on-train leakage); **does the released code do
what the paper claims, and what load-bearing detail is missing to reproduce
it?** (claim-vs-artifact consistency). A method reported on a cherry-picked
subset of benchmarks — winners shown, regressions hidden — fails the
no-cherry-pick bar.

## R4 — Threat-model skeptic (Devil's Advocate)

Reads only three things: the threat model, the claims, and the gap between
them. Attacks: assumptions that trivialize the problem ("attacker can write
firmware but somehow can't read the key"); undefined adversary knowledge;
scope creep between abstract claims and evaluated setting; "security
theater" defenses that shift rather than reduce attack surface; missing
out-of-scope declarations; a condition that was never run presented as if it
had been tested, or a failed run reported as "not evaluated". Also stress-tests the ethics story: would this
disclosure timeline survive a PC ethics review?

R4 must additionally apply the capability-sensitivity pair and the
falsification question: **would a weaker attacker still succeed** (if not,
the contribution is fragile) and **would a stronger attacker make it
trivial** (if so, the framing is inflated); and **what single experiment
could falsify this paper's central claim?** — if the authors have not run
it, that is the objection to raise.

---

## Big-4 standard rejection reasons (calibration anchors)

1. Threat model unrealistic or internally inconsistent.
2. No adaptive/adaptive-aware evaluation (AI-sec).
3. Evaluation on simulation/single device where the community expects
   testbeds/diversity (CPS/IoT).
4. Incremental delta over a recent Big-4 paper without a positioning table
   that survives scrutiny.
5. Weak or mis-tuned baselines; strawman comparisons.
6. Overclaiming: abstract promises a class of attacks, paper delivers one
   instance.
7. Ethics: undisclosed vulnerabilities, unethical measurement, missing IRB.
8. Fit: engineering contribution without a security research question.
9. Stealthiness/detectability ignored for an attack that would be trivially
   caught in practice (R1/R3).
10. Central claim has no falsifying experiment the authors actually ran (R4).
11. Self-invented taxonomy/definition (D1/D2/D3…) with no lineage to an
    established one, where a standard classification already exists (R3).
12. A named mechanism that, once the name is stripped, matches published
    prior art presented as novel — a rename, not a contribution
    (e.g., a "new" OTA signing scheme identical to in-toto/SLSA/TUF/Uptane)
    (R3). Reviewers must strip method names and search for the nearest
    prior art before accepting a novelty claim.
13. Selective / seed-cherry-picked results: the headline number is the best
    single run or a favorable subset of benchmarks, not the seed distribution
    over the full evaluation set; or a hyper-parameter was tuned on the
    reported test set (eval-set overfitting) (R3,
    `research_integrity_protocol.md`).
14. The described method diverges from the released artifact, or a
    load-bearing detail needed to reproduce the result is omitted from the
    paper (claim-vs-artifact / reproducibility) (R3).

**Gap pre-review.** The same 14 anchors are run by Reviewer #2 against a gap card v3
and its closing experiment before Gate 1 (`gap_deep_dive_protocol.md` A4), so a
narrowing is found before the experiments rather than after. Cite the paper you would
raise and the anchor that fails; a gap whose core survives passes.

The research standard check (`research_standard_check.md`: twelve rows scored
0 to 2, a zero in a core row binding) runs at Gate 1 and before drafting. It is
a coverage check, not a verdict. A formal venue simulation always uses the
target venue's exact decision vocabulary (`major_revision_playbook.md` §1).
