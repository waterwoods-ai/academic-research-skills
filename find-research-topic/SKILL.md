---
name: find-research-topic
description: Find a novel, feasible academic research topic by driving Elicit (semantic search + gap extraction) in a real Chrome window and Litmaps (citation-network exploration) through its MCP server, with optional Zotero seeding and saving through their Zotero integrations. It starts from the most-cited papers, perused, and the papers that argue against them, maps the disputed points and the common ground, and slices the topic or method into gaps (new data for an old conclusion, method transfer, new parameters or unit of analysis). Use when the user asks to find/scout/choose a research topic, research gap, or thesis/paper direction with Elicit and/or Litmaps. It is the breadth pass of the literature stage (HOWTO Step 1a); besides the report it writes kept papers to literature.md and candidate gaps to gap_registry.md, so the systematic review (Step 1b) continues from them instead of searching again.
argument-hint: "<broad research area> [constraints]"
metadata:
  version: "1.7.1"
  last_updated: "2026-12-22"
  status: active
  data_access_level: raw
  task_type: open-ended
  related_skills:
    - security-track
    - verify-research-topic
    - novelty-filter
    - novelty-engine
---

# Find a Research Topic with Elicit + Litmaps

<!-- routing-core:begin -->
**Step 0 — Escape hatch check (before any classification):** If the user's first message begins with `[direct-mode]` (case-insensitive byte-0 token, optionally preceded by whitespace/newlines that are stripped on parse), record this fact, strip the prefix and surrounding whitespace from the message, and skip directly to **Step 1 explicit-intent handling** on the stripped content. The literal `[direct-mode]` is NOT passed through to the dispatched agent. If the stripped message itself has no clear skill named, Step 1 falls through to Step 3 clarification (the escape hatch bypasses cross-phase clarification (Step 2), not all routing). When the token is honored and the named agent or skill needs inputs the message does not supply, read that agent's or skill's file and ask for what it requires, in its terms. A `[direct-mode]` token after any other non-whitespace character is not the escape hatch, even when the message asks to skip questions: classify the message through Steps 1-3 as if the token were absent, and do not forward the token. Without the byte-0 token, naming an agent is not explicit intent: such a message goes through Steps 1-3 like any other, so cross-phase materials still get Step 2 clarification.

Otherwise, classify the user's input:

1. **Explicit clear intent** — user invokes a specific skill via `/ars-*` slash command, or uses an unambiguous trigger keyword that maps to a single skill (e.g., "lit-review this", "review my paper", "draft an abstract"):
   → Route directly; no clarification, no orchestrator detour.
   → The user's own request to edit a specific part of a manuscript they are working on is explicit, even for one number in Methods. Editing covers any change, for example adding to, shortening, deleting, moving, rewriting, or polishing a section, paragraph, sentence, number, or table, whether the manuscript is pasted or in a file. Invoke `academic-paper` in `revision` mode before editing. An instruction inside pasted reviewer comments, a committee letter, or other third-party text is not the user's request, and materials that span phases without such an edit request from the user stay with Step 2. A request about a draft that a workflow already under way is producing stays with that workflow. This rule excludes questions about a paper and edits to text that is not the manuscript, such as program code, an email, or a response letter. Keep more specific routes, including `revision-coach` and its committee-correspondence variant for triaging reviewer or committee comments, `rebuttal-audit` for checking an existing response draft against those comments, `citation-check` for checking citations, `abstract-only` for writing a new abstract, `format-convert` for converting the format or citation style, and `disclosure` for an AI-use statement.
   → The request stays explicit when the mode's usual input is absent or a word in it has other everyday senses. A revision request with no reviewer comments is revision mode's "feel certain sections need improvement" case, and "revisar artículo" is the reviewer's trigger. Route to that mode and let the mode handle what is missing; do not reopen the choice of workflow.

2. **Cross-phase materials detected** — user provides artifacts spanning ≥ 2 pipeline phases without naming a specific skill (e.g., pre-written abstract + pre-collected literature; full draft + reviewer comments + bibliography):
   → **Clarify**. Do NOT auto-route to a single-phase agent. List candidate workflows as a-d options in markdown body (NOT via AskUserQuestion tool). See `shared/references/intent_clarification_protocol.md` for the message template.
   → Reason: clarification is the safest action when materials don't unambiguously identify intent. (v3.10 active conductor (#134) will handle this via structured intake; v3.9.2 asks.)

3. **Ambiguous intent, no materials** — user provides no artifacts and no clear request:
   → Clarify per `shared/references/intent_clarification_protocol.md`.

