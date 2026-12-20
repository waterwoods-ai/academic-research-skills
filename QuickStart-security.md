# QuickStart — 安全顶会研究,5 分钟上手

> 一页纸让你跑起来。完整 19 步分步指南见 [`HOWTO.md`](HOWTO.md)。
> 一条流程,一个 agent 就能跑完。凡是"独立核查"的步骤,都换一个新会话、只给它文件,有条件就换不同的模型家族;谁也不核查自己刚产出的东西。只有一个工具也能用(见文末)。

---

## 一次性设置(做一次,之后不用管)

**1. 装 skill**
- Claude Code:`/plugin marketplace add waterwoods-ai/academic-research-skills` → `/plugin install academic-research-skills@academic-research-skills`
- Codex:`codex plugin marketplace add waterwoods-ai/academic-research-skills-codex --ref dev` → `codex plugin add ars-codex@ars-codex`
- opencode:把 fork 的 6 个 skill(5 个 ARS / security-track + `novelty-engine`)symlink 进 `~/.claude/skills/`(见 HOWTO Step 0.1)

**2. 建项目 + 锚文件**(让 skill 在你论文目录里确定性加载)
```bash
mkdir my-paper && cd my-paper
cp security-track/templates/project-anchor-CLAUDE.md ./CLAUDE.md   # Claude 读
cp security-track/templates/project-anchor-AGENTS.md ./AGENTS.md   # Codex/opencode 读
# 编辑两个文件,填三行:target venue / 当前阶段 / 论文路径
```

**3. 冒烟测试**(在项目目录里问一句,验证 skill 生效)
```text
What is the NDSS Major Revision process, and which Big-4 venues still have one?
```
答对要点(只有 NDSS 还有 Major Revision;S&P 2024 起 Accept/Reject;USENIX '26 取消)= 就绪。

---

## 最短可用路径(照抄即可,`<venue>` 换成如 `NDSS 2027`)

| 你在做什么 | 复制这段(前缀:Claude 用 `/ars-`,Codex/opencode 用裸别名) |
|---|---|
| **研究总体规划** 🚦 | `As my research advisor, write ./research_plan.md …`(HOWTO Step 0.5;独立核查后拆成子计划 `subplans/`;确定 RQ 后 Step 4.5 再修订) |
| **还没有题目** | `find-research-topic <大方向>`(HOWTO Step 1a,仅 Claude Code;从高引论文和反对它们的论文出发,画出争议点和共识,再切分出 3–7 个候选题目;论文和 LEAD gap 直接写进 `literature.md` / `gap_registry.md`) |
| **找课题** | `ars-lit-review <你的方向>, ensure broad coverage`(Step 1b;有 1a 的文件就从它们接着做,否则 ARS 自己检索) |
| **新题目 / 转向(任何实验代码之前)** 🚦 | `Run the Day-0 stop-loss gate (security-track day0_stop_loss_gate.md) on this topic: …`(HOWTO Day-0;约两小时;卡片 PASS 之前不写实验代码、不拉镜像、不编译、不下载数据;转向要重新写卡) |
| **定课题** 🚦 | `Verify the research topic viability (go/no-go): <RQ>` |
| **从零提方法** | `Run novelty-engine candidate generation for the RQ in ./research_question.md`(三条生成路线:假设、基线局限、观察;最多留 3 个候选;完整 prompt 见 HOWTO Step 5a → 5b 候选卡 → 7.5 筛选选定 1 个) |
| **评自己的方法** | `Evaluate the novelty and contribution of my method: <描述>` |
| **查某个想法是否已发表** | `novelty-filter <基线论文>`(仅 Claude Code;只过滤、不生成) |
| **精读一篇论文** | `Peruse this paper: <path> — full single-paper dissection` |
| **设计实验** 🚦 | `Design validation experiments for this method`(新会话独立核查方法论、审过设计后你标 FROZEN) |
| **跑实验** | `Implement and run the experiments`(在 gpu1 上;运行前先在新会话独立核查代码;数字只进 `./ledger/`) |
| **写论文** | `ars-full — target venue: <venue>` |
| **写作与论证审查** | `Run the writing and argument audit (writing_argument_audit.md) on ./paper.tex …`(新会话;只诊断、不改写;写完稿之后、模拟审稿之前;HOWTO Step 13) |
| **模拟审稿** | `ars-reviewer — target venue: <venue>, paper: ./paper.tex` |
| **改完复审** | `ars-reviewer re-review`(零参数,读 `ars-review/`) |
| **对照研究标准核查项目** 🚦 | `As Reviewer #2, run the research standard check (research_standard_check.md) on this project …`(HOWTO Step 3 / Step 13:Gate 1 查设计项,开写前查全部 12 项;核心项有 0 分不放行) |
| **投稿前终审** 🚦 | `ars-reviewer — target venue: <venue>, final review`(尽量换不同的模型家族;记录里写明终审者是否看过此前的审稿轮,看过就不是盲审) |
| **投稿规划** 🚦 | `Plan my submission to <venue>` |
| **收到审稿意见** | `ars-revision-coach — venue: <venue>, decision: <判定档>` + 粘意见 |

🚦 = 你拍板的门(agent 只提名)。

---

## 五条铁律(体系替你守,你知道就好)

1. **novelty 永远 search-bounded**——"就我们检索范围内没有",不说"绝对首个"。
2. **数字只来自执行日志**(`./ledger/`)——论文里每个数不能凭空。
3. **成功标准设计时冻结**——改进只许改方法,不许挪标准(防死循环)。
4. **改方法要防偷梁换柱**——替换方法自动剥名搜先例;是 in-toto/SLSA 换名 = RENAME,不算贡献。
5. **截稿只认日历文件**——超 7 天自动重拉,绝不凭记忆报日期。

---

## 三个高频陷阱(直接抄答案)

- **S&P 判定只有 Accept/Reject**——它给你 Major Revision 就是错的(只有 NDSS 有)。
- **`ars-reviewer` 会给 Major Revision 而 re-review 给 Accept**——正常:re-review 只判冻结清单(收敛),全新评审是全面检查(覆盖)。见 HOWTO Step 17。
- **Codex 更新拿不到新内容**——上游版本号不 bump,强制清缓存:`rm -rf ~/.codex/plugins/cache/ars-codex && codex plugin marketplace upgrade ars-codex && codex plugin add ars-codex@ars-codex`。

---

## 只有一个工具?

- **只有 Claude Code**:全程都在这跑(前缀 `/ars-*`);每次核查和审稿都换新会话,投稿前终审有条件就换不同的模型家族。
- **只有 Codex**:全程裸别名(`ars-reviewer ...`,**不要加斜杠**);每次核查和审稿都换新会话,投稿前终审有条件就换不同的模型家族。

下一步:打开 [`HOWTO.md`](HOWTO.md) 看完整 19 步 + 每步的产出物和决定门。
