# Day-0 Stop-Loss Gate (Custom — Security Track)

> Five checks every new topic passes before any engineering starts. They take
> about two hours and are meant to kill a topic in hours, not after days of
> experiments. Run them when a topic is first proposed: before S0, and again
> at every pivot (iron rule 9 of `research_loop_protocol.md`). The gate does
> not replace S0, the gap deep-dive, the topic verification gate or Gate 1; it
> is the cheapest filter in front of them.

## Why this gate exists

In December 2026 one project spent five days on four successive lines with
strict engineering discipline: pre-registrations, thousands of hashed
artifacts, real container stacks, source builds and a patch to a production
tool (audit 2026-12-20). None became a Big-4 contribution. Each line was
closed by a check that fits into the first two hours: a public defect already
in the tool's issue tracker, a related result published days earlier, a
behaviour that was the product's documented semantics with a defense built
from known mechanisms, and an architectural limit drawn in a decades-old paper
that the project had summarized from its abstract. The engineering was sound;
the order was inverted. Code came first, the primary sources and the
first-principles question came last.

| Lesson | Check |
|---|---|
| The question "can this be solved at all in this architecture?" closed a line in a minute, on day 5 | D1 Architecture first |
| A classic was summarized from its abstract; a public bug report was found after the runs | D2 Primary sources, kill it first |
| Phenomenon and breadth gates all said GO and hid the missing novelty | D3 Novelty sentence before phenomenon and breadth |
| Four pivots in a row, each to a by-product of the last debugging session | D4 No artifact-chasing pivots |
| The claims audit that exposed every overreach ran on day 5 | D5 One-page pre-mortem with an adversarial check |

## When it runs

- **Every new topic**: a new project, a candidate from `find-research-topic` or
  `novelty-engine` that is about to get a probe, and **every pivot inside a
  running project** (a new research question, a new phenomenon, a new
  mechanism, a by-product proposed as a topic). An earlier PASS never carries
  over to a pivot: the pivot gets its own card.
- **Before any engineering.** Engineering is any experiment script, container
  image or compose stack, source build or patch, dataset download beyond what
  reading needs, testbed or VM setup, or GPU job. Before PASS, only reading,
  searching and writing the card are allowed. The feasibility probe of the gap
  deep-dive (A2.5 test 3) is engineering and runs only after PASS.
- A PASS is necessary, not sufficient: method implementation still waits for
  Gate 1 (`gates_and_registers.md`).

## The five checks

### D1 Architecture first (about 15 minutes)

Write down the architecture the problem lives in: where the defender or
monitor sits, what it can observe and enforce, and what the attacker controls.
Then ask whether this problem class, in this architecture, has a known
impossibility, an inherent trade-off or an accepted architectural answer. Name
it with its primary source. Example of the kind: a passive monitor off the
traffic path cannot resolve every ambiguity about what the end host accepts;
the accepted answers are inline normalization, target-based reassembly with a
map of the hosts, or enforcement on the host.

- **KILL** when the problem is unsolvable in this architecture by a known
  result, or an accepted architectural answer exists, and the topic's claim
  reduces to "current products or versions still show it". The accepted answer
  must itself be specified and evaluated or deployed (a standard, a shipped
  product, or a paper that evaluates it at the depth D2 asks); an answer that
  exists only as a proposal or a position narrows the topic, it does not kill
  it.
- **PASS** when no such result is found after D2's reading, or the card states
  in one sentence a new reason the known answer fails or cannot be deployed, or
  a new mechanism. That sentence is a novelty claim and goes through D2 and D3.

### D2 Primary sources, kill it first (30–60 minutes)

Open and read the full text, at the relevant sections and figures, of the
3–5 closest works: at least one classic of the problem found with no year
filter (the ancestor query of S1) and the closest work of the last two years.
For any software the topic targets, also read its official documentation, its
public issue tracker and its advisories for the behaviour in question. The aim
is to find the source that kills the topic's novelty, not one that confirms it.

For each source, record the identifier, the sections and figures read, what it
delivers, and the overlap verdict (KEEP / SHARPEN / NARROW / DROP, overlap card
of `paper_dissection_protocol.md`). Abstracts, a citing paper's summary, a
search tool's verdict and model memory do not count (iron rule 7; principle 2
of `gates_and_registers.md`).

- **KILL** when a source read in full delivers the core at comparable depth:
  the same problem, a threat model at least as strong, the same core mechanism,
  an evaluation as deep, and results that hold up on reading (an overlap-card
  DROP, with the passage cited for each). A flaw found in the reading that
  reverses the source's conclusion (leakage, results built into the test cases,
  an attacker that never reaches the mechanism) means it has not delivered; the
  flaw is recorded as a possible break-and-harden lead
  (`big4_operating_model.md` §2).
- **KILL** also when the topic's core claim is a behaviour that is a known
  public defect (an issue, an advisory, a changelog entry) or documented
  product semantics. A report of one instance does not kill a claim about a
  root cause or a mechanism beyond it.
- A source that touches, names or partly treats the idea narrows or sharpens
  the topic; it does not kill it.

### D3 Novelty sentence before any phenomenon or breadth gate

Write one sentence: what the closest work read in D2 does not deliver and this
topic does, as an increment in mechanism or method. A measurement paper chosen
as such (`big4_operating_model.md` §2) writes it as a finding about a real
population that changes a security conclusion and that no prior study
delivers. Check the sentence against those full texts, line by line.

- These are not increments: "the phenomenon is widespread", "N of M products
  fail", "the effect is large", "nobody measured the current versions". In a
  mechanism or method topic, a measurement, a replication or a benchmark only
  supports the contribution; it is never the contribution. Falling back to one
  after the idea failed does not make it a measurement paper.
