# HOWTO — 安全研究分步指南:从选题到投稿

> 只想 5 分钟跑起来?看 [`QuickStart-security.md`](QuickStart-security.md)。本文件是完整参考。
>
> 想要**一步一步被带着走**(而不是照这 19 步自己推进)?说 `Be my security research mentor` 或 `一步一步指导我` —— 触发 `security_mentor_protocol`:有状态、一次一步、苏格拉底式,从选题带到投稿,进度存 `paper_progress.md` 可随时停/续。它和 `ars-plan`(一次性出整篇计划)相反。
>
> 从零到投稿的完整操作手册。每一步标明 **复制哪段 prompt**(全英文,可直接粘贴)、
> **产出什么文件**、**你要做什么决定**。本文件在两个 fork 中同源:本仓库(Claude Code 插件)与
> `academic-research-skills-codex`(Codex 插件)。安装细节见 `security-track/README.md`。
>
> 本指南是一条流程,一个 agent 就能跑完。凡是"独立核查"的步骤,都换一个新会话、只给它文件,有条件就换不同的模型家族;谁也不核查自己刚产出的东西。图例:🚦 你的决定门  📄 产出文件。
> 只用 Claude Code 也能跑完全程:prompt 照抄,前缀改为对应 `/ars-*` 命令;独立核查照样换新会话,Step 17 终审有条件就换到另一个模型家族。

---

## 五条纪律

- **新颖性只认检索到的文献**:凭记忆说"没人做过"只算线索;核查和审稿的每条意见都注明依据的文件和章节,新颖性意见还要附检索到的论文,没有出处的意见不算。
- **方向文件只按你的决定改**:`research_plan.md`、`research_question.md`、`contribution_card.md`、`claims.md` 只在你的原话(日期、取代了什么)记进 `decisions.md` 之后才改。
- **一切用文件交接**:每一步读文件、写文件,零对话依赖;独立核查的会话只拿到文件,不改被审的文件,结论写进 `verification/` 或 `reviews/`。
- **被拒绝的请求不原样重发**:模型拒绝某个任务时,不要把同一请求原样转给另一个模型,也不要换个说法绕过去;潜在敏感的执行(如对目标的攻击执行)、或超出 `AUTHORIZED_RESEARCH.md`(模板在 `security-track/templates/`)的部分 → 停下,交你决定,拒绝和你的决定记进 `decisions.md`。
- **先杀题,再动手(Day-0 止损门控)**:每个新题目、每次转向(包括把调试中偶然发现的问题当作新题目),在写第一行实验脚本、拉第一个镜像、编译、下载数据集或跑 GPU 作业之前,先过 `day0_stop_loss_gate.md` 的五项检查:架构上是否可解、精读一手原文先找否决证据、先写一句话新颖性增量再谈现象和广度、禁止顺手抓 bug 式转向、一页预验尸并由新会话敌对核查。约两小时;卡片 PASS 之前一律不动工程,KILL 只有你能推翻。

完整规则(Gate 1–4、claims 登记、拒稿理由登记、独立核查规则、授权范围):`security-track/references/gates_and_registers.md`。

### 步骤总览

| Step | 做什么 | 独立核查(新会话) | 你的决定 |
|---|---|---|---|
| 0.5 总体研究计划(开题) | 写 `research_plan.md`;核查后把阶段 A 拆成子计划 `subplans/` | 可行性、每个阶段的成功标准 | 🚦 批准计划 |
| 1a 选题侦察(只在没有题目时) | `find-research-topic`(只能在 Claude Code 跑) | 在 1b 中核查 | 🚦 选一个候选题目 |
| Day-0 止损门控(每个新题目、每次转向;任何实验代码之前) | 写 `day0_card.md`:D1 架构可解性、D2 精读 3–5 篇最接近的一手原文和目标软件的文档与 issue、D3 一句话新颖性增量、D4 转向先冷启动、D5 一页预验尸 | 新会话只拿卡片和它列的原文,扮最苛刻的审稿人试图否决 | 🚦 PASS / KILL |
| 1b 系统综述 + gap 登记(接着 1a 的文件做) | `ars-lit-review` | 补漏文献,带检索证据 | — |
| 1.5 Gap deep-dive: the gap as its own topic | `find-research-topic <gap statement>`, gap card v3 | Reviewer #2 pre-review; each card checked | 🚦 DEEPENED / RESHAPED / FILLED |
| 2 想法:RQ 卡片 + 威胁模型草图 | 写 `rq_cards.md` | 在 Step 3 中核查 | — |
| 3 选题把关(Gate 1:>30 篇直接相关、最接近 5 篇、差异写清) | — | 检索查新 `rq_cards.md`;专业意见 + 用检索到的文献试图推翻 novelty;研究标准核查(设计项) | 🚦 选定 1 个问题 |
| 4 落定课题 | 按你的决定写 `research_question.md` | — | — |
| 4.5 修订研究计划 | 按选定的问题修订 `research_plan.md`;核查后写阶段 B–C 的子计划 | 同 Step 0.5 | 🚦 批准 |
| 5a 生成候选 | novelty-engine 生成候选 | 在 Step 6 中查新 | — |
| 5b 候选卡 + 筛选计划(DRAFT) | 写 `candidate_cards.md` 和 `screening_plan.md` | 方法论 | — |
| 6 审候选与计划(Gate 2:威胁模型) | — | 查新候选并核查威胁模型;Reviewer #2 审查 + 专业意见 | 🚦 选候选并冻结 |
| 7 修卡 | 按审查意见修 `candidate_cards.md` | 复核修改过的卡 | — |
| 7.5 筛选(gpu1) | 实现并运行;写 `method_changelog.md`;按你的决定写 `contribution_card.md` | 运行前核查实现;从原始日志重算判定并分析 | 🚦 确认方法 |
| 8 验证计划(DRAFT) | 写 `validation_plan.md` | 方法论 | — |
| 9 审设计 → 冻结 | — | Reviewer #2 审查 + 专业意见 | 🚦 冻结 |
| 10 实现与运行(gpu1) | 实现并运行,记台账 `ledger/` | 运行前核查实现和 S5 运行前检查 | — |
| 11 改进(最多 3 轮) | 一次一个有针对性的改动 | 方法变更溯源 | — |
| 12 检查点(Gate 3:实验有效性) | 分析结果、找根因 | 专业意见 | 🚦 继续 / pivot / 报告 |
| 12.5 消融 | 运行消融 | 从原始输出重算并分析 | — |
| 13 写论文(先过 Gate 4:贡献) | `ars-full` 写 `paper.tex` | Gate 4 意见;研究标准核查(全部 12 项);逐句核对引用;写作与论证审查 | — |
| 14、16 审稿 | — | Reviewer #2 评审与复审;另一个新会话第二读 | — |
| 15 修改 | 按清单修改,写 changelog;实验项走 Step 10–11 | 文字项在 Step 16 复审;实验项照 Step 10–11 核查 | 🚦 Phase 3 后定跑哪些、收窄哪些 |
| 16.5 冷读 | 按冷读结果改写,不改 claim 与数字 | 没看过审稿轮的新子代理冷读 | — |
| 17 投稿前终审 | — | Reviewer #2 终审(记录里写明是否看过此前的审稿轮;看过就不是盲审) | 🚦 投,或再修一轮 |
| 17.2 审计 + artifact | 4 项审计 + 打包 artifact | 干净检出重跑 | 🚦 有 FAIL 先修再投 |
| 17.5 复盘 | 蒸馏经验,提议 knowledge_index 增补 | — | 🚦 审提议的增补 |
| 18 投稿规划 | 起草投稿计划;截稿只认 `deadlines_current.md` | 对照该文件核对日期 | 🚦 选轮次 |
| 19 真实审稿 | revision coach | 对 rebuttal 草稿给意见 | — |

