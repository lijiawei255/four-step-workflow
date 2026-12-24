# Four-Step Workflow

English | [简体中文](README.zh.md)

**One core workflow, two editions:** a **Qoder CN plugin** and a **DeepSeek Harness (DSH) bundle**. Both implement the same four-step, master/subagent-isolated R&D loop: discuss and lock a design essence with the human, let an isolated **Worker 2** implement only an approved task card, have an isolated **Critic 3** review the result read-only, then let the **lead advisor** triage findings with the human. Every round is checkpointed in local Git.

> Adapted from the MIT-licensed workflow document *四步式AI工作流 (Four-Step AI Workflow)* by Jiawei Li.

---

## Two editions at a glance

| | Qoder edition | DeepSeek Harness edition |
| :-- | :-- | :-- |
| Start signal | Type **四步式** or **四步式工作流** in a chat | Pick the **四步研发** (Four-Step R&D) mode for a new session; no trigger phrase |
| Package | 1 skill (`four-step`) + 3 native subagents | 1 skill (`four-step`) + 4 Agent Presets (1 user-facing mode + 3 internal role presets) + 3 fixed subagent tools |
| Entry files | `.qoder-plugin/plugin.json`, `skills/four-step/`, `agents/` | `package.json`, `cordis.patch.yml`, `dsh/skills/four-step/`, `locale/`, `icon.svg` |
| User interface | Qoder CN with plugin subagent support | DSH 0.3.0-rc.5: Desktop app and Web GUI |
| Standalone companion skills | Not included | Not included |

Both editions ship only the core workflow. Earlier standalone review/rollback/retrospective skills were removed in 0.2.0; **rollback remains available inside the core loop** when the human asks to return to a previous round.

---

## What it solves

- **Single-window tunnel vision** — a long chat gets polluted by tool output; fixing one thing breaks another, and a capable model starts adding unrequested complexity.
- **Automatic multi-agent chatter without a brake** — a critic that always gets the last word pushes the implementer into over-engineered consensus.
- **Averaging pressure against unusual ideas** — AI either talks the user back to the mainstream or agrees without evidence.

The workflow answers with **context isolation + role separation + a locked essence + human confirmation gates**.

---

## Roles

| Role | What it does | Context and tools |
| :-- | :-- | :-- |
| **Human** | Gives intuition and direction; locks or changes the essence; approves each execution; decides wrap-up and rollback | — |
| **Lead advisor (1 号)** | Discusses the problem, writes the essence, task cards and review prompts, dispatches roles, triages review findings and maintains the `四步式/` archive | Stays in the main conversation. Reads/writes only `四步式/`. At most 2 light web lookups per user turn; heavy research goes to the researcher. Does not edit project code. |
| **Researcher** | Multi-source research, calculations and verification; returns a compact brief (≤30 lines) | Fresh context every dispatch. Read-only on project files; can spawn same-role helpers. |
| **Worker 2 (2 号执行)** | Implements exactly the approved task card, runs verification, makes two local Git commits, returns an execution report | Fresh context every dispatch. Full file/shell tools; can spawn same-role helpers. |
| **Critic 3 (3 号审查)** | Audits the current system against the locked essence, not just the diff; returns findings with evidence and severity | Fresh context every dispatch. Read-only on project files; can spawn same-role helpers for read-only investigation. |

### Can Worker 2 and Critic 3 spawn their own subagents?

**Yes — in both editions.** This is how a role parallelizes independent pieces of a large task.

- **Qoder:** the executor, critic and researcher subagents inherit the session tools and may spawn child subagents themselves; the role manual requires them to collect and own the final report.
- **DSH:** each role preset mounts its own `subagent` tool. A child inherits the **same role preset** with a **fresh context**, so a helper of Worker 2 can also implement, and a helper of Critic 3 remains in the read-only reviewer role. The DSH delegation depth is capped at **2**: Lead (level 0) → role (level 1) → helper (level 2). Helpers at level 2 cannot spawn further. The spawning role collects the helpers' results and writes the final report; helper process noise does not return to the lead conversation.

---

## The four-step loop

1. **Discuss** — the human brings an intuition or pain point; the lead advisor listens, asks focused questions, estimates, compares alternatives and keeps a Pareto view of goals and hard constraints. When the plan converges, the lead shows a one-page essence draft. Only explicit human approval locks `四步式/essence.md` as v1.
2. **Execute (human approval required)** — the lead writes `四步式/rounds/R{n}-exec.md` and shows a short task-card summary: what changes, what stays untouched, how it will be verified, risks. After the human approves, Worker 2 is dispatched with that task card.
3. **Review (automatic)** — when Worker 2 reports back, the lead writes `R{n}-review.md` and dispatches Critic 3 without asking the human again. The review prompt is non-leading, sets the locked essence as the ruler and requires a read-only full-system audit.
4. **Triage** — the lead classifies every finding as **accept / reject (one-line reason) / needs your decision**, updates `state.md` and `R{n}-decision.md`, and reports back. The human decides whether another round is worth it.