- A combination of known mechanisms counts only when the combination changes a
  security outcome that no part gives alone (the conjunction test of
  `gap_deep_dive_protocol.md` A2.5).
- Exception, break-and-harden papers (`big4_operating_model.md` §2; PI,
  2026-12-22): the hardening may compose known mechanisms, conjunctions
  included. The sentence names the guarantee the break overturns across the
  defense class, with its root cause, and the hardening that restores it; the
  ablation must show that removing any component reopens part of the break. D1
  and D2 still apply: a break that only re-shows a documented limit, or a
  hardening that is the accepted architectural answer to it, is killed there.
- Phenomenon gates (does it reproduce), breadth gates (how many products, rules,
  datasets) and effect sizes are supporting validation. A pre-registration that
  holds only phenomenon or breadth gates is incomplete: it needs this sentence
  as its first gate, with its own kill criterion, and no phenomenon or breadth
  run starts before the sentence passes.
- **KILL** when the sentence cannot be written, or D2's sources deliver it.

### D4 No artifact-chasing pivots

When a project's main hypothesis is refuted or a line is closed:

1. **Close the line properly.** Find the root cause of the refutation (iron
   rule 6) and record it: the claim goes to REFUTED in `claims.md`, the line to
   `abandoned.md`.
2. **Archive the by-products as what they are.** A tool bug, a label error or
   a misconfiguration found while debugging becomes a bug report, an erratum or
   a short note, listed under by-products in `abandoned.md`. Nothing is sent
   outside the lab without the PI.
3. **Stop experiment coding.**
4. **Cold start.** The next topic comes from the debate map and the gap
   registry (`find-research-topic`) and from the lab's own advantage (cause (b)
   of A2.5), not from the last debugging session. A by-product may enter only as
   a LEAD whose card answers "would we have picked this from the gap map?", and
   it passes D1–D5 from scratch. The PI decides in `decisions.md`.

Iron rule 6 still holds for the refuted hypothesis: dig until its root cause is
known. It does not license promoting what the digging turned up into the next
topic.

- **KILL** a pivot whose only origin is a debugging artifact and whose card has
  no answer to the gap-map question.

### D5 One-page pre-mortem and an adversarial check (about 30 minutes plus a fresh session)

Write the Day-0 card below, one page: the core claim in one sentence, the
threat model, the D1 verdict with its source, the D2 prior-art lines, the D3
sentence and the reviewer's most likely kill shot. Then a fresh session that
has not seen the producer's reasoning, given only the card and the sources it
names, plays the harshest Big-4 reviewer (`security_reviewer_personas.md`, the
14 rejection anchors) and tries to kill the topic with a retrieved source or an
architectural argument. Use a different model family when one is available.
Its verdict and the anchors it raised go on the card.

- **KILL** when the reviewer produces a retrieved source that delivers the
  core at comparable depth (D2), an architectural argument D1 missed, or shows
  that the D3 sentence is documented semantics or a combination of known
  mechanisms that is already published or fails the conjunction test where D3
  applies it, and
  the producer's perusal of that source confirms it (iron rule 7). Objections
  without such evidence go on the card as risks; they do not kill.

## Verdict

- **PASS**: all five checks pass and the adversarial check could not kill the
  topic. Engineering may start where the loop allows it (the A2.5 feasibility
  probe; implementation after Gate 1). S0 and the gap deep-dive build on the
  card instead of starting over.
- **KILL**: every KILL, whichever check fired, is checked before it stands. A
  fresh session given only the card and the killing source or argument
  confirms that the evidence meets the bar of that check (D1: an evaluated or
  deployed answer that covers the claim; D2: delivery at comparable depth,
  results included; D3: the sentence cannot be written, or a source read in
  full delivers it; D4: no answer to the gap-map question), in a different
  model family when one is available; the D5 session can be this check. On an
  active project the PI confirms too. Until then the verdict is KILL-PENDING
  and no engineering starts. A confirmed KILL goes to `abandoned.md` with the
  source or argument that killed it, the check that fired, the kill check and
  the time spent, then the cold start of D4. A KILL after two hours is the gate
  working; an overturned KILL sends the topic back to the check that fired.
- Only the PI overrides a confirmed KILL, by a decision in `decisions.md` in
  their own words that names the risk accepted.
- A changed core claim is a new topic and needs a new card.

## Day-0 card (`day0_card.md` at the project root; one section per topic)

```
## Day-0 card: <topic>, <date>
origin: new topic | pivot from <line> | by-product of <line> — would we have picked it from the gap map? <answer>
architecture: <where the defender or monitor sits; what it observes and enforces; what the attacker controls>
D1 known limit or answer: <impossibility / trade-off / accepted architecture, with primary source> | new reason or mechanism: <one sentence, or none> | PASS / KILL
D2 sources read in full (3–5): <id — sections and figures read — what it delivers — KEEP / SHARPEN / NARROW / DROP>
   software checked: <docs, issue tracker, advisories, with the queries and date>
D3 increment: <one sentence: what the closest work does not deliver and this topic does> | PASS / KILL
D4 for a pivot: <root cause of the closed line; where the by-products are archived>
core claim: <one sentence>
threat model: <attacker goal; capability; what the attacker cannot do; defender position>
likely kill shot: <the reviewer's first objection>
D5 adversarial check: <session or model, date, what it was given, verdict, anchors raised, killing source if any>
kill check (every KILL): <session or model, date, what it was given, confirmed / overturned, why>
verdict: PASS / KILL-PENDING / KILL | time spent: <hours> | PI decision: <decisions.md entry>
```