- 各步的独立核查和专业意见用下面两段通用 prompt,把 `<…>` 换成该步的文件;都在新会话里跑,只给文件、不给推理过程。

**通用核查 prompt**(每次换新会话,只给文件不给推理过程):

```text
Independent check — you did not produce these files: <files>. Check them as the item "<item>" of the independent-check table in gates_and_registers.md requires. Write ./verification/<step>-<item>.md: one finding per line with the file and section it rests on and a PASS / FIX verdict; any novelty finding cites the retrieved paper (title, authors, year, identifier). Do not edit the files under review.
```

**通用专业意见 prompt**(每道门;新会话,只给文件):

```text
As my research advisor and Reviewer #2, give your professional opinion at <step / gate> on: <files>. Judge these files, not anyone's summary of them. Cite the file and section for every point, and a retrieved paper for every novelty objection — no citation, no objection. End with go / revise / stop and the deciding reason. Append it to ./reviews/advisor_opinions.md (date, step, files read) and add each reason to reject to ./reviews/reject_reasons.md. Do not edit the files under review.
```

---

## 阶段 0 · 一次性环境准备

**Step 0.1 各工具装好 skill**

- Claude Code:`/plugin marketplace add waterwoods-ai/academic-research-skills` → `/plugin install academic-research-skills@academic-research-skills`
- Codex:`codex plugin marketplace add waterwoods-ai/academic-research-skills-codex --ref dev` → `codex plugin add ars-codex@ars-codex`
- opencode:它从 `~/.claude/skills/` 发现 skill。把 fork 的 6 个 skill 目录 symlink 进去(5 个 ARS / security-track + 生成器 `novelty-engine`;另外 3 个选题 skill 需要浏览器,opencode 用不了,不必链接;**本机配置,不随仓库分发,换机器重做**):
  ```bash
  SRC=/path/to/academic-research-skills   # 你 clone 的 fork(dev 分支)
  cd ~/.claude/skills
  for s in academic-paper academic-paper-reviewer academic-pipeline deep-research security-track novelty-engine; do
    ln -sfn "$SRC/$s" "$s"; done
  ls -la ~/.claude/skills | grep -E 'academic|security|novelty'    # 6 个链接指向 live fork,无悬空
  ```

**Step 0.2 建项目目录 + 锚文件(各工具都读,确定性加载 skill)**

```bash
mkdir my-paper && cd my-paper
cp $SRC/security-track/templates/project-anchor-CLAUDE.md ./CLAUDE.md   # Claude Code 读
cp $SRC/security-track/templates/project-anchor-AGENTS.md ./AGENTS.md   # Codex + opencode 读
```
编辑两个文件填三行:target venue、当前阶段、论文路径。以后**每个会话都在这个目录里启动**。

或者一条命令做完 Step 0.1 的链接检查 + Step 0.2(已有的锚文件不会被覆盖;默认建在 `~/Documents/research/` 下,用 `--dest` 改):
```bash
python3 $SRC/security-track/scripts/init_project.py --name my-paper --venue "<venue year, e.g. NDSS 2027>" --dest .
```

**Step 0.3 各工具冒烟测试**(每个工具问同一句,应去读 playbook 而非凭记忆答):

```text
What is the NDSS Major Revision process, and which Big-4 venues still have one?
```

正确答案要点:只有 NDSS 还有;S&P 2024 起 Accept/Reject;USENIX '26 取消;CCS 只有 Minor revision。三个工具都答对 = 环境就绪。

---

## 开题 · 总体研究计划(Step 0.5)

**Step 0.5 写总体研究计划(独立核查后拆子计划)** 🚦

```text
As my research advisor, write ./research_plan.md. My area and resources: <area; testbeds / devices / datasets / time>. Cover: the problem area and why it matters for security; 2–4 candidate research questions; the phases (A topic, B method, C experiments, D paper, E submission), each with milestones and one testable success criterion; the compute budget on gpu1; the main risks and the fallback for each; target venue options with deadlines taken only from deadlines_current.md. Write no code and no paper text. Stop for my approval.
```

独立核查计划(新会话,只给文件)+ 把阶段 A 拆成子计划:

```text
Check ./research_plan.md as the item "Research plan" of the independent-check table in gates_and_registers.md requires (feasibility against my resources and the gpu1 budget; a testable success criterion per phase) and write the findings to ./verification/0.5-research_plan.md. Then break Phase A into sub-plans in ./subplans/: one file per task naming the input files, output file, stop point and success criterion; cover every Phase A item and add nothing the plan does not ask for.
```
📄 `research_plan.md`、`verification/0.5-research_plan.md`、`subplans/`(阶段 A)。🚦 **你批准**计划:你的原话记进 `decisions.md`;以后改计划也先记决定。

---

## 阶段 A · 选题(Step 1–4.5)

> **从零开始,先看你手里有什么:**
>
> | 你现在有 | 从哪里进 |
> |---|---|
> | 只有一个大方向,没有题目 | Step 1a(Claude Code:`find-research-topic <大方向>`)拿 3–7 个候选题目,选一个再做 1b;1a 写下的论文和 LEAD gap 就是 1b 的起点 |
> | 有具体方向,没有论文 | 直接 Step 1b——ARS 自己检索,不需要你提供文献 |
> | 有方向 + 自己攒的论文(Zotero / PDF 文件夹) | Step 1b,在 prompt 里写明论文位置;它们就是起始语料,ARS 先筛你的,再补检索没覆盖的部分 |
> | 有一篇想在其上改进的基线论文 | Step 1–4 照常定题;到 Step 5 先跑 `novelty-filter <论文>` 建 limitation 列表(5a 的方式 B 从它出发) |
> | 已经有自己的方法 | 跳到 Step 5 的 `Evaluate…` 分支 |

**Step 1 文献阶段:1a 侦察(可选)→ 1b 系统综述 + gap 登记(独立核查补漏)**

1a 和 1b 是同一个阶段,共用一份论文清单 `literature.md` 和一份 `gap_registry.md`:1a 管「广」(只有大方向时找候选题目),1b 管「深」(题目定了以后系统检索、核验引用、把 gap 补齐)。1b 不重做 1a 已经做过的检索。

**1a 侦察(只在没有题目时;仅 Claude Code)**

```text
find-research-topic <broad area>. Start from the most-cited papers: peruse them, find the papers that argue against them, and map the disputed points and the common ground in debate_map.md; slice the topic or method into gaps (new data for an old conclusion, a method transfer from another area, new parameters or unit of analysis). Besides the report, write the stage files: save every kept paper to ./literature.md and save every candidate's gap to ./gap_registry.md as a LEAD entry (its move, signals, evidence papers, the queries and dates that found it).
```
📄 `runs/<日期>-<slug>/report.md`(3–7 个排序的候选题目)、`literature.md`、`gap_registry.md`(LEAD 条目)。🚦 你选一个候选,1b 在它上面做深。

**Day-0 止损门控(每个新题目、每次转向;1a 选定候选之后、1b 之前)** 🚦

写第一行实验脚本、拉第一个镜像、编译源码、下载数据集或跑 GPU 作业之前,题目先过 `day0_stop_loss_gate.md` 的五项检查,约两小时。项目中途转向(包括把调试中偶然发现的工程缺陷当作新题目)要重新写一张卡,之前的 PASS 不沿用。