The essence is the single source of truth. It cannot be silently edited; changes go through a versioned proposal approved by the human. Rejected suggestions are recorded so later rounds do not revive them.

**Local Git only.** Each round Worker 2 makes up to two local commits: code (`四步式 R{n}: …`) and archive (`四步式 档案 R{n}`). Nothing is pushed, no PR is created and history is never rewritten. Rollback to round N is handled inside the core loop: the lead checks hashes in `state.md`, explains the impact, asks for confirmation, writes `R{n}-rollback.md` and dispatches Worker 2 to revert locally (preferring `git revert`; archive history is kept unless the human asks to roll it back too).

---

## Core artifacts: the `四步式/` directory

```text
四步式/
├── essence.md              # locked design essence + change log (created only after human approval)
├── state.md                # goal axes, hard constraints, decisions, rejected suggestions, round index, open assumptions
├── archive/                # optional: old archive moved here when starting a new project in the same folder
└── rounds/
    ├── R01-exec.md         # task card written by the lead
    ├── R01-exec-report.md  # Worker 2's final report, archived verbatim
    ├── R01-review.md       # non-leading review prompt written by the lead
    ├── R01-review-report.md# Critic 3's final report, archived verbatim
    ├── R01-decision.md     # per-finding triage and human decision
    └── R01-rollback.md     # only when a local rollback is requested
```

The archive is plain Markdown and Git-tracked, so a project can switch between the Qoder and DSH editions without losing continuity.

---

## Qoder edition

### Install

- From the Qoder CN plugin market (search **四步式工作流**), or install a local ZIP whose root contains `.qoder-plugin/plugin.json`.
- Requires a Qoder CN version that supports plugin subagents. Reload/restart Qoder after enabling so the skill and three subagents are discovered.

### Use

1. Open a new chat in the project.
2. Start with the trigger phrase, for example:

   ```text
   四步式，我想做一个……
   ```

   Resume later with `四步式 继续`. The trigger is strict: a message without **四步式** or **四步式工作流** does not start the workflow; generic "review this project" chatter stays normal conversation. Do not start the workflow when only discussing or editing the workflow documentation itself.
3. Follow the lead's questions and approval gates. After two reports, the lead gives a compact round summary and the next recommendation.
4. Pause with “先停一下”. To wrap up, say “就这样收尾” or “退出四步式”; the lead dispatches Worker 2 for a final archive commit and summarises results.
5. To roll back, say `四步式 回退到第 N 轮`; the main skill handles it inside the workflow (no separate rollback skill is needed).

**Connectors and tools.** Install MCP connectors once in Qoder (user or project level); Worker 2, Critic 3 and the researcher inherit the session tools. Task cards can name a connector; reports mention what was used. The plugin bundles no connector configuration and no credentials.

---

## DeepSeek Harness edition

### What it adds

A DSH bundle that registers four Agent Presets:

| Display name | Preset id | Purpose |
| :-- | :-- | :-- |
| **四步研发** | `four-step` | The mode you select. Lead advisor persona + DSH-adapted `four-step` skill + three fixed role tools. |
| 四步执行（2 号） | `four-step-executor` | Internal role dispatched through `four_step_executor`. |
| 四步审查（3 号） | `four-step-reviewer` | Internal role dispatched through `four_step_reviewer`. |
| 四步检索（检索助手） | `four-step-researcher` | Internal role dispatched through `four_step_researcher`. |

The three internal presets appear in the mode picker because DSH lists every registered preset. **Normally you only choose 四步研发**; the lead dispatches the other three automatically. Disabling or removing the bundle removes all four presets and leaves other modes untouched.

### Install

- **Desktop app:** open **Plugins → Add plugin → local directory**, choose this repository directory (the one containing `package.json`), and enable it. Do not edit the desktop profile through CLI plugin commands; the Electron app manages it.
- **Web CLI / other profiles:** `dsh plugin --profile <name> add <absolute path to this repository>` and start that profile normally.
- Tested with DSH **0.3.0-rc.5** (Desktop app and Web GUI). `package.json` declares `engines.dsh: "^0.3.0-rc.5"`.

### Use

