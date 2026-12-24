# 发布指南

[English](publishing-guide.md) | 简体中文

本仓库在同一棵源码树里提供两个版本：**Qoder CN 插件**与 **DeepSeek Harness（DSH）bundle**。发布时请让两个版本保持相同版本号，并确保两份 README 与实际功能一致。

---

## 1. 发布前检查

1. **版本号同步**：同时更新 `.qoder-plugin/plugin.json` 的 `version` 与 `package.json` 的 `version`。当前发布版本：**0.2.0**。
2. **聚焦核心流程**：两个版本都只包含一个技能（`four-step`）与三个核心角色（检索助手、2 号执行、3 号审查）。回退在主技能内处理。不要重新加回已移除的独立审查/回退/复盘技能。
3. **文档一致**：`README.md`（英文）与 `README.zh.md`（中文）必须描述相同的功能、限制与版本差异。包简介与 GitHub 仓库简介使用英文。
4. **敏感信息检查**：不得包含 API 密钥、账号信息、本机绝对路径或个人文件。`LICENSE` 保持 MIT。
5. **校验清单文件**：
   - `.qoder-plugin/plugin.json`：JSON 合法；`skills` 指向 `./skills`；`skills/four-step/SKILL.md` 的 `name`、`description` frontmatter 合法。
   - `package.json`：JSON 合法；`dsh.bundle.patch` 指向 `./cordis.patch.yml`；`files` 覆盖 `cordis.patch.yml`、`dsh`、`locale/*.json`、`icon.svg`、`README.md`、`README.zh.md`、`LICENSE`；`engines.dsh` 与实际验证过的 DSH 版本匹配。
   - `cordis.patch.yml`：包含四个 preset 声明（`four-step`、`four-step-executor`、`four-step-reviewer`、`four-step-researcher`）与三个固定子代理工具。

---

## 2. Qoder CN 插件版

### ZIP 包内容（根目录）

应包含：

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

排除 `.git/`、缓存与临时文件。DSH 专用文件（`package.json`、`cordis.patch.yml`、`dsh/`、`locale/`、`icon.svg`、`docs/`）不需要放进 Qoder ZIP；仓库本身可以同时包含两个版本。

### 发布

1. 确认 ZIP 根目录直接是 `.qoder-plugin/plugin.json`（不能多套一层文件夹）。
2. 打开 Qoder CN 发布中心，或客户端里的 **扩展（Extensions）→ 插件（Plugins）→ 添加插件（Add Plugins）→ 发布到公开市场（Publish to Public Marketplace）**。
3. 上传 ZIP，核对平台解析结果：
   - 插件名 `four-step-workflow`、显示名「四步式工作流」、版本 **0.2.0**；
   - **一个**技能：`four-step`；
   - **三个**原生子代理：`four-step-executor`、`four-step-reviewer`、`four-step-researcher`。
4. 按当前 README 撰写市场文案：四步循环、人工确认点、本地 Git 存档、一个技能 + 三个子代理。不要宣称包含独立审查、回退或复盘技能。
5. 设为免费/开源，许可证选 MIT，填入 GitHub 仓库链接，提交审核。

> 0.2.0 有意只保留一个技能。如果 Qoder 当前的市场规则要求不同的打包形态，可以按规则改以 skill 形式发布或按平台最新规则处理；不要为了旧的多技能插件上架规则重新加回已退役的配套技能。

---

## 3. DeepSeek Harness bundle 版

DSH 版是纯配置 bundle（清单 + YAML patch + 技能文件 + 元数据），不需要构建步骤或额外依赖。

### 包内容

由 `package.json` 的 `files` 控制：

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

`package.json` 还导出 `./package.json`、`./locale/*.json` 与 `./icon`。技能目录通过当前 DSH profile 中已安装的包解析，因此请保留包内的 `dsh/skills/`。

### 本地验证

1. 从仓库目录安装：
   - Desktop app：**Plugins（插件）→ Add plugin → local directory**（不要用 CLI 插件命令修改 desktop profile）；或
   - 其它 profile：`dsh plugin --profile <name> add <本仓库绝对路径>`。
2. 用验证过的版本启动 DSH（本次发布为 **0.3.0-rc.5**）。插件页应显示 **四步研发**。
3. 新建会话检查：
   - 模式选择器列出「四步研发」与三个内部角色 preset；
   - 选中「四步研发」即可工作，不需要触发词；
   - `skills/list`（或技能目录）里包含本 bundle 的 `four-step`，且没有已移除的独立技能；
   - 1 号主对话只暴露收窄后的工具集，各角色 preset 暴露各自工具；
   - 3 号审查与检索助手的工具列表里**没有** `write`、`edit`、`apply_patch`。
4. 真实运行：在「四步研发」里发一句短提示，确认 1 号加载 `four-step` 技能并按四步流程开场。验证角色递归时，角色预设的 `subagent` 工具应能派生同角色助手，深度上限为 2。

### 发布方式

- 公开 GitHub 仓库已足够让用户通过 **Plugins → Add plugin** 或 `dsh plugin add <path/git spec>` 安装。
- 如需发布到 npm，使用 `package.json` 中的 scoped 包名（`@lijiawei255/dsh-plugin-four-step-workflow`），并检查打包清单（`npm pack --dry-run` 或 `pnpm pack --dry-run`）。不要在 DSH profile 目录里执行发布。
- 更新 GitHub 仓库的 About 简介（仅英文）与 topics（加入 `deepseek-harness`、`dsh`、`dsh-plugin`，保留 `qoder`、`qoder-plugin`）。

---

## 4. 发布与版本迭代

1. 完成上述检查，保持两份 README 同步。
2. 用清晰的提交信息提交并推送到默认分支（本仓库是 `master`）；不要强推。
3. 可按需打标签（例如 `v0.2.0`）。Qoder 插件版本与 DSH 包版本应和标签一致。
4. 发布后，在全新会话里分别确认 Qoder 市场条目与 DSH 安装效果。

---

## 5. 许可证

MIT。原作者：李嘉维（Jiawei Li）。
