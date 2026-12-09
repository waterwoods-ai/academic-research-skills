# Writing and Argument Audit (Custom — Security Track)

> A diagnosis of a manuscript's writing and argument, run on a complete draft
> before the reviewer panel reads it. It asks whether a reader can tell what
> the paper claims, what is new, and why the evidence supports it. It rewrites
> nothing.
> Source: the audit the PI supplied on 2026-12-09, built on Addy Osmani,
> "Good writing, with or without an agent" (X, 2026-12-08; read through a
> Chinese repost of the full text). The article gives general writing advice
> (useful, clear, yours); applying it to a security paper, and the audit's six
> parts, are this track's adaptation.

## What it is, and what it is not

- **Research quality decides whether the paper has something worth
  publishing. Writing decides whether a reviewer can see it.** The audit
  checks the second and must never be used to cover a gap in the first.
- **It is a diagnosis, not a rewrite.** The auditor lists problems and how to
  repair them. The author repairs them.
- **It does not replace** the reviewer panel (`security_reviewer_personas.md`,
  which attacks the science), the Writing Quality Check of `academic-paper`
  (pattern-level checks while drafting; this audit cites its entries), the
  humanizing pass (`security_humanizing_overlay.md`, sentence-level polish
  after this audit's items are closed), or the cold read before the final
  review (`major_revision_playbook.md` §6).

## When, who, on what

- **When:** once a complete draft exists (S8, HOWTO Step 13), after the
  sentence-level citation audit and before the first reviewer round; again
  after a revision that moved sections or changed a claim.
- **Who:** a fresh session that did not write the draft, in a different model
  family when one is available (`gates_and_registers.md`, principle 1).
- **On what:** the manuscript and `claims.md`. Nothing else: no review
  history, no author's explanation of what the paper means.

## The six parts

Work through all six before writing any issue down.

### 1. Usefulness and scientific value

- Who is the reader (a general security reviewer at the target venue), what
  does that reader already know, and what new knowledge does the paper give?
- What is the central claim? Is the paper **claim-driven or topic-driven**? A
  topic names an area ("security of LLM agents in industrial control"); a
  claim is a sentence a reviewer could dispute and an experiment could weaken.
  The main-claim sentence must be in the abstract and the introduction and
  match an entry in `claims.md`.
- Which passages do not serve the research question or the argument?

### 2. Originality and specificity

- Apply the paragraph test to every paragraph: could it appear unchanged in
  another paper on the same topic? If so, what work does it do here (Writing
  Quality Check, "Paragraph That Does No Work for This Paper")?
- Separate the paper's own findings from established knowledge.
- Flag novelty claims with no support, vague statements, background the
  study does not use, and places that need a number or a concrete result.

### 3. Logical integrity

- Between consecutive sentences, paragraphs and sections: is the implied
  relationship stated, and does the evidence support it? Try the connective
  the passage implies; if the link has to be invented, there is none (Writing
  Quality Check, "Unstated Relationship Between Adjacent Statements").
- Missing premises, unsupported inferences, circular reasoning, and reasoning
  that only looks like argument ("not X but Y", lists of three).
- Keep observation, interpretation, correlation, causation and speculation
  apart. Two facts that occur together are not cause and effect.
- Alternative explanations the paper has not addressed.
- The chain must hold from end to end: observation, research question,
  hypothesis, evidence, reasoning, and a conclusion that states the
  conditions under which it holds.

### 4. Clarity and precision

- Sentences more complex than their content, ambiguous terms, a term used in
  two senses, jargon a general security reviewer would not know.
- Promotional language, inflated adjectives, empty rhetorical statements.
- The strength of each statement matches the strength of its evidence
  (`shared/references/claim_strength_ladder.md`). Real uncertainty and
  scientific qualifications stay; reflexive hedges go.

### 5. Narrative and structural coherence

- State the function of every paragraph in a few words. A paragraph with no
  function is an issue.
- Does each paragraph answer a question the previous one raised, or set up
  the next (P1 to P7 in `security_paper_conventions.md`)?
- Does the introduction move from motivation to gap, question, approach and
  contribution without a jump?
- Does the evaluation answer the research questions the paper states, in the
  order it states them?
- Name the problems that sentence-level polishing cannot fix: a section in
  the wrong place, an argument made in the wrong order, a contribution stated
  only at the end.

### 6. Scientific integrity and authorial ownership

- The author's meaning, findings and contributions are preserved.
- The auditor invents no result, citation, mechanism or claim, and does not
  change a threat model, an assumption, an experimental setting or a
  conclusion, in a suggestion or anywhere else.
- Writing problems are kept apart from scientific problems.
- Anything that needs the author's judgment or more evidence is flagged as
  such, not resolved by the auditor.

## Output

Write the result to `ars-review/writing-audit.md` (append each run with its
date and the manuscript's hash or commit):

```
WRITING AND ARGUMENT AUDIT | <paper> | <venue> | <date> | manuscript <hash> | audited by <session or model>
Main claim as the paper states it: <sentence and location, or "not stated">
Claim-driven or topic-driven: <which, and why>

W01 | <section, paragraph or line> | "<original text, shortened>"
    | part: 1 usefulness / 2 originality / 3 logic / 4 clarity / 5 structure / 6 integrity
    | severity: Critical / Major / Minor
    | problem: <what is wrong>
    | strategy: <how to repair it>
    | suggested revision: <only where it changes no claim, number or citation; otherwise "author">
    | class: TEXT / EXPERIMENT / IDEA-LEVEL
...
Overall: usefulness <one line> | clarity <one line> | originality <one line> | logical integrity <one line> | narrative coherence <one line>
Counts: Critical <n> Major <n> Minor <n> | TEXT <n> EXPERIMENT <n> IDEA-LEVEL <n>
```

- **Severity.** Critical: a reader cannot tell what the paper claims, or a
  central inference does not follow. Major: a section's argument is unclear,
  out of order or unsupported. Minor: a local wording or precision problem.
- **Class** is the triage of S7 and S8. TEXT is repaired in writing.
  EXPERIMENT needs evidence: it becomes a planned run, never a paragraph.
  IDEA-LEVEL means the claim itself does not hold as written: it goes back to
  the method or the claim register, never into prose.
- The auditor is critical, not agreeable, and puts scientific precision and
  substance before polished language.

## After the audit

1. The author closes Critical and Major TEXT items by restructuring first:
   order of the argument, what is cut, where the contribution is stated.
   Wording comes last.
2. EXPERIMENT and IDEA-LEVEL items go to the PI before any text changes.
3. The humanizing pass runs only after the TEXT items are closed.
4. No Critical item is open when the reviewer panel starts. The audit is the
   evidence for row 11 of the research standard check.