1. Start a **new session** and pick **四步研发** in the mode selector. Optionally set it as the default new-session mode in Settings.
2. Speak your intuition or pain point directly. **No trigger phrase is needed** — selecting the mode is the start signal. The lead first loads the `four-step` skill and then opens the workflow with a short greeting.
3. Confirm the essence and each task card. After your approval the lead calls `four_step_executor`, ends its turn and waits for the completion notice. When Worker 2 finishes, the lead writes the review prompt and calls `four_step_reviewer`, then triages the findings and returns to you.
4. Resume in the same mode and project by opening a new session and saying “继续”; if `四步式/state.md` exists, the lead reads it and `essence.md` first. To pause, say “先停一下”. To finish, say “收尾/结束/就这样”; Worker 2 makes the final archive commit.
5. The mode is fixed for the session once its first turn starts. To go back to ordinary coding, start a new session in Standard (or another) mode. The archive stays in the project root and can be resumed later in a new 四步研发 session.
6. To roll back, say “回退到第 N 轮” inside the workflow. It is part of the main loop; there are no standalone review, rollback or retrospective skills.

### DSH roles and isolation

- **Lead advisor tool surface is narrowed** through a preset-scoped native-tool allowlist: `read`, `read_image`, `write`, `edit`, `apply_patch`, `glob`, `grep`, `web_search`, `web_fetch`, `skill`, the three `four_step_*` role tools, and `list_agents` / `send_message` / `wait_agent`. There is no shell, CUA, terminal or MCP tool in the lead's catalog. `glob`/`grep` and file writes are meant only for `四步式/`; DSH file tools are not path-scoped, so that boundary is enforced by the persona and skill manual, not by the sandbox.
- **Worker 2** gets full file, shell, job, host-visible and MCP tools, plus a `subagent` tool for same-role helpers.
- **Critic 3 and the researcher** do **not** mount `write`, `edit` or `apply_patch`. That is a hard tool-level restriction. They still keep shell, host-level tools and MCP connectors for read-only verification and calculations; DSH sandbox/approval settings are per session, not per subagent, so read-only use of those tools relies on the role persona, the review prompt and your session permission choice. This is not an absolute sandbox.
- **Connector inheritance:** host-visible MCP connectors and host tools are available to the role presets, not to the lead. Put connector work in task cards for the researcher, Worker 2 or Critic 3. The bundle ships no connector configuration.
- **Model:** role subagents inherit the parent session's model; per-role model selection is not exposed in this version (switch the model for the session as a whole).
- **Recursive delegation:** each role's `subagent` tool uses the same role preset for its children and sets `maxDepth: 2`, allowing role → helper but no deeper nesting.

### Files

```text
package.json             # DSH bundle manifest (version, engines.dsh, files, exports, locale/icon)
cordis.patch.yml         # 4 presets: four-step + three role presets and their tools/personas
dsh/skills/four-step/    # DSH-adapted skill manual, advisor protocol and templates (one skill only)
locale/{en,zh}.json      # Plugins page title/description
icon.svg                 # four-node cycle icon
```

The Qoder files live in the same repository and do not interfere with DSH installation: `.qoder-plugin/plugin.json`, `skills/four-step/`, `agents/`. The two editions keep adapted skill texts in their own directories: Qoder still uses the strict **四步式** trigger; DSH is activated by its preset and uses `four_step_*` role tools.

---

## Known limitations

- **Qoder lead isolation is rule-based + outsourcing**, not a platform lock: the main chat still has the default tool set and is instructed to touch only `四步式/`. Critic 3's own edit tools are disabled by the plugin, but its spawned children are governed by prompt rules and session permission confirmation. Connector inheritance depends on the Qoder version. Subagents inherit the session model by default. The main conversation still spends context on 1号 reasoning; one project per conversation is recommended.
- **DSH:** the lead's file tools cannot be restricted to a path (rule-based); Critic 3 and the researcher retain shell/host/MCP tools for verification (rule-based read-only); mode is fixed per session after its first turn; the three role presets show up in the mode picker; role subagents inherit the session model.
- **Both editions:** the plugin bundles no accounts, API keys or connector configuration. The workflow's Git commits are local only unless the human explicitly asks for something else.
- No standalone review, rollback or retrospective skills are included in 0.2.0; rollback remains inside the main loop.

---

## Repository layout

```text
.qoder-plugin/plugin.json      Qoder plugin manifest and marketplace copy
skills/four-step/              Qoder skill: SKILL.md + references/
agents/                        Qoder subagents: executor, reviewer, researcher
package.json                   DSH bundle manifest
cordis.patch.yml               DSH Agent Presets and role tools
dsh/skills/four-step/          DSH-adapted skill: SKILL.md + references/
locale/en.json, zh.json        DSH Plugins page metadata
icon.svg                       DSH bundle icon
docs/publishing-guide.md       Release guide (English)
docs/publishing-guide.zh.md    Release guide (中文)
README.md                      Documentation (English)
README.zh.md                   Documentation (中文)
LICENSE                        MIT
```

The Qoder skill bodies and DSH skill bodies are currently written in Chinese; the repository documentation is bilingual.

---

## License

MIT — see [LICENSE](LICENSE). Original workflow and plugin author: Jiawei Li (李嘉维).
