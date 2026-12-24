# Release and Publishing Guide

English | [简体中文](publishing-guide.zh.md)

This repository ships two editions from one tree: a **Qoder CN plugin** and a **DeepSeek Harness (DSH) bundle**. Release them with the same version number and make sure both README files stay accurate.

---

## 1. Pre-release checklist

1. **Keep versions in sync.** Update both `.qoder-plugin/plugin.json` (`version`) and `package.json` (`version`). Current release: **0.2.0**.
2. **Keep the package focused on the core workflow.** Both editions ship one skill (`four-step`) plus the three core roles (researcher, Worker 2, Critic 3). Rollback is handled inside the main skill. Do not re-add the retired standalone review/rollback/retrospective skills.
3. **Check documentation.** `README.md` (English) and `README.zh.md` (Chinese) must describe the same features, limitations and edition differences. Package descriptions and the GitHub About text are English only.
4. **Check for leaks.** No API keys, account details, absolute local paths or personal files. `LICENSE` stays MIT.
5. **Validate manifests.**
   - `.qoder-plugin/plugin.json`: valid JSON; `skills` points to `./skills`; `skills/four-step/SKILL.md` has valid `name` and `description` frontmatter.
   - `package.json`: valid JSON; `dsh.bundle.patch` points to `./cordis.patch.yml`; `files` covers `cordis.patch.yml`, `dsh`, `locale/*.json`, `icon.svg`, `README.md`, `README.zh.md`, `LICENSE`; `engines.dsh` matches the DSH version you tested.
   - `cordis.patch.yml`: four preset declarations (`four-step`, `four-step-executor`, `four-step-reviewer`, `four-step-researcher`) and three fixed subagent tools.

---

## 2. Qoder CN plugin edition

### Package contents (ZIP root)

Include:

```text
.qoder-plugin/plugin.json
skills/four-step/SKILL.md
skills/four-step/references/advisor-protocol.md
skills/four-step/references/templates.md
agents/four-step-executor.md
agents/four-step-reviewer.md
agents/four-step-researcher.md
README.md
README.zh.md
LICENSE
```

Exclude `.git/`, caches and temporary files. DSH-only files (`package.json`, `cordis.patch.yml`, `dsh/`, `locale/`, `icon.svg`, `docs/`) do not need to be in the Qoder ZIP; the repository itself can contain both editions.

### Publish

1. Confirm the ZIP root contains `.qoder-plugin/plugin.json` directly (no extra top-level folder).
2. Open the Qoder CN publish center or **Extensions → Plugins → Add Plugins → Publish to Public Marketplace**.
3. Upload the ZIP. Check that the platform parses:
   - plugin name `four-step-workflow`, display name 四步式工作流, version **0.2.0**;
   - **one** skill: `four-step`;
   - **three** native subagents: `four-step-executor`, `four-step-reviewer`, `four-step-researcher`.
4. Write marketplace copy from the current README: four-step loop, human confirmation gate, local Git checkpoints, one skill + three subagents. Do not claim standalone review, rollback or retrospective skills.
5. Set the listing to free/open source, license MIT, add the GitHub repository link, and submit for review.

> 0.2.0 intentionally contains a single skill. If Qoder's current marketplace policy requires a different package shape, publish it as a skill or follow the marketplace's current rules; do not re-add retired companion skills just to satisfy an old plugin-listing rule.

---

## 3. DeepSeek Harness bundle edition

The DSH edition is a configuration-only bundle (manifest + YAML patch + skill files + metadata); it needs no build step or dependencies.

### Package contents

Driven by `package.json` `files`:

```text
package.json
cordis.patch.yml
dsh/skills/four-step/SKILL.md
dsh/skills/four-step/references/advisor-protocol.md
dsh/skills/four-step/references/templates.md
locale/en.json
locale/zh.json
icon.svg
README.md
README.zh.md
LICENSE
```

`package.json` also exports `./package.json`, `./locale/*.json` and `./icon`. The skill directory is resolved from the installed package through the current DSH profile, so keep `dsh/skills/` in the package.

### Verify locally

1. Install from the repository directory:
   - Desktop app: **Plugins → Add plugin → local directory** (do not edit the desktop profile with CLI plugin commands), or
   - other profiles: `dsh plugin --profile <name> add <absolute repo path>`.
2. Start DSH with the tested version (**0.3.0-rc.5** at release time). The Plugins page should show **四步研发**.
3. Create a **new session** and check:
   - the mode picker lists 四步研发 plus the three internal role presets;
   - choosing 四步研发 works and does not require a trigger phrase;
   - `skills/list` (or the skill catalog) contains `four-step` from this bundle, and no retired standalone skills;
   - the lead conversation exposes only the narrowed tool set, while role presets expose their own tools;
   - Critic 3 and Researcher tool lists contain **no** `write`, `edit` or `apply_patch`.
4. For a real run: send a short prompt in 四步研发 and confirm the lead loads the `four-step` skill and opens the four-step workflow. For role recursion, the role presets' `subagent` tool spawns a same-role helper and the depth cap is 2.

### Publishing options

- The public GitHub repository is enough for users to install via **Plugins → Add plugin** or `dsh plugin add <path/git spec>`.
- If publishing to npm, use the scoped package name in `package.json` (`@lijiawei255/dsh-plugin-four-step-workflow`) and inspect the packed file list (`npm pack --dry-run` or `pnpm pack --dry-run`). Do not publish from inside the DSH profile directory.
- Update the GitHub repository About description (English only) and topics (include `deepseek-harness`, `dsh`, `dsh-plugin`, `qoder`, `qoder-plugin`).

---

## 4. Release and versioning

1. Run the checks above; keep both README files in sync.
2. Commit with a clear message and push to the default branch (`master` for this repository); do not force-push.
3. Tag the release if desired (for example `v0.2.0`). The Qoder plugin version and DSH package version should match the tag.
4. After publishing, confirm the Qoder listing and DSH install from a fresh session.

---

## 5. License

MIT. Original workflow and plugin author: Jiawei Li (李嘉维).