```text
Run the Day-0 stop-loss gate (security-track day0_stop_loss_gate.md) on this topic: <one paragraph: the topic or pivot, and where it came from>. No experiment script, container, build, download or GPU job until the card says PASS. D1: write the architecture (where the defender or monitor sits, what it observes and enforces, what the attacker controls) and name any known impossibility, inherent trade-off or accepted architectural answer, with its primary source. D2: read in full, at the relevant sections and figures, the 3-5 closest works (at least one classic found with no year filter, and the closest of the last two years), plus the target software's documentation, issue tracker and advisories; try to kill the novelty, and record what each source delivers with its overlap verdict. D3: write the one-sentence mechanism or method increment over those works; "widespread" or "N of M products fail" is not one. D4, for a pivot: the closed line's root cause, where its by-products are archived, and whether we would have picked this topic from the gap map. Then the core claim, the threat model and the likely kill shot. Append the card to ./day0_card.md with the verdict PASS or KILL and the time spent.
```
敌对核查(D5;新会话,只看文件,尽量换模型家族):
```text
As the harshest Big-4 reviewer, try to kill the topic in the latest section of ./day0_card.md. Read only the card and the sources it names, and use the 14 rejection anchors in security_reviewer_personas.md. Kill it with a retrieved source that delivers the core, an architectural argument the card missed, or by showing that the novelty sentence is documented product behaviour or a combination of known mechanisms. Write your verdict, the anchors raised and any killing source into the card's D5 line.
```
📄 `day0_card.md`(每个题目一节:架构、D1–D5、核心主张、威胁模型、最可能的否决理由、结论与耗时)。🚦 PASS 才进 1b;KILL 进 `abandoned.md`,写明否决来源,再从 gap 图冷启动重新选题。只有你能推翻 KILL,并在 `decisions.md` 里用你的原话写明接受的风险。为什么:2026 年 12 月一个项目连续四次转向、做了五天实验,每条线最后都被本可在头两个小时完成的检查否决。

**1b 系统综述 + gap 登记(所有工具)**

```text
ars-lit-review <the chosen topic, or your area>, ensure broad coverage.
Corpus first: treat the papers already in ./literature.md (and the Zotero collection <name>, if I name one) as the pre-screened corpus. Screen them with the same inclusion criteria first and record which came from there, then search only for what they do not cover. Do not repeat queries already recorded in ./runs/*/ledger.md. Run the ancestor query (no year filter, no buzzwords) and the adjacent-method-family query.
Write the gap registry to ./gap_registry.md: complete every LEAD entry to the full form or drop it with the reason. Each gap must carry: the search that failed to fill it (queries, indexes, date), the nearest-miss papers and why each falls short, and the security question the gap blocks.
Save every included paper to the same ./literature.md (citation, one-line finding, which gap it bears on); do not start a second list — later steps read it.
```
📄 `gap_registry.md`(全部是完整条目,没有 LEAD)、`literature.md`。你的动作:划掉不感兴趣的;没检索证据的 gap 让它补检索。
独立核查补漏(新会话):通用专业意见 prompt,`<step / gate>` = Step 1b,`<files>` = `literature.md` `gap_registry.md`,重点找漏掉的论文(每篇附检索证据)。

> **说明(见 `topic_scouting_overlay.md`)**:1a 的 `open / narrow / saturated` 只是扫描级线索,不是 novelty 结论;LEAD 条目要在 1b 补齐三项才算 gap。题目已定、要系统化的 gap 证据也可以加跑 `research-gaps`(Elicit API,结果归档到 Zotero),它的结果同样写进这两个文件。Codex / opencode 没有浏览器:跳过 1a,直接 1b。

> 顺带:agent 按你的子领域从 `knowledge_index.md` 加载该领域的审稿门槛(adaptive-eval / 测床+物理后果 / OTA 对标 in-toto/SLSA 等),S1–S3/S7 全程套用。

**Step 1.5 Gap deep-dive (every gap you keep; before Step 2)**

```text
Gap deep-dive on ./gap_registry.md entry <G-id> (security-track gap_deep_dive_protocol.md Part A). Restate the gap under its alternative names, then run find-research-topic with the gap statement as the area: anchors, counter-literature and debate map inside the gap, the ancestor, adjacent-method-family, other-domain, grey-literature and citing-papers queries, at least 15 papers outside ./literature.md, the 3 closest perused with the overlap card. Append the gap card v3 to the entry: boundary (what is done with citations, what is not with the search that failed), sub-gaps, practice, and the four tests: cause (a new capability / a key we have / a named obstacle we can pass; drop "nobody cares" and "needs data we lack"), conjunction check, the closing experiment with data, unit, threat model, metric, baselines, n and cost (GPU-hours, hardware, weeks) with the 14 rejection anchors run against it, and the pre-mortem (3 papers a reviewer will raise, 2 likely narrowings, the core claim that survives them and the ring claims that may be cut). Run a one- or two-day feasibility probe when the closing experiment's cost or effect size is uncertain. Set DEEPENED, RESHAPED, FILLED, FILLED-FOR-US or DROPPED. New papers go to ./literature.md with role gap.
```
Reviewer #2 gap pre-review (before Gate 1; fresh session, files only): `As Reviewer #2, attack ./gap_registry.md entry <G-id> and its closing experiment with the 14 rejection anchors in security_reviewer_personas.md and the five personas, as you would attack the finished paper: which anchor fails, which paper you would cite, which narrowing you would force, and whether the core claim survives. Write the verdict and anchors into the card's pre-review line.`
📄 `gap_registry.md` (each kept gap carries a card v3 and a status), `literature.md`, `runs/<date>-<gap-slug>/`. An independent check in a fresh session goes over each card (were the five queries run; do the 3 perusals support the outcome; is the boundary from the gap's literature, not the topic's). 🚦 You decide per gap. Why: a gap found only in the given papers is a gap relative to those papers; Step 2 builds RQs only on DEEPENED gaps (iron rule 8), so the project does not shrink later when reviewers find the gap's own literature.

**Step 2 课题延伸(RQ 卡片 + 威胁模型草图)**

```text
Extend research topics from ./gap_registry.md. My resources: <honestly list: testbeds / devices / dataset access you have>.
Write ranked RQ cards to ./rq_cards.md — each with a threat-model sketch, contribution type (attack / defense / measurement / tool; note CCS rejects SoK), target-venue fit, feasibility against my resources, and the supported assumption, confirmed limitation or located observation it builds on (no dogma is required). Compare security impact, feasibility and the prior-work delta separately; do not use an aggregate score as evidence.
```
📄 `rq_cards.md`

**Step 3 查新 + 选题把关(go / no-go;Gate 1)** 🚦

查新(新会话,只给文件):

```text
Novelty check of ./rq_cards.md against ./gap_registry.md for a Big-4 security venue.
For each of the top-3 RQs: retrieve the 5–10 most-cited and most-recent Big-4/tier-2 papers and rule SATURATED (name the papers, and only after perusing them: a paper that mentions the topic does not saturate it; overlap perusal in security-track paper_dissection_protocol.md) / MISFRAMED (restate the better question) / VIABLE (name the open territory). Then identify any source-backed assumption worth challenging, or the confirmed limitation/located observation motivating the RQ. Zero supported assumptions is valid; distinguish explicit assumptions, shared dependencies and unverified hypotheses. Then run the topic verification gate (topic_verification_gate.md) on the top RQ: answer the 12 questions with evidence and a pass / weak / fail status each, freeze them, and give a go / revise / stop verdict with the deciding question. Write your verdicts to ./verification/3-rq_novelty.md; do not edit the cards.
```

专业意见(另一个新会话;试着推翻新颖性):