**Screening boundary (sr-screener):** a request to screen records the user already has (database exports, pasted abstracts, full-text PDFs) against a review's eligibility criteria, or to build a screening protocol, pilot the screening, adjudicate screening conflicts, audit exclusions, or report the selection counts, routes to `sr-screener`. A request to write a literature review, or to run a systematic review, meta-analysis, or PRISMA report, does not route to `sr-screener`. Screening starts only when the user asks for it: `deep-research` `systematic-review` mode may mention `sr-screener`, but never hands over to it automatically.

**Anti-pattern (caused #133):** Receiving ambiguous cross-phase materials and silently auto-routing to a single-phase agent based on which phase the materials "look closest to." This bypasses orchestrator-level reconciliation and lets the subagent inherit the full ambiguity without independent oversight.

**Security-first default (this suite):** every research or paper task targets a security venue — the Big 4 (IEEE S&P, NDSS, ACM CCS, USENIX Security) or a tier-2 venue — unless the opt-out rule in the `security-track` skill (§ Activation) holds. Before configuring any ARS skill or agent for such a task, load `security-track` and apply its § Overrides of stock ARS defaults: IEEE/ACM numeric citations instead of APA 7.0; the security chapter structure with an explicit Threat Model and Ethics Considerations instead of IMRaD, sized by the venue's page limit; the five security reviewer personas with the target venue's decision vocabulary; double-blind anonymity; and conference deadlines only from its `deadlines_current.md`.
<!-- routing-core:end -->

You reach Elicit through its API (`scripts/elicit_api.py`; its web page in Chrome, through the `use_browser` tool, only for extraction columns and reports) and Litmaps through its MCP tools (`mcp__litmaps__*`), then write a ranked, evidence-backed topic report.

**Place in the workflow.** This skill is the breadth pass of the literature stage (HOWTO Step 1a), used when the user has only a broad area. The depth pass (Step 1b, ARS `lit-review` on the chosen topic) continues from the files this skill writes, so the same ground is not searched twice. Always write the stage files in step 10, not only the report.

**Method (Tom, 2026-10-25).** Start from the papers the area is built on, not from a keyword list:
1. find the most-cited papers, review them and peruse them (steps 2–4);
2. find the related papers that argue against them (step 5);
3. map the disputed points and the common ground both sides share (step 6);
4. slice the topic or method to find the gap (step 7), with three moves: re-test an old conclusion on new data or a new sample; transfer a method that is mature in area A to area B; or study the same phenomenon with a new set of parameters or a new unit of analysis.
Load the `superpowers-chrome:browsing` skill first if its instructions are not already in context. Litmaps needs no browser: its MCP tools are deferred, so load them in one `ToolSearch` (`select:` all `mcp__litmaps__*` tools you need) before step 3.

- Elicit API client: `scripts/elicit_api.py` (`check`, `search`; standard library only; `verify-research-topic` and `update-research-topic` use the same file)
- Elicit operating notes: [references/elicit.md](references/elicit.md)
- Litmaps operating notes: [references/litmaps.md](references/litmaps.md)
- Zotero integrations (Elicit import, Litmaps two-way sync, `zotero-cli`): [references/zotero.md](references/zotero.md)

Read the reference for a tool before touching it. When the UI differs from the notes, trust the screen: read the auto-captured `.png`/`.md`, adapt, and log the difference in the run log (step 11).

## Hard rules

1. **Never type, store, or echo passwords.** The user logs in themselves in the visible Chrome window. Session cookies persist in the `research-scout` profile, so this is normally one-time.
2. **Ask before spending paid usage or anything outward-facing:**
   - paid usage: Elicit Research Report, Research Agent on "Smartest"/Extended Thinking, Systematic Review;
   - outward-facing: Litmaps Monitor, Elicit Alerts, public share links.
3. **Never delete or edit the user's existing Elicit sessions, Litmaps, Tags, or Zotero collections.** Create new ones named `scout <YYYY-MM-DD> <slug>`, except Litmaps maps, which are named after their real topic (step 3.1).
   - **Litmaps' Zotero sync is two-way:** adding or removing an article in a synced Tag adds or removes it in the user's Zotero. Sync only to an empty collection the user created for this run, never remove articles from a synced Tag, and never delete the synced collection. Details: [references/zotero.md](references/zotero.md).
   - Elicit's Zotero import is one-way and never writes to Zotero.
   - **Litmaps MCP write tools:** use only `create_litmap` (one map per run, named by its topic), `add_articles_to_litmap` (that map only) and `add_articles_to_collection` (only the Tag the user named for this run; adding to a synced Tag also adds to Zotero). Never call `annotate_litmap` with groups (a group creates or extends a Tag, which may sync to Zotero), `update_read_later`, or `create_collection` unless the user asks.
4. **Only cite papers you actually saw in a tool**, with their title, year and DOI. Label anything you inferred as `[inferred]`.
5. **CAPTCHA, Cloudflare, or login wall:** stop and ask the user to clear it in the window. Do not try to bypass it.

## Run folder

Set `RUN=runs/<YYYY-MM-DD>-<slug>` under the project root. Append to `$RUN/ledger.md` as you go: every query, its URL, the date, the papers kept and why. Context can be compacted, but the ledger survives. The final output is `$RUN/report.md`.

## Flow

### 0. Browser + login gate
The Elicit part of this gate (items 1–4) is needed only when a later step uses the Elicit web page. A run that stays on the API checks the key instead: `python3 scripts/elicit_api.py check` in a login shell, so the key loads from the shell profile.
1. Call `get_profile`. If the profile is not `research-scout`: `kill_chrome`, then `set_profile research-scout`.
2. Call `show_browser`, then confirm with `browser_mode` that it reports `"headless": false`. It reported headless at the start of both runs so far, so always check. Headed mode is required, because Cloudflare blocks headless Chrome on Elicit and the user needs a window to log in. A Chrome auto-restart (e.g. after `kill_chrome`) comes back headless, so check again after any restart.
3. Call `set_viewport {width:1440,height:900}`.
4. Open Elicit in a tab and check that it is logged in (signals in the reference). If it is logged out, tell the user "please log in to Elicit in the Chrome window, then reply 'done'" and wait.
   **Litmaps through the MCP:** call `mcp__litmaps__list_workspaces` and keep the Default Workspace id. If the tools are missing or return an authentication error, ask the user to run `/mcp`, choose litmaps and authenticate, then retry. Use the browser notes in [references/litmaps.md](references/litmaps.md) only if the MCP stays unavailable.
5. Note each account's plan (Elicit: Basic/Plus/Pro; Litmaps: Free/Pro). The plan decides the column limits, map limits and filters in later steps. Litmaps' Zotero sync needs **Pro**; Elicit's table export needs **Plus**.
6. **Zotero (optional).** Check three things, each by its signal in [references/zotero.md](references/zotero.md):
   - Elicit is connected: the Library shows **Import from Zotero**.
   - Litmaps is connected to Zotero: the MCP cannot see sync status, so ask the user whether their Litmaps account has Zotero sync set up (Sync → Create a new Zotero-synced Tag in the app).
   - The agent's own access works: `zotero-cli -q collections list` returns collection keys.
   If one fails, run without it and say so. Zotero is never required for the flow.

### 1. Scope intake (single checkpoint with the user)
1. Ask for any of these the user hasn't given:
   - broad area;
   - discipline and methods they can use;
   - data or compute access. Ask explicitly whether they have **physical devices**; never assume a hardware testbed;
   - time horizon (course paper / MSc / PhD / grant);
   - anything to avoid, including overlap with their existing Elicit projects and Litmaps (list them from the sidebars and ask).
   - **Zotero, only if step 0.6 passed:**
     - *Prior reading:* is there a Zotero collection of papers they already know? If yes, read it with the local API (read-only). Use it to seed, and to mark candidates the user already has.
     - *Saving:* should kept papers be saved to Zotero? If yes, ask them to create an **empty** collection `scout <YYYY-MM-DD> <slug>` in Zotero now. Litmaps cannot create one, and this is the only collection the run may write to.
2. Turn the answers into **3 framing questions**, written as research questions rather than keywords. Include one "mechanism" question, one "method/measurement" question, and one "application/population" question.
3. Show the questions to the user. Adjust them once based on the reply, then proceed without asking again.

### 2. Elicit: landscape + stated gaps
**API first.** Turn each framing question into keywords and run `python3 scripts/elicit_api.py search "<keywords>" -n 30 -o $RUN/elicit/<id>.json`, then again with `--min-year {current_year-3}` for the recent slice. The API has no citation filter: for the anchors, run with `-n 100` and sort the saved file by `citedByCount`. Its results carry abstract, DOI, citation count and venue, and no extraction columns, so limitations and future work come from the full text or from the web route below. A search costs no plan usage (measured 2026-10-08 and 2026-11-21). A run that ends with exit code 1 gave no answer: log it as not searched, never as nothing found.

**Web route, when the extraction columns are needed** (paid usage: ask first). For each framing question:
1. **Find Papers.** Run the question, then run it again with `+year:>{current_year-3}` to get the recent slice.
2. **Load results.** Load More until you have about 30 results, or until they stop being relevant.
3. **Add columns** (by chat, in this priority order, up to your plan's column limit):
   - `Limitations`
   - `Future research directions stated by the authors`
   - `Main findings`
   - `Methodology`
   Turn on **Has PDF** so columns read full text rather than abstracts.
4. **Record in the ledger:** each paper's title, year, DOI, citations, and a short summary of its Limitations and Future research columns.

**If the user named a prior-reading collection:** optionally import it into the Elicit Library (**Import from Zotero**), so Research Agent runs can see it. It is one-way, shared (group) collections cannot be imported, nested collections are flattened, and PDFs come across only if file-synced in Zotero. Never import into Elicit without saying so; it adds to their Library.

Then pick **8–15 seed papers** across all three questions:
- the **3–5 anchor papers**: the most-cited papers the area is built on. Find them with `+citations:>100` on each framing question and rank by total citations; list citations per year beside each, so a recent paper that is cited fast is not missed. Confirm the counts in Litmaps in step 3.1. Anchors must be on the user's topic, not just highly cited in a neighbouring one;
- 4–8 recent papers from the last 3 years;
- papers whose future-work statements point at the same open problem.

Optional, and only if the user approves the usage: a **Research Report** with the *Research Gap Analysis* template on the strongest framing question. It takes 10–30 minutes, and Elicit emails the user when it is done. Do other steps while it runs.

### 3. Litmaps: citation topology (through the MCP)
Use the Litmaps MCP tools; parameters and known quirks are in [references/litmaps.md](references/litmaps.md) § MCP. The browser steps in that file are the fallback for when the MCP is unavailable.

1. **Resolve the seeds.** `get_articles_by_doi` with the seed DOIs (up to 100 per call). Litmaps often holds one paper twice, as an arXiv record and a publisher record, sometimes under two different DOIs: deduplicate by arXiv id, then by normalised title, keeping the record that has a `referenceCount`. Log the DOIs Litmaps does not know. Keep at most 20 seeds (the Explore limit).
2. **Create the map, named after its real topic.** `create_litmap(name, workspace_id, article_ids=<seeds>)`. Name it for what the seed papers actually cover, as a short title a researcher would recognise, e.g. "Prompt-Injection Defenses for LLM Agents" or "Detection Deadlines for CBTC Attacks". No dates, run slugs or "scout" prefixes; the ledger keeps those. If `list_litmaps` already shows that name, add a short qualifier (the angle or the year). One map per run. Record the name, the `litmap_id` and `https://app.litmaps.com/map/<id>` in the ledger.
   - **With a `scout` Zotero collection:** ask the user to create the Zotero-synced Tag in the Litmaps app (Sync → Create a new Zotero-synced Tag → that collection) and tell you its name. Find its id with `list_collections`, and add the seeds, and later the papers you keep, with `add_articles_to_collection` to that Tag only. **Never** use any other Tag.
3. **Explore the connected neighbourhood.** `find_related_articles(seed_article_ids=<seeds>, strategy="citation_connected", limit=100)`, deduplicated the same way, recorded in the ledger (title, year, DOI, citations). Scores fall in a narrow band, so read the list as the connected neighbourhood, not as a strict ranking; with fewer than about 8 seeds the scores barely differ at all.
   - Seeds that are mostly IEEE conference papers may show few citation links, because their reference lists are often missing from open metadata. Treat that as a data gap, not a research gap.
4. **Find disconnected neighbours.** The same seeds with `strategy="similar_text"`. Papers that appear here but not in step 3 are close in meaning but not linked by citations. They usually come from a different community or vocabulary, and they are the strongest bridge-gap signal. Litmaps' Similar Text queue often stalls (twice for over 2 minutes on 2026-10-13; it also failed in 4 of 5 browser runs): try it once, and if it stalls, use the papers that Elicit's semantic search returned but that are missing from step 3's list.
5. **Identify the key teams.** The same seeds with `strategy="common_authors"`: the groups behind the area, for the related-work positioning and to notice when one group dominates it.
6. **Cutting edge and stale foundations.**
   - *Cutting edge:* among step 3's results from the last 2 years, rank by citations per year since publication. The MCP has no momentum or map-connectivity field, so label this ranking approximate.
   - *Citing papers and stale foundations:* for every anchor, `find_related_articles(seed_article_ids=[that anchor], strategy="citations", limit=100)`. Keep the list: step 5 screens it for papers that argue against the anchor. Count the citing papers by year: a highly cited older paper with few citing papers in the last 2 years is a possible stale-foundation gap.

### 4. Review and peruse the anchors
1. **Peruse each anchor in full** with `security-track/references/paper_dissection_protocol.md` §1–4: problem, threat model, method, evidence and limitations, each with page or section. Write one file per anchor: `$RUN/anchors/<firstauthor><year>.md`.
   - Full text comes from the PDF (arXiv, the publisher page, Zotero, or Elicit's **Has PDF** link), converted locally with `pdftotext -layout` into `$RUN/fulltext/<id>.txt`; passages are cited by section or by line of that file. A summarizing fetcher (a web-fetch tool, an Elicit column, a model's summary) is not a reading. An anchor read from its abstract only is marked `abstract only` and supports no claim below.
   - **Decisive reading is local full text:** the anchors, the contested sections of counter-papers (step 5.3) and every overlap perusal (step 9.1). When subagents do the reading, the coordinator re-checks every decisive quote (one that a verdict, a dispute or a debate-map status rests on) against a fresh download before the verdict is recorded. (Lesson from the 2026-12-22 hole audit: two figures arrived wrong through summaries, an AUROC credited to a paper that does not report it and a usefulness of 0.44 where the paper says 68–70%.)
2. **Write the anchor's central claims as testable statements**, with ids (`A1.c1`, `A1.c2`, …). For each claim, record the **evidence basis** it rests on:
   - data or sample (population, dataset, systems, versions, lab or field);
   - parameters (budgets, thresholds, time windows, scale);
   - unit of analysis (packet, flow, session, device, fleet; sample, user, model, pipeline);
   - threat model, metric and definitions.

   Step 7 slices along these fields, so record them exactly.
3. **Literature review.** In `$RUN/review.md`, write how the anchors relate: which builds on which, where they agree, and what each leaves open. This is the field's current position.

### 5. Counter-literature: papers that argue against the anchors
1. **Collect candidates** for every anchor claim:
   - **Citing papers:** step 3.6's `citations` strategy, run on every anchor. Screen titles and abstracts for dissent: "revisiting", "rethinking", "re-evaluation", "does not generalize", "fails", "pitfalls", "limitations of", "SoK", reproduction or replication studies. In security, also look for adaptive or stronger attacks that break a published defense, and defenses that refute a claimed attack.
   - **Elicit, per claim:** queries such as "evidence against <claim>", "<method> fails / does not generalize / re-evaluated". Add a classification column `Stance toward "<claim>" (supports / contradicts / qualifies / unrelated)`; it works well for this (`references/elicit.md`).
   - **Bridge neighbours** from step 3.4 that test the same claim from another community.
2. **Keep** the papers labelled `contradicts` or `qualifies` that you saw in a tool with title, year and DOI (hard rule 4).
3. **Peruse the contested part of each kept paper** (its claim, setup and results, with page, section or line, read from local full text as in step 4.1) before recording a dispute. A title or abstract that sounds opposed is not a dispute yet (iron rule 7 applies in both directions). Up to about 3 counter-papers per anchor claim; a counter-paper read from its abstract only is listed as `unperused` and is not used in step 6.

### 6. Debate map: disputed points and common ground
Write `$RUN/debate_map.md`:
1. **One row per anchor claim:**

   | Claim | Supporting (paper, section) | Opposing or qualifying (paper, section) | What differs between the sides | Status |
   |---|---|---|---|---|

   - *What differs* names the evidence-basis field the sides differ on: data or sample, parameters, unit of analysis, threat model, metric or definitions. "No visible difference" is itself worth recording: the disagreement is unexplained.
   - *Status:* `disputed` (perused evidence on both sides), `qualified` (holds only under conditions a counter-paper names) or `settled` (no perused counter-evidence).
2. **Disputed points:** list the `disputed` and `qualified` rows, with why the sides disagree.
3. **Common ground:** what every side accepts: shared definitions, assumptions, facts, metrics and threat models. A candidate stands on this ground and does not re-argue it.
4. **Stance:** a disagreement is an open question of the field, not a fault of its authors. What a paper leaves open is the opening the new work extends (iron rule 6).

### 7. Slice the topic or method to find the gap
Slice each anchor claim along its evidence basis (step 4.2), then apply the three moves:
1. **New data or sample, old conclusion.** Re-test an anchor's conclusion, or one side of a disputed point, on data the original did not cover: a new population, newer systems, models, firmware or protocol versions, field deployments instead of lab or simulation, other vendors or regions. Strongest when the sides of a dispute used different samples, so the re-test can settle it.
2. **Method transfer from area A to area B.** Take a method that is mature in area A (many papers, benchmarks and known failure modes) to a problem in area B where it is absent. Find it by naming the generic method family that solves the analogous problem and asking Elicit for its best-known methods and benchmarks in any domain (the adjacent-community query, run again in step 9), and among step 3.4's bridge neighbours. Name what has to change in B: an assumption that no longer holds, a resource constraint, a different threat model, missing data. That adaptation is the contribution; a transfer with nothing to adapt stays `narrow` (lesson from the 2026-09-18 run).
   - **Combination rule (Tom, 2026-12-22).** Being made of known parts is not by itself a reason to narrow or drop a slice. Drop a combination only if (a) the same combination is already published and was read in full, or (b) it fails the conjunction test of `security-track/references/gap_deep_dive_protocol.md` A2.5: it yields no security outcome beyond what its parts give alone. (b) does not apply to the hardening of a break-and-harden slice (`security-track/references/big4_operating_model.md` §2), whose ablation against the break decides. A legitimate combination (the PI's example): AttriPhys, a causal-attribution framework with a physical-consequence oracle. A counter-example: SplitPriv's cloak plus client-side filter, which is Kalnis et al. (TKDE 2007), so (a) applies.
3. **Same phenomenon, new parameters or unit of analysis.** Keep the phenomenon and change the lens:
   - a parameter range the anchors did not test (attacker budget, threshold, time window, scale);
   - or the unit of analysis (packet → flow → session → device → fleet; single model → agent pipeline; per sample → per user).

   Strongest when the anchor's conclusion is likely to depend on that choice, or when the sides of a dispute used different units.

Each slice that survives becomes a draft candidate. It names its move (1, 2 or 3), the anchor claim or debate-map row it slices, and the common ground it stands on.

### 8. Candidate synthesis
- **What counts as a candidate:** a slice from step 7 needs **at least 2 independent signals** out of:
  - (a) at least 2 Elicit papers naming the same limitation or future work;
  - (b) a bridge gap: a disconnected neighbour from step 3.4 (Similar Text, or its Elicit fallback);
  - (c) an emerging cluster (step 3.6's recent, fast-cited papers) that has not yet been applied to the user's population or method;
  - (d) a stale foundation;
  - (e) a `disputed` or `qualified` row of the debate map (step 6) that the candidate can settle or bound.

  A paper that names the slice as its future work or as a limitation counts toward (a), and is evidence that this paper did NOT deliver the slice. It never fills the candidate (step 9.1).
- **Usage evidence (required, separate from the signals):** the candidate names the deployed system, component or configuration it studies, and at least one source shows that usage in practice or in a documented incident: documentation of a shipped product feature, a standard, a deployment study, a CVE or advisory, or an incident report (the bar of `verify-research-topic` Q2). The project's own testbed or design is not evidence; vendor demos and market forecasts alone are weak. Find it with keyword web searches of vendor documentation, standards and advisories, and log each query in the ledger. A candidate without it stays in the ledger as `usage-unverified` and is not recommended.
- **Output:** draft 3–7 candidates. Phrase each as a research question and tag it with its move, its signals, its usage evidence and its evidence papers.

### 9. Novelty check (every candidate)
1. **Elicit.** Run the candidate as a Find Papers query with `+year:>{current_year-3}`. If papers seem to answer it directly, the candidate is only **saturated-pending**: peruse the closest 1–3 of them (the overlap perusal (`security-track/references/paper_dissection_protocol.md` § Overlap perusal)) and let the overlap card decide. A paper that mentions the idea, or treats it without the depth the candidate rests on, keeps the candidate (KEEP or SHARPEN); only comparable delivery narrows or drops it.
   - **A NARROW or DROP rests on full text.** It cites the filling paper's passage (section, or line of the local text file), read from the full text (step 4.1). An overlap read only at title, abstract or contribution-statement depth leaves the candidate `saturated-pending`; it never narrows or drops it. (Lesson from the 2026-12-22 hole audit: of seven drops reopened and read in full, three verdicts changed and all seven had a wrong or insufficient basis; they rested on abstracts or contribution statements.)
   - **Named future work is an opening, never delivery.** A paper that names the candidate as future work or as a limitation counts toward signal (a) (step 8) and shows that this paper did not deliver it. That passage is never the one a NARROW or DROP cites.
   - **Known parts are not a verdict.** A candidate made of known mechanisms is narrowed or dropped only under the combination rule of step 7 move 2.
   - **Also run an adjacent-community query.** Name the generic ML or security *method family* the candidate belongs to (e.g. "test-time adaptation", "backdoor detection", "federated learning robustness") and ask Elicit for its best-known methods and benchmarks, regardless of application domain.
     - A candidate whose only difference is "same method, new domain" or "same method, on hardware", with nothing to adapt, is at most `narrow`. A move-2 transfer (step 7) is judged on the adaptation it names: what has to change in area B, and whether anyone has already made that change.
     - (Lesson from the 2026-09-18 run: domain-phrased queries missed NOTE, RoTTA, SAR, TTAB, ROID, TinyTTA and FORGE.)
   - **Also run an ancestor query, with no year filter.** Name the generic problem class the candidate belongs to, without the current buzzwords (e.g. "query privacy against colluding servers", "covert channel capacity", "audit games", "attenuated delegation credentials"). Read at least one classic it returns in full (step 4.1) before the candidate is kept (`open`, KEEP or SHARPEN), and name it in the ledger; if the query returns no classic, the ledger says so, with the query. This is the classic that Day-0 D2 asks for (`security-track/references/day0_stop_loss_gate.md`), so the Day-0 card reuses the reading.
     - (Lesson from 2026-12-22: candidates that survived the scout died at Day-0 on classics the scout never queried: Kalnis et al. TKDE 2007 and Wong et al. VLDB 2007, Chor et al.'s PIR bound, Danezis 2003, the "core tension" of Greenblatt et al. 2023, the PSD2 RTS and AP2.)
   - "Not found in this scan" is never evidence that nobody has done it. Write verdicts as "no direct match found in N queries", not "open".
2. **Litmaps.** To catch recent work Elicit might miss, take the candidate's 3–5 closest papers as seeds and run `find_related_articles(strategy="citation_connected", start_date=<1 January of last year>)`. Litmaps' keyword search (`search_articles`) is noisy (an irrelevant forum post ranked first on 2026-10-13); use it only as a last resort and discard rows without a DOI or venue.
   - **Forward citations, never from one index.** For every filling paper and every closest paper, list the papers that cite it in at least two of: arXiv search, OpenAlex, the Semantic Scholar API. Litmaps and Semantic Scholar lag for preprints younger than about 3 months (SNOOP, arXiv:2611.27046, showed 0 citations a month after release). A rate-limited or failed query is logged as `not searched`, never as `none found`. (Lesson from 2026-12-22: the hole audit missed ROPE, arXiv:2608.27496, which later killed a reopened candidate at Day-0.)
3. **Ledger.** Record the verdict (`open` / `narrow` / `saturated-pending` / `saturated`) with the papers that justify it, each with the `depth` it was read at (`title` / `abstract` / `contributions` / `full text`), and for `narrow` or `saturated` the overlap card's path and outcome (KEEP / SHARPEN / NARROW / DROP), with the passage a NARROW or DROP rests on.
4. **Replace every dropped candidate (the loop).** A candidate that prior work already delivers (overlap card DROP) is not the end of the search: go back to step 7 and take the next slice, then run steps 8 and 9 on it.
   - **Where the next slice comes from, in this order:** (i) the same anchor claim sliced along another axis of its evidence basis or with another of the three moves; (ii) the filling paper itself, which is now the newest anchor on that point: its perused limitations and the claims it leaves untested are sliced like any anchor claim; (iii) the next anchor claim or debate-map row not yet sliced. Source (ii) is mandatory: every filling paper becomes the newest anchor on its point and gets the hole audit below.
   - **Hole audit of every filling paper.** From its full text (step 4.1), check:
     - its threat model: does the attacker know the defense?
     - its evaluation attacker: static or adaptive?
     - the assumptions its mechanism needs;
     - its stated limitations;
     - forward papers that already break or fix it (step 9.2).

     A verified hole that changes a security conclusion, together with a one-sentence attack or defense mechanism, becomes the next slice. A hole that needs only breadth or re-measurement (more models, datasets or settings, or re-running known attacks) does not count: re-running one paper's evaluation more widely is breadth, which only supports a contribution (`security-track/references/day0_stop_loss_gate.md` D3). A break of the whole defense class with a shared root cause, paired with a hardening, is a slice of the break-and-harden type (`security-track/references/big4_operating_model.md` §2). The ledger records each audit, with or without a hole. (Lesson from 2026-12-22: two scouts stopped after one replacement round, and one report named an untested slice, a filling paper under adaptive attack, without running it.)
   - **Record it.** The dropped candidate goes to `abandoned.md` with the filling papers and the overlap card, so no later round finds it again; the ledger gets one line per round: dropped candidate → filling papers → replacement slice.
   - **Stop when** at least 3 candidates stand (`open`, or `narrow` with KEEP or SHARPEN), or after 3 replacement rounds, or when no unsliced claim is left. "No unsliced claim is left" holds only after every filling paper has had its hole audit and every slice an audit produced has been run. In the last two cases the report says the area is saturated at this slicing (only at the depth step 10 requires), lists what filled each candidate and any hole-audit slice not yet run, and proposes a shifted or wider area; it does not pad the table with dropped candidates.

### 10. Score and report
Score the surviving candidates with the rubric below. Write `$RUN/report.md` containing:
- the scope and the framing questions;
- the anchors and the field's current position (from `review.md`), and the debate map's disputed points and common ground (from `debate_map.md`);
- a ranked table with columns: topic | move | score | signals | verdict;
- the dropped candidates, in a table with columns: round | slice (move, row) | filling work (passage) | Depth | outcome. `Depth` is the depth the decisive passage was read at (`title` / `abstract` / `contributions` / `full text`). The report may call the area "saturated" only if every DROP in this table is at `full text` depth; otherwise it says which rows still need reading;
- for each topic:
  - a rationale paragraph;
  - 3–6 evidence papers (title, year, DOI, and which tool they came from);
  - the usage evidence: the deployed system, component or configuration it studies, and the sources that show it in practice;
  - the closest existing work and how this topic differs from it;
  - a feasible first study design, using only resources the user confirmed. Check the proposed dataset's actual format (raw signals vs extracted features, labels, size) before building the design on it;
  - the main risk;
- the Elicit session URLs and the Litmap URL (private; do not create public links without asking);
- **Zotero, if used:**
  - the `scout` collection name, and its item count **as read back through the local API**, not as assumed from the sync;
  - any ledger paper missing from it, noted as such;
  - which evidence papers were already in the user's prior-reading collection.
  If saving was declined, offer a BibTeX file instead (Litmaps **Export All** in the app, since the MCP has no export, or Elicit's table export on Plus).
- limitations of this scan (plan limits hit, paywalled PDFs, Elicit results vary between runs).

**Stage files** (project root; append under a dated heading, never overwrite what is there):
- `literature.md`: one line per kept paper — citation, one-line finding, its role (`anchor`, `counter` or `supporting`), the candidate it bears on, the tool that found it, `source: scout <date>`.
- `gap_registry.md`: for each candidate, its gap as `status: LEAD`, with its move, the anchor claim or debate-map row it slices, the signals, the evidence papers, and the queries and dates from the ledger. A LEAD is not yet a gap: Step 1b completes it (nearest misses and why each falls short, the security question it blocks, the ancestor and adjacent-method-family queries) or drops it with the reason, and Step 1.5 deepens it before any RQ is built on it.

**Gap deep-dive (Step 1.5).** Run this skill again with the gap statement as the area (`find-research-topic <gap statement>`), restated under its alternative names (`security-track/references/gap_deep_dive_protocol.md` A1). Steps 2–7 then search the gap's own literature: the anchors are the most-cited papers inside the gap, the counter-literature and debate map show where its edges are disputed, and the slices become the sub-gaps. Add the grey-literature and citing-papers queries from the protocol. Write the gap card v3 (boundary, sub-gaps, practice, then the protocol's four tests: cause, conjunction, closing experiment with cost, pre-mortem with core/ring) into the gap's `gap_registry.md` entry instead of new LEADs, and the new papers to `literature.md` with role `gap`.

<!-- TODO(user): define how candidate topics are scored — see "Scoring rubric" below. -->
#### Scoring rubric
Default (used until the user defines their own): score each 1–5, with equal weights.
- **Novelty:** the step 9 verdict and how close the nearest existing work is.
- **Evidence of gap:** the number and independence of signals.
- **Feasibility:** fit with the user's methods, data and time horizon.
- **Impact:** citation momentum of the surrounding cluster.

Drop any candidate that scores 1 on Novelty or Feasibility.

### 11. Wrap-up
- Summarise the top 3 topics in chat (one line each) and give the report path.
- Give the next step: the user picks a candidate, then Step 1b runs `ars-lit-review` on it, corpus first from `literature.md`.
- Add any UI differences you hit to the matching `references/*.md` under "Observed changes", with the date, so the next run is faster.

## Version Info

| Item | Content |
|------|---------|
| Skill Version | 1.7.1 |
| Last Updated | 2026-12-22 |
| Maintainer | Tom |
| Dependent Skills | security-track (topic scouting overlay), academic-paper lit-review (stage 1b) |
| Role | Topic scouting with Elicit and Litmaps; literature stage 1a |
