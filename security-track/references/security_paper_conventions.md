# Systems-Security Paper Writing Conventions (Custom — Security Track)

> Custom overlay for ARS, `dev` branch only. How Big-4 security papers are
> written, where that differs from the ML/journal conventions the stock ARS
> skills assume. Calibrated for CPS / IoT / AI-security research.

## Canonical structure (attack or defense paper)

1. **Abstract** — problem, gap, approach, headline result with numbers, impact
   (e.g., "affects N devices / M vendors", "CVE-XXXX assigned"). It states the
   **main claim in one sentence a reviewer could dispute**, and so does the
   introduction; the sentence matches an entry in `claims.md`. A topic ("the
   security of X") is not a claim.
2. **Introduction** — motivation → limitation of prior work → insight →
   explicit contribution list (3–5 bullets, each falsifiable). End with an
   artifact-availability sentence when open-sourcing. A teaser or overview
   figure sits on page 1 or 2, so a reviewer grasps the setup before the
   threat model.
3. **Background** — only what a general security reviewer needs; assume no
   domain expertise in your specific CPS/IoT stack.
4. **Threat Model** (own section, non-negotiable) — see below.
5. **Design / Attack methodology** — system overview figure early; design
   goals as named properties (G1, G2, ...). Name the technical challenges
   (C1, C2, ...) and the design element that answers each; a design that
   reads as a straightforward pipeline is reviewed as incremental.
6. **Implementation** — LoC, languages, hardware/testbed inventory; enough
   detail for artifact evaluation.
7. **Security analysis** — what the approach does and does not protect
   against and the attack surface that remains (defense), or the conditions
   that make the attack or finding possible and when it fails (attack,
   measurement). It may be a subsection of Design or Evaluation when pages
   are short, but the argument must be there.
8. **Evaluation** — research questions (RQ1..RQn) mapped to experiments.
9. **Discussion** — limitations, generalizability, countermeasures (for
   attacks), deployment cost (for defenses).
10. **Related Work** — grouped thematically; positioning table if crowded field.
11. **Ethics Considerations** — security-track writing default: always
    include this section, regardless of venue-level mandate. Venue fact
    (do not misreport a CFP): USENIX '25/'26 mandatory, '27 strongly
    encouraged; S&P/CCS/NDSS expect it for ethically-fraught work. See
    `big4_venue_profiles.md` for the per-edition CFP status.
12. **Conclusion** — short; answers the research question and states what the
    evidence supports; no new claims.
13. **Open Science / artifact appendix** — the materials needed to evaluate
    the core claims, how reviewers reach them, and the reason for anything
    that cannot be shared. Required by USENIX Security '27 and CCS 2026;
    write it for every venue (`big4_venue_profiles.md`).

An **AI-use disclosure** goes where the target edition says (a form field, an
Acknowledgements line or a named section; `big4_venue_profiles.md`, row "AI
use"). It states what the tools were used for and is checked in Phase-0.

## Threat model section

The single biggest structural difference from ML papers. It must state:

- **Adversary capabilities and position** — network access? physical access?
  co-located app? compromised sensor? Be exhaustive and explicit.
- **Adversary knowledge** — white/gray/black-box, and *why that level is
  realistic for the deployment scenario* (AI-sec papers die here: a
  white-box assumption needs deployment justification).
- **Out of scope** — state it explicitly; reviewers respect declared
  boundaries and punish silent ones.
- **Trust assumptions** — trusted components, TCB size.

CPS/IoT specifics: physical-access and supply-chain assumptions must be
stated; "attacker on the same LAN" needs justification post-segmentation-era.
AI-sec specifics: specify the attack surface (training data, model weights,
query API, physical sensor channel) and the adaptive-adversary setting.

Full 11-field template + the three stress tests (custom-fit / weaker-attacker
/ stronger-attacker) + the "so what property was violated" test:
`threat_model_workbench.md`.

## Introduction argument structure (P1–P7)

Security-venue introductions follow an argument order, not a fixed sentence
pattern. Draft yours as seven moves (not every paper is exactly seven):

P1 Context · P2 Security Problem · P3 Existing Gap · P4 Key Insight ·
P5 Approach · P6 Results (headline numbers) · P7 Contributions.

After each paragraph, check: *why does the next paragraph logically follow?*
If a reader could not predict the next move, the argument has a gap. Avoid
the weak-motivation anti-pattern ("AI is widely used… however AI has
security problems… we propose X") — see `security_framing_protocol.md`.

## Evaluation norms (what reviewers check)

- **CPS:** real testbed or hardware-in-the-loop strongly preferred; pure
  simulation needs a fidelity argument. Safety implications quantified
  (e.g., physical consequence of the attack, not just packet-level success).
- **IoT:** device diversity (N devices, M vendors) determines perceived
  generality; lab-only single-device studies read as case studies.
  Large-scale measurement needs an ethics-reviewed scanning methodology.
- **AI security:** adaptive attacks are the bar (attacker aware of the
  defense) — static-baseline-only evaluations are a standard rejection
  reason. Compare against published attack implementations, report compute,
  release code.
- End-to-end PoC beats component-level metrics. "We demonstrate the full
  attack on a real X" is worth more than any table.
- **Evidence setting, stated per result.** Every result says whether it
  comes from offline data, simulation or emulation, hardware-in-the-loop or a
  physical system, and the text says what that setting lets the reader
  conclude and what it does not. A table that mixes settings marks each row.
- **"Not evaluated" is not "evaluated and unsuccessful".** The paper keeps
  the two apart: a condition, target or attacker level that was never run is
  reported as not evaluated; one that was run and failed is reported as a
  failure, with the ledger entry behind it.

## Ethics and responsible disclosure

- Offensive results: document vendor coordination — who was notified, when,
  response, CVE IDs, agreed embargo. A "we disclosed to all affected
  vendors on DATE; CVE-XXXX was assigned" paragraph is standard.
- Measurement studies: IRB status (or why exempt), opt-out honoring,
  data minimization, no interaction with production systems beyond need.
- Human subjects (user studies on IoT devices etc.): IRB approval stated.
- USENIX: dedicated "Ethics Considerations" + "Open Science" compliance
  sections are mandatory checklist items, drafted at outline time.

## Style deltas vs. the stock ARS (ML/journal) assumptions

| Dimension | Stock ARS default | Security Big-4 |
|---|---|---|
| Citation format | APA 7.0 prose citations | Numeric `[12]`, IEEE/ACM style |
| Layout | Journal / single column | Two-column conference LaTeX |
| Abstract | ~250w structured | ~200w, impact-led, unstructured |
| Named-section contract | IMRaD | Intro/Threat Model/Design/Eval/Discussion |
| Review target | Journal R&R letters | Rebuttal + major-revision criteria list |
| Anonymity | Often single-blind | Strict double-blind incl. artifacts |
| Word-count gates | Journal word limits | Hard page limits (12–13pp excl. refs) |

## Tables and figures (must fit the column — two-column LaTeX)

Overflow past the column/page edge is the most common formatting defect in
two-column conference PDFs. When generating or formatting a paper, size every
table and figure to the layout — never a hardcoded `cm`/`pt` width:

- **Figures:** `\includegraphics[width=\columnwidth,keepaspectratio]{...}`. A
  figure too wide for one column goes in `figure*` at `width=\textwidth`
  (spans both columns) — never scaled past the column with a fixed size.
- **Tables:** wrap a wide table to `\columnwidth` — `\resizebox{\columnwidth}{!}{ … }`,
  or `\begin{adjustbox}{max width=\columnwidth}` (does not upscale small tables),
  or `tabularx` with an `X` column. Too wide for one column → `table*` with
  `\resizebox{\textwidth}{!}{ … }`.
- **Compress before scaling** (keeps fonts legible): `booktabs` (drop vertical
  rules), `\small`/`\footnotesize`, `\setlength{\tabcolsep}{4pt}`,
  `\renewcommand{\arraystretch}{0.95}`, `p{width}`/`X` columns to wrap text.
- **Self-check after compile:** `grep -n "Overfull" main.log` — any
  "… too wide" is an overflow to fix; a temporary `\setlength{\overfullrule}{3pt}`
  paints black bars at overflow points in the PDF. A generated paper is not
  done while any table/figure overflows the column.

Rule of thumb: table/figure widths use only `\columnwidth` (single column) or
`\textwidth` (`*` float, both columns) — no absolute `cm`/`pt`.

**Skim test (before submission):** read only the abstract, figures, tables and
captions. They must carry the whole argument: problem, insight, headline
result. Each caption states the takeaway, not only what is plotted.

## Anonymization checklist (double-blind)

- Own prior work cited in third person ("Doe et al. [3]" not "our prior work").
- Artifact links anonymized (anonymous.4open.science or AE-provided channel).
- Acknowledgments, grant numbers, IRB institution names stripped.
- Vendor-disclosure narrative phrased without identifying the authors' org.
- PDF metadata scrubbed.