```text
As my research advisor and Reviewer #2 (Gate 1): read ./rq_cards.md, ./gap_registry.md and ./verification/3-rq_novelty.md. Try to invalidate the novelty of the top RQs with retrieved papers — no citation, no objection. For each paper you raise, say what it actually delivers; it is perused (overlap card) before any claim changes, so a paper that only mentions the idea is not enough. Then give your professional opinion: which question to pursue, go / revise / stop, and the deciding reason. Append it to ./reviews/advisor_opinions.md; do not edit the files under review.
```
Gate 1 同时过**研究标准核查**的设计项(第 1–6、9、12 项;`research_standard_check.md`):以 Reviewer #2 的立场在只看文件的新会话里打分(0–2,打 2 分必须指出证据文件),结果追加到 `reviews/standard_check.md`。威胁模型、新颖性、方法、评估四个核心项里有 0 分就不放行:回到对应阶段修,或由你在 `decisions.md` 里写明放行。

```text
As Reviewer #2, run the research standard check (research_standard_check.md) at Gate 1 on this project. Read only the files, not anyone's summary of them. Answer the ten questions first, then score the design rows (1-6, 9, 12) 0-2, with a file-and-section pointer for every 2; mark the other rows n/a. Append the result to ./reviews/standard_check.md and report any zero in a core row (3-6) first.
```

🚦 **你决定**:选定 1 个 RQ(来自 `rq_cards.md`),go / pivot / stop。这道门防止在饱和方向烧半年。还想要一个盲评:Claude Code 里的 `verify-research-topic` 走 ChatGPT 盲评,只看设计事实、不看你的答案,再按证据逐条对账。

**Step 4 落定课题(按你的决定)**

```text
Record my decision in ./decisions.md (my words, the date, what it supersedes). Then finalize RQ-<n> per ./verification/3-rq_novelty.md and ./reviews/advisor_opinions.md. Write ./research_question.md: the RQ, threat model, the supported assumption or limitation/observation IDs (with evidence status), target venue, why it fits that venue, and the topic-gate verdict with its date (copied from ./verification/3-rq_novelty.md).
```
📄 `decisions.md`、`research_question.md`

**Step 4.5 按选定的问题修订研究计划(独立核查后拆阶段 B–C 子计划)** 🚦

```text
As my research advisor, revise ./research_plan.md for the research question now fixed in ./research_question.md (my decision is in ./decisions.md): phases B (method), C (experiments), D (paper) and E (submission) with milestones and one testable success criterion each, the gpu1 compute budget, the risks, and the target venue with its deadline from deadlines_current.md. Mark what changed from the previous version. Stop for my approval.
```

独立核查(新会话,只给文件)+ 把阶段 B–C 拆成子计划:

```text
Check the revised ./research_plan.md as in Step 0.5 and write the findings to ./verification/4.5-research_plan.md. Then write the sub-plans for Phases B–C in ./subplans/, one file per task as in Step 0.5.
```
📄 `research_plan.md`(修订版)、`subplans/`(阶段 B–C)。🚦 **你批准**(记进 `decisions.md`)。

---

## 阶段 B · 方法与 novelty(Step 5–7.5)

**Step 5 提出方法 / 深化你的方法 → 候选卡**

从零提方法的顺序:**5a 生成**(三条证据驱动路线 + 统一检查,最多留 3 个不同机制的候选)→ **5b 候选卡 + 筛选计划**(独立核查方法论)→ Step 6 查新 + Reviewer #2 审 → Step 7 修卡 → **Step 7.5 便宜实验筛选,选定 1 个** → Contribution Card。
已经有自己的方法:跳过 5a 和 7.5,在 5b 用 `Evaluate…` 那段直接写 `contribution_card.md`。

实证/测量/SoK 型贡献如果不需要新方法,按 `research_loop_protocol.md` S3 的 contribution-type 分支写 Contribution Card,用可复现的测量/分析协议和证据义务替代方法形式化;不强造算法或基线提升目标,直接进入对应 S4 验证路线。

**5a 运行生成器 `novelty-engine`**(三个工具都能用)

```text
Run novelty-engine candidate generation for the RQ in ./research_question.md. Inputs (direct route): the papers in ./literature.md, the gaps in ./gap_registry.md, and — when available — a confirmed limitation list (./runs/*/weaknesses.md from novelty-filter, or ./limitation_ledger.md), and located logs/measurements/deployment evidence or ./observation_ledger.md. The topic-gate verdict recorded in ./research_question.md stands in for Phase 0; do not re-run it.
Read novelty-engine/references/evidence_driven_ideation.md. Use each route whose evidence exists, and record why any route is skipped.
Mode A, assumption-breaking: Phase 1 — extract source-backed assumptions and breaking points with EXPLICIT / SHARED-DEPENDENCY / HYPOTHESIS labels. Zero supported assumptions is valid; hypotheses stay in a probe queue. Stop for my choice of supported premises. Phase 2 — pre-check the breaking points. Phase 3A — propose distinct methods using structurally suitable mechanisms from adjacent or distant fields; distance is not a quality gate. State transfer assumptions and adaptation costs.
Mode B, limitation-driven: Phase 3B — propose up to three supported, distinct mechanisms (zero is valid with a probe/evidence-gap note) that remove the causes of the confirmed limitations of the strongest baseline. One mechanism may resolve several limitations; do not produce one patch per limitation. If there is no confirmed limitation list, build one from the strongest baseline paper first and show it to me.
Mode C, observation-driven: Phase 3C — record observation provenance/status, proposed causes, plausible alternatives and discriminating probes in ./novelty_engine/03_hybrid_methods/observation_ledger.md. Generate a method only when the evidence supports a concrete mechanism hypothesis. Missing artifacts yield a probe plan, not invented findings; a new RQ/threat model returns to Step 2.
Phase 3.5, every candidate from applicable routes: write its candidate card (origin IDs, evidence status, cause and rival explanation, mechanism, borrowed components, new assumptions/costs, own claims, security consequence, nearest prior work, decisive test and pass/drop criteria). Re-check the mechanism and knowledge delta using ancestor and adjacent-method queries; run security framing and feasibility checks. UNCERTAIN retrieval stays pending. Merge equivalent mechanisms, preserve provenance, and shortlist at most three eligible candidates without route quotas. Stop for my choice of shortlist. Track proposed/eligible/tested IDs and decisions in candidates.md; unrun tests are NOT RUN, and LLM scores are not execution evidence.
Phase 4: formalize each shortlisted candidate far enough to implement its decisive test (definitions, assumptions, algorithm + complexity). Keep all outputs in ./novelty_engine/; write candidates.md here, but do not write the root-level candidate_cards.md or contribution_card.md yet.
```
📄 `novelty_engine/03_hybrid_methods/candidates.md`(候选卡 + shortlist + 被淘汰的及原因)、`hybrid_methods.md`、`limitation_driven_methods.md`、`observation_ledger.md`、`observation_driven_methods.md`(只输出有依据的路线)、`02_novelty_check/novelty_verification.md`、`04_formal_spec/formal_specification.md`。Claude Code 里各角色作为独立子代理运行;Codex / opencode 逐个角色顺序执行。

> 可选(仅 Claude Code):`novelty-filter <基线论文>`(原名 develop-novel-method)——只过滤、不生成。**5a 之前跑**:它的 `runs/<日期>-method-<slug>/weaknesses.md` 就是方式 B 要的 limitation 列表。**5a 之后跑**:对 `candidates.md` 里的候选做一遍更强的查新(Elicit + Litmaps + 两个盲评模型),结论写回候选卡。

**5b 候选卡 + 筛选计划(独立核查方法论)**

```text
From ./novelty_engine/03_hybrid_methods/candidates.md and ./novelty_engine/04_formal_spec/formal_specification.md, write ./candidate_cards.md: one card per shortlisted candidate (at most three). Each card carries its origin IDs/evidence status, cause and rival explanation, new assumptions/costs and borrowed components; its OWN 1–3 falsifiable claims; the novelty verdict per claim (NOVEL-WITHIN-SEARCH / INCREMENTAL / KNOWN from real retrieval against Big-4 + tier-2 literature, nearest prior work cited); the security consequence; the formalization (algorithm + complexity) plus the threat model; honest weaknesses; and its cheapest decisive test with a numeric pass criterion.
Then write ./screening_plan.md, marked DRAFT and shared by all candidates: the development data (it can never become the held-out), the strongest baseline to reproduce, the ONE comparison criterion used to choose between candidates, and the implementation and tuning budget per candidate (the same for all).
```
📄 `candidate_cards.md`、`screening_plan.md (DRAFT)`。规则:判 KNOWN 的候选当场丢弃,不为了"代表某种生成方式"而保留。
独立核查方法论(新会话):通用核查 prompt,`<files>` = `candidate_cards.md` `screening_plan.md`,`<item>` = "Method and formalization" 和 "Experiment design"(两项各写一份)。

自带方法时改用这一段(不写候选卡,不筛选):

```text
Evaluate the novelty and contribution of my method: <description>
Write ./contribution_card.md with: 3–5 falsifiable claims; per-claim novelty verdict NOVEL-WITHIN-SEARCH / INCREMENTAL / KNOWN from real retrieval against Big-4 + tier-2 literature with the nearest prior work cited; a positioning table vs the 3–5 closest methods; a one-paragraph delta statement in the community's own terms; formalization (math or algorithm + complexity) plus the threat model; honest weaknesses; and a security framing check (framing chain + SECURITY FRAMING RISK verdict + each claim's novelty type) per security_framing_protocol.md.
```
📄 `contribution_card.md`。规则:判 KNOWN 的 claim 当场丢弃;INCREMENTAL 需给出定位论证。

> **精读单篇论文(单篇,非综述)** — 用关键词 `peruse` 触发:
> ```text
> Peruse this paper: <path or title> — full single-paper dissection per paper_dissection_protocol.md
> ```
> 产出该篇的 8 问骨架、论证链与最弱环、Introduction P1–P7 标注、以及它的 evaluation 会招来哪些审稿人问题。
> (需要多篇检索/覆盖面用 `ars-lit-review` + 「确保覆盖全面」;`ars-3w` 是轻量筛选。)

**Step 6 审候选与筛选计划(先查新;Gate 2)** 🚦

先做独立核查(新会话):通用核查 prompt,`<files>` = `candidate_cards.md`(自带方法时 `contribution_card.md`),`<item>` = "Novelty of ideas and candidates"(每条 claim 的新颖性判定用真实检索重新核验)和 "Threat model"(Gate 2)。

再审(Reviewer #2 立场 + 专业意见;另一个新会话):

```text
As Reviewer #2 and my research advisor, review ./candidate_cards.md and ./screening_plan.md, with the checks in ./verification/ (if I brought my own method, review ./contribution_card.md the same way instead). For each candidate: try to invalidate each novelty verdict with a retrieved paper (do not trust the earlier searches). Which claim would a Big-4 reviewer kill first, and with which of the standard rejection anchors? Is the security consequence real, or only a better number? Is the formalization actually a method (algorithm + threat model) or still a sketch? Is the decisive test really decisive, with a numeric pass criterion? For the screening plan: is it fair to every candidate (same data, same baseline, same budgets), and is the development data disjoint from anything that could later serve as the held-out? Write your review and professional opinion to ./reviews/advisor_opinions.md and each reason to reject to ./reviews/reject_reasons.md; do not edit the files under review.
```
🚦 **你决定**:哪些候选进筛选(可以砍到 1–2 个),或退回 Step 5。批准后把 `screening_plan.md` 文件头改为 `FROZEN <date>`——之后不再改数据、判据和预算。

**Step 7 按审查意见修卡(独立核查)**

```text
Revise ./candidate_cards.md per the Step 6 reviews in ./verification/ and ./reviews/advisor_opinions.md.
```
修完后在新会话里用通用核查 prompt 复核修改过的候选卡。自带方法时:按同样的审查意见修 `contribution_card.md`(顶部标 M-v1 版本号),写 `method_changelog.md` 的 M-v1 条目,跳过 Step 7.5。

**Step 7.5 便宜实验筛选(gpu1)→ 分析 → 选定 1 个方法** 🚦

```text
Run the candidate screening in ./screening_plan.md (FROZEN) on gpu1. First reproduce the strongest baseline on the development data and log it in ./ledger/. Then, for each candidate in ./candidate_cards.md, implement it only as far as its cheapest decisive test needs, within the frozen budget, and stop for the implementation check before the first candidate run. Then run each test on the development data — never on held-out data. Log one ledger entry per run: candidate id, planned vs executed, raw log path, and the verdict against the candidate's own pass criterion (GOOD / ENGINEER / BAD; a BAD candidate gets a root-cause note). Do not change the plan or any pass criterion after seeing results. Stop when every run is logged.
After I confirm the selected candidate: complete its formalization (the theorem or bound its claims need) in ./novelty_engine/04_formal_spec/formal_specification.md; write ./method_changelog.md with the M-v1 entry; and mark the runners-up in ./candidate_cards.md as reserve, with their screening results. Update the evidence summary in ./novelty_engine/03_hybrid_methods/candidates.md with tested IDs, ledger links, MET/UNMET/INCONCLUSIVE results and the selected ID; keep unrun tests as NOT RUN. Investigate failure causes and feed them back into generation.
```
第一个候选运行前独立核查实现(新会话):通用核查 prompt,`<files>` = 代码 + `candidate_cards.md` `screening_plan.md`,`<item>` = "Implementation"。

分析并推荐(新会话,从原始日志重算每个判定):

```text
Analyse the screening in ./ledger/ against ./screening_plan.md (FROZEN): recompute each verdict from the raw logs, then recommend ONE candidate by the frozen comparison criterion (on a tie, the simpler one or the one with weaker assumptions) and stop for my confirmation. Do not infer publication readiness from a model score.
After I confirm and the formalization is complete: record my decision in ./decisions.md, then write ./contribution_card.md for the selected method with the eight Contribution Card items of research_loop_protocol.md §S3, tagged M-v1, taking the formalization from ./novelty_engine/04_formal_spec/formal_specification.md and checking it as the item "Method and formalization" of the independent-check table requires.
```
📄 `ledger/`(筛选记录)、`contribution_card.md`(M-v1)、`method_changelog.md`。🚦 **你决定**:确认选哪一个。全部 BAD 时不降标准:带着失败原因回 5a,或先分析根因、再用通用专业意见 prompt 要一份独立意见。落选的候选留作后备,论文里可如实报告筛了几个、为什么选这个。

---

## 阶段 C · 实验:设计 → 冻结 → 执行 → 改进(Step 8–12)

**Step 8 起草验证计划(按论文类型的反驳表;独立核查方法论)**

```text
Design validation experiments for the method in ./contribution_card.md. First classify the paper type (attack / defense / measurement / tool / CPS / IoT / ML-for-security / theory) and pick the matching row of the S4 refutation table in research_loop_protocol.md. Write ./validation_plan.md: per claim — the experiment or proof obligation, metrics, NUMERIC success criteria, strongest published baselines correctly tuned, ablations, statistical plan (seeds, repetitions, tests), and the artifact / open-science plan. Apply the evaluation-integrity rules (research_integrity_protocol.md §2): plan to report ALL testbeds/datasets/devices with regressions disclosed (no cherry-picking), fix a held-out split that method development never touches (it must be disjoint from the development data in ./screening_plan.md), and set a utility non-regression bound. Mark the file DRAFT.
```
📄 `validation_plan.md (DRAFT)`
独立核查方法论(新会话):通用核查 prompt,`<files>` = `validation_plan.md`,`<item>` = "Experiment design"(可行性、统计、对每个基线和候选公平、held-out 不相交)。

**Step 9 审设计并给专业意见(Reviewer #2 立场,新会话)→ 冻结** 🚦

```text
Review ./validation_plan.md as Reviewer #2 and my research advisor, with the methodology check in ./verification/. Check: does each claim's validation survive the specific refutation a Big-4 reviewer of THIS paper type will attempt (adaptive adversary for defenses; real target end-to-end for attacks; artifact-ruling-out for measurement; real testbed + physical consequence for CPS; device diversity for IoT; base rates + temporal split for ML detection; proof for theory)? Are the success criteria numeric and pre-registered? Are the baselines the strongest published ones? Write your review and professional opinion to ./reviews/advisor_opinions.md. Do not change the criteria yourself — propose, and I decide.
```
🚦 **DESIGN FREEZE**:你批准后把文件头改为 `FROZEN <date>`。**此后成功标准终身不动;改进循环只许改方法。** 冻结的 `validation_plan.md` 就是这次实验的**预注册卡**(research_integrity_protocol.md §1):此后每个上报的数字都要能追溯到它;出结果后再动判据是 HARKing——只能走有记录的、人把关的 RE-FREEZE,不能悄悄改。

**Step 10 实现并运行(gpu1,tmux + 主机资源限制;运行前先独立核查实现)**

```text
Implement and run the experiments in ./validation_plan.md (FROZEN) on gpu1. Implement first and stop for the implementation check (the S5 pre-run checks) before any run. Then re-run the strongest baseline in this environment and log it in ./ledger/ — every gain is measured against that reproduced number, never a paper-reported one. Screen candidate changes on a development subset (never the held-out split) before full runs. Maintain ./ledger/ as the provenance ledger: one entry per run with experiment id → claim id, planned vs executed (name every deviation), raw log path, verdict against the pre-registered criterion (MET / UNMET / INCONCLUSIVE), and any negative or surprising result. Numbers in any later document may come only from this ledger.
```
运行前独立核查(新会话):通用核查 prompt,`<files>` = 代码(`src/` `experiments/` `tests/`)+ `validation_plan.md` `contribution_card.md` `security/`,`<item>` = "Implementation"(对照方法和威胁模型读代码;S5 运行前检查)。
📄 `ledger/`。你的动作:抽查日志与台账一致。

**Step 11 改进循环(仅当有 UNMET;每次改动独立核查变更溯源)**

```text
The criterion for <claim-k> is UNMET per ./ledger. Improve the method: name the deficiency with ledger evidence; make ONE targeted change with a mechanism hypothesis ("criterion X fails because Y; change Z addresses Y"); re-run only the affected experiments plus a regression check on previously-MET criteria; log M-v<N+1> in ./method_changelog.md (the method description and version tag in ./contribution_card.md are updated to match once the change passes its check — the card always describes the current method). The success criteria in ./validation_plan.md are frozen — do not touch them. IF the change introduces a new MECHANISM (not tuning) — especially a substitute to rescue a failing result — it MUST first pass method_change_provenance.md: (1) scenario fidelity (does it still solve the ORIGINAL problem, or silently redefine it?); (2) prior-art identity (strip any new name and search — a renamed known method, e.g. a "new" OTA signing scheme = in-toto/SLSA/TUF/Uptane, is a RENAME not a contribution); (3) honest outcome: ADOPT+CITE with the novelty claim dropped, or a proven genuine delta re-verified NOVEL-WITHIN-SEARCH. Record the verdict (RENAME / GENUINE-DELTA / ADOPT-AND-CITE) in the changelog.
```
每次改动独立核查(新会话):通用核查 prompt,`<files>` = `method_changelog.md` 的新条目 + 改动的代码,`<item>` = "Method and formalization",并对照 `method_change_provenance.md` 复核三项检查和 RENAME / GENUINE-DELTA / ADOPT-AND-CITE 判定;通过后更新 `contribution_card.md` 的方法描述和版本号。
🚦 **3 轮硬上限**后停下,进 Step 12。

**Step 12 检查点分析(每 3 轮改进后,或改进达标后;Gate 3;再要一份独立意见)** 🚦

```text
Checkpoint analysis. First the direction check on the whole paper, not the local result (security-track gap_deep_dive_protocol.md Part C): (1) if every remaining expected result succeeds, which one piece of knowledge does the paper add, in one sentence; (2) which obstacle does our method cross that existing methods cannot, with evidence rather than hypothesis; (3) with the GPU-hours and calendar actually left, can the core claim get direct evidence, or are we adding proxy metrics? If (2) or (3) has no answer, the route is insufficient though the gap stands: recommend re-centring on the core or returning to S3, and say so before any local fix. The earlier Gate GO is not carried forward; the PI renews it. Then read ./validation_plan.md (FROZEN), ./ledger/, ./method_changelog.md. Is the method converging on the frozen criteria, or are we chasing? First diagnose the ROOT CAUSE of any unmet criterion from ./ledger/ (bug? mis-tuned baseline? wrong assumption? mechanism gap?) — a negative result is a lead to investigate, not a stopping point. Then recommend exactly one of: authorize 3 more iterations (pursue the root cause and improve) / pivot back to method design (replace an unpromising approach, keep the problem) / report what works and what does not — but ONLY once the root cause is understood and a fix is either found or proven out of reach, never as a "just honestly report the negative" shortcut (integrity holds: numbers from ./ledger, criteria frozen, no cherry-picking). Then stress-test the method + ledger package as if you were the panel: what is the fatal objection, if any, before we spend effort writing the paper? Write the analysis to ./verification/12-checkpoint.md and update the evidence and status lines in ./claims.md.
```
独立意见(新会话):通用专业意见 prompt,`<step / gate>` = Step 12 / Gate 3,`<files>` = `validation_plan.md` `ledger/` `method_changelog.md` `verification/12-checkpoint.md` `claims.md`(统计从 ledger 原始输出重算;每条 claim 对照证据挑战)。
🚦 **你决定**:继续 / pivot / 如实报告。

**Step 12.5 消融与简化(所有判据达标后必做——即使第一次就达标、没进过改进循环;结果在新会话里重算)**

```text
All frozen criteria in ./validation_plan.md are MET per ./ledger. Run S6a from research_loop_protocol.md: (1) run the pre-registered ablations, one component at a time, and log each in ./ledger/; (2) if a component does not contribute, propose the simplified method — it replaces the current one ONLY if strictly better (or equal and simpler) on development data under the pre-registered metric, otherwise keep the current method; (3) if the method was replaced, re-run the ablations on the new method and update ./method_changelog.md to the new version (./contribution_card.md is updated in the analysis that follows). Do not touch the held-out split. If more than one candidate was GOOD, confirm which one was selected on development data and why (ledger entry). End with the source-of-gain table.
```
📄 `ledger/` 里的消融记录 + source-of-gain 表。这是论文消融表的唯一来源。
分析(新会话):从 `ledger/` 原始输出重算消融结果和 source-of-gain 表,写进 `claims.md`;方法若被替换,更新 `contribution_card.md`。

---

## 阶段 D · 论文与评审循环(Step 13–17)

**Step 13 写论文(先过 Gate 4;写完独立核对引用)**

写之前先过 Gate 4:在新会话里用通用专业意见 prompt,`<step / gate>` = Gate 4,`<files>` = `contribution_card.md` `claims.md`(安全社区为什么在乎?之前不知道什么?贡献属于哪一类?Reviewer #2 先打哪里?)。答不出令人信服的答案就不开写。

同一道门还要过**研究标准核查**的全部 12 项(`research_standard_check.md`):以 Reviewer #2 的立场在只看文件的新会话里打分,结果追加到 `reviews/standard_check.md`。四个核心项(威胁模型、新颖性、方法、评估)里有 0 分就不开写;其他项的 0 分变成投稿前必须关掉的任务。

```text
As Reviewer #2, run the research standard check (research_standard_check.md) at Gate 4 on this project. Read only the files. Answer the ten questions first, then score all twelve rows 0-2, with a file-and-section or ledger pointer for every 2. Append the result to ./reviews/standard_check.md, list one numbered task per row scored 0 or 1, and report any zero in a core row (3-6) first.
```

```text
ars-full — target venue: <venue year>
Materials: ./contribution_card.md (claims spine, current method version), ./method_changelog.md (what changed and why), ./ledger/ (all numbers), ./validation_plan.md, ./research_question.md, ./literature.md and ./gap_registry.md (related work).
Security-paper structure (Intro / Threat Model / Design / Implementation / Evaluation / Discussion / Related Work / Ethics Considerations), numeric citations, double-blind, within the venue page budget. Every number must trace to a ledger entry. Output ./paper.tex.
```
📄 `paper.tex`。随后在新会话里逐句核对引用(SUPPORTED / PARTIALLY SUPPORTED / UNSUPPORTED),结果写进 `reviews/`。

再做**写作与论证审查**(`writing_argument_audit.md`;新会话,只给它 `paper.tex` 和 `claims.md`):只诊断、不改写。它看六件事:读者能否看出论文的主张(是主张还是只有题目)、每段是否只属于这篇论文、相邻句段之间的逻辑是否成立、表述是否清楚且不超过证据、结构是否连贯、有没有改动科学内容。每条问题列出位置与原文、严重程度(Critical / Major / Minor)、修改策略和分类(TEXT / EXPERIMENT / IDEA-LEVEL),写进 `ars-review/writing-audit.md`。先改结构(论证顺序、删什么、贡献在哪里说),最后才改措辞;EXPERIMENT 和 IDEA-LEVEL 的条目先交给你决定。Critical 条目没关掉,不进 Step 14。

```text
Run the writing and argument audit (writing_argument_audit.md) on ./paper.tex, target venue <venue year>. Read the paper and ./claims.md only. Diagnose first and rewrite nothing. Work through all six parts, then list every issue with its location and original text, part, severity (Critical / Major / Minor), the problem, the revision strategy, a suggested revision only where it changes no claim, number or citation, and its class (TEXT / EXPERIMENT / IDEA-LEVEL). End with the overall assessment on the five dimensions and the counts. Be critical, not agreeable. Write the result to ./ars-review/writing-audit.md.
```

> 可选润色:草稿成形后跑一遍 **`academic-humanizer`**(security 校准见 `security_humanizing_overlay.md`)——去 AI 味、把动词强度对齐证据,**只降不升(never inflate)**,绝不动数字 / 引用 / CVE-ATT&CK id / scope hedge。这是**内容冻结后**的语言润色,不是改内容;会议论文跳过 Layer 6(NSF/NIH grant 模式)。

**Step 14 Reviewer #2 首轮评审(新会话;自动建档;另开一个新会话对同一稿第二读,列出分歧)**

```text
ars-reviewer — target venue: <venue year>, paper: ./paper.tex
```
📄 `ars-review/round-1/`:`decision.md`(判定 + 编号任务清单)、`compliance.md`(Phase-0 表)、稿件快照、`state.json`。
你的动作:**先看 Phase-0**——有 FAIL 先修合规(桌拒救不回来);再看任务清单。核对一眼 `round-1/` 里的实际文件名(agent 未必严格照约定命名)。

**Step 15 按清单修改 + 写 changelog**(实验项走 Step 10–11,照样先独立核查;通用版:不必先自己读 round-N 的文件)

```text
A reviewer round has just been written to ./ars-review/. Find the latest round-N/ directory and read everything in it (the decision/review file, any verdict or traceability record, the compliance check).

Phase 1 — report, no edits: (a) the overall decision and how many tasks are resolved / partially / not resolved / newly raised; (b) every open item with its ID, one-line residual gap, and the evidence class needed to close it (text change / experiment run recorded in ./ledger/ / code or artifact / formalization); (c) group open items into A = compliance or desk-reject risks, B = text-only fixes, C = anything needing an experiment or artifact, D = idea-level (the method itself is judged weak — not its write-up, not its evidence).

Phase 2 — execute A then B only, text-only, touching nothing outside those items and never editing the reviewer's files. Close each item one of three ways (security-track major_revision_playbook.md §6): CHANGE the paper only if a reader who never saw this review would need it (prefer rewriting or deleting over adding; narrow an overclaim instead of defending it); otherwise ANSWER it in ./ars-review/round-N/response.md, pointing to where the paper already covers it, and leave the paper unchanged; a valid point that cannot be fixed now becomes one LIMITATION line in the single Limitations section. Never write sentences that address a reviewer. Recompile and report the exact page count and the net word change from text-only fixes.

Phase 3 — STOP: for each cluster-C item say in one line whether it is load-bearing for the target venue's contribution or removable by honest re-scoping; for each cluster-D item state the root cause in one line and the one targeted method change you would try. Never patch a D item in prose. Then wait for my decision on which to run, which to re-scope, and which D items go back to the method.

Throughout: maintain ./ars-review/round-N/changelog.md with one line per item `ID → CHANGE | ANSWER | LIMITATION → section/line or response.md`; experiment items must later cite their ledger run; re-scoped items must read `substituted: <what> — reason: <why>`. Manuscript numbers only from ./ledger/. End with: done / awaiting my decision / page count.
```
🚦 Phase 3 停下后你回复决定(如 `Run REV-001, REV-002; re-scope REV-006`),它继续执行 cluster C(实验项走 Step 10–11 的台账规则)。**cluster D(方法本身被判弱)不在稿子里修**:回 Step 11 改方法(过 provenance guard)→ 新方法只有在开发集上严格更好才替换,否则保留原方法并把异议写成 limitation / 收窄 claim → 若方法变了,重跑 Step 12.5 消融 → 重写受影响章节 → 再 Step 16。上限 2 轮,之后停下:用通用专业意见 prompt 要一份独立意见,🚦 你决定。
📄 `round-N/changelog.md`。规则:实验项必须引用 ledger run;替代方案必须显式写明,不许静默跳过。

**Step 16 Reviewer #2 零参数复审 → 循环至收敛**

```text
ars-reviewer re-review
```
它从工作区读 venue/清单/路径,优先采用 Step 15 写的 `changelog.md`;ANSWER 项只判 `response.md` 里的回答是否成立,不要求在论文里加字;只逐项判 RESOLVED / NOT;禁止对旧文本提新异议;输出到 `round-2/`。**重复 Step 15–16 直到 CONVERGED。**

**Step 16.5 冷读(收敛后、终审前;交给一个从没看过审稿轮的新子代理)**

```text
Cold read before the final review. Start a fresh subagent and give it only ./paper.tex (no ./ars-review/, no history). Ask it to read as a reader at the target venue and list every passage that sounds like a reply to an unseen reviewer, every caveat or scope hedge stated in more than one place, and every hedge stack (security-track major_revision_playbook.md §6). Then rewrite each listed passage into plain paper prose, merge repeated caveats into one place, or move the text to the latest ./ars-review/round-N/response.md. Do not change claims, numbers, or the one statement of each scope hedge. Then run the scope-drift check: compare the abstract's and introduction's claims with ./claims.md scope v1 (Gate 4) and the gap card v3 boundary in ./gap_registry.md, and list every claim now smaller than the gap it was written to fill, for the PI to decide (gap_deep_dive_protocol.md Part B). Write ./ars-review/cold-read.md (passage → action) and report the net word change.
```
📄 `ars-review/cold-read.md`。为什么需要:几轮审稿后,论文容易写满只为回应审稿人的辩护句;Step 17 的终审者若看过每一轮,就察觉不到。冷读用的是没看过审稿的新眼睛。

**Step 17 Reviewer #2 投稿前终审(高利害;尽量换不同的模型家族;记录里写明终审者是否看过此前的审稿轮:看过就是最终检查、不是盲审)**

```text
ars-reviewer — target venue: <venue year>, paper: ./paper.tex, final review
Final pass before submission: run Phase-0, the security sprint contract, and the full five-persona panel with the venue's exact decision vocabulary. State in the record whether this session saw the review rounds in ./ars-review/: if it did, this is a final check, not a blind review. Judge the paper as it now stands, not only the items raised before.
```
🚦 **你决定**:投,或再修一轮。终审的会话看过审稿轮时,这次终审不是盲审;它的独立性来自新会话和不同的模型家族:它没写论文、没跑实验。prompt 让它自己在记录里写明看没看过审稿轮。

- **预期管理:终审可能给出 Major Revision——这不与 re-review 的 CONVERGED 矛盾。** re-review 只判冻结清单(收敛机制),
  终审是全新 7 维度全面评审(覆盖机制),会发现 round-1 从未列出的问题。处理:把它当作**新的冻结清单**跑一个
  收缩周期(Step 15 → 16 re-review → 收敛),再让 Reviewer #2 终审一次。**停止规则**:收敛后的全新终审最多两次;
  若第二次仍产生**不同种类**的新 must-fix,视为审稿人方差而非论文缺陷——参考一份独立意见(通用专业意见 prompt),由你决定是否投稿。真实 PC 也互不一致;
  两个 Accept 级判定 + 一个异议是正常可投状态。用 Step 15 提示词读取新轮次,并按「覆盖缺口 /
  重提已解决项 / 重提有意重定范围项」分类后再决定修哪些、驳哪些。

---

**Step 17.2 投稿前完整性审计 + artifact 打包(两个交付物:论文 和 代码;独立核查从干净检出重跑)**

```text
Run the pre-submission 4-check audit from research_integrity_protocol.md §3 and write the result to ./ledger/audit.md: (1) score re-verification — from a clean checkout of the artifact, run its own scripts and confirm every number in ./paper.tex reproduces; (2) specification compliance — the code obeys the task rules and the threat model as stated; (3) reference verification — every citation exists and every CVE / ATT&CK id resolves; (4) method-code alignment — compare the Method section against the code and list every mismatch. Then package the artifact: code as run, scripts that regenerate every table and figure from the raw outputs, a README with exact commands and environment, anonymized for double-blind review. Report PASS/FAIL per check; do not fix silently — list what failed.
```
独立核查(新会话):从干净检出把 4 项审计重跑一遍(通用核查 prompt,`<item>` = "Reproducibility")。
🚦 任何一项 FAIL 都先修再投。📄 `ledger/audit.md` + 打包好的 artifact 目录。

**Step 17.5 每轮评审 / 投稿决定后:蒸馏经验(L2 retrospective)**

```text
Run the S8.5 retrospective: distill this review round / decision into
knowledge_notes/<project>.md — framing that survived at which venue, which
rejection anchor fired, what was ruled out and why — and PROPOSE (do not
auto-apply) a knowledge_index edit. Mark it provisional. Also run the
integrity self-audit (research_integrity_protocol.md §3): did any number come
from a best single run instead of the seed distribution? any tuning on the
reported test set? any held-out/test-data use left undisclosed? does the
released artifact match the paper's method? Record any near-miss.
```

- 📄 `knowledge_notes/<项目>.md` + 提议的 knowledge_index 增补(交你审,不自动写)
- 意义:你每篇论文学到的东西(哪个 framing 在 NDSS 活下来、哪条 anchor 触发)沉淀进活知识层,下一篇更准。单项目=假设,第二个项目确认才升为定律。

## 阶段 E · 投稿与真实评审(Step 18–19)

**Step 18 投稿规划(独立核对截稿日期)**

```text
Plan my submission to <venue>: which cycle, deadline only from deadlines_current.md (refresh if stale), a work-back schedule, and the submission-logistics checklist for this venue (registration freeze, per-author cap, per-author attestations, artifact deadline). Write it to ./reviews/submission_plan.md.
```
独立核对(新会话):计划里的每个日期都和 `security-track/references/deadlines_current.md` 一致(Fetched 超过 7 天先刷新再核对)。
🚦 **你决定**:投哪轮。

**Step 19 真实审稿意见到达**

revision coach(rebuttal 草稿另在新会话里审):

```text
ars-revision-coach — venue: <venue year>, decision: <decision tier>
<paste the decision letter verbatim>
Produce the Revision Roadmap and the response-package structure for this venue's decision tier (verbatim criteria + change list + per-criterion mapping + diff), plus a work-back schedule against the resubmission window.
```
rebuttal 草稿写好后,在新会话里:`ars-rebuttal-audit — venue: <venue year>` + 意见 + 草稿(venue 硬规则:S&P 500 词、禁未经要求的新材料)。多轮机制细节见 `major_revision_playbook.md`。

---

## 随手工具(不走全流程时)

| 需要 | 用法 |
|---|---|
| 精读单篇论文(非综述) | `Peruse this paper: <path> — full single-paper dissection` |
| 快速三维扫一批论文 | `ars-3w <主题>`(WHY/HOW/WHAT 筛选) |
| 查某子领域的审稿门槛 | 直接问「NDSS 对 side-channel 论文的评估门槛」(读 knowledge_index) |
| 只查截稿/选会 | 直接问(日历自动刷新,>7 天先重拉;日期对照 `deadlines_current.md` 核对) |
| 改方法时防"偷梁换柱" | 自动触发:改进/替换方法时走 method_change_provenance(剥名搜先例→RENAME 判定;每次改动独立核查,见 Step 11) |
| 自检 skill 是否完好 | `bash security-track/tests/run_all_checks.sh`(behavior + workspace + knowledge 三项静态校验) |

## 冷启动与维护

- **冷启动**:任何工具从流程中段开新会话时,若项目目录有锚文件(Step 0.2)则自动加载 skill;否则首条消息显式调用——Claude `/academic-research-skills:security-track <request>`,Codex `$security-track <request>`,opencode 用任一 `ars-*` 别名开场。
- **更新(skill 每次改动后,三边一起做)**:
  - Claude Code:`/plugin update academic-research-skills`(物化拷贝,需手动刷新)
  - Codex:`codex plugin marketplace upgrade ars-codex && codex plugin add ars-codex@ars-codex`(同上)。**注意**:上游插件版本号(0.1.24)由 upstream 拥有,我们不 bump(bump 会破坏零冲突同步)。若 upgrade 后仍是旧内容(security-track 改动没生效),强制清缓存重装:`rm -rf ~/.codex/plugins/cache/ars-codex && codex plugin marketplace upgrade ars-codex && codex plugin add ars-codex@ars-codex`
  - opencode:**无需操作**——symlink 直读 fork,`git pull` 后即最新
  三个安装是三份独立拷贝;只更新一边会造成各 agent 跑在不同版本的协议上。
  上游更新(2026-10-06 起不再合并,只审阅后移植):在 `dev` 上运行 `git upstream-review`,列出上次审阅之后的上游改动和文件。逐项决定:移植 / 改写后移植 / 不要(写明原因);手工移植后跑 `bash security-track/tests/run_all_checks.sh` 和 `compare_upstream_lints.sh`,把结论写进 `UPSTREAM.md` 的审阅记录,并更新「上次审阅的上游提交」。截稿日历照旧按 >7 天规则自动刷新。
  最后 `git push origin dev`,并按上面的「更新」把三个工具刷新一遍。
- **CI 邮件** = 上游质量门在审我们的定制,按报错修。
