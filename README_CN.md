# claude-goal-prompt-builder

> **一个 Claude Skill,帮你为 Claude Code 的 `/goal` 命令写出 evaluator 真的能验证的条件。**

简体中文 · [English](./README.md)

---

Claude Code 的 [`/goal` 命令](https://code.claude.com/docs/en/goal)设置一个会话级的完成条件。每轮结束后,一个小快模型(默认 Haiku)会读对话 transcript + 你的条件,判定 yes/no。Claude 会一直工作到 evaluator 说 yes —— 适合迁移、按设计文档实现、文件尺寸预算、issue 队列清空这类跨多轮的任务。

但它有一个丑陋的失败模式:条件写得含糊,evaluator 永远没法明确 yes —— Claude 烧光 turn 预算还没完成,或者更糟,evaluator 对着拙劣的证据通道判 yes,你醒来发现工作只做了一半。

这个 skill 让那种失败模式很难触发。它带 Claude(或你自己)走一遍 **4 段解剖**(end state / proof channel / out-of-scope / bound),展平成单条 < 4000 字符的 `/goal` 条件;自动识别项目类型、读取 `CLAUDE.md` / `AGENTS.md`、在你设 goal 之前先预测 evaluator-verifiability。

> 本 skill 是 [`win4r/goal-prompt-builder`](https://github.com/win4r/goal-prompt-builder) 的 Claude `/goal` 改写版。原 skill 针对的是架构完全不同的 Codex `/goal`(5 段模板、`continuation.md` 审计 prompt、token budget)。详见[与 Codex 版的区别](#与-codex-版的区别)。

---

## TL;DR

```bash
# 安装(一次性)
curl -L -o /tmp/claude-goal-prompt-builder.skill \
  https://github.com/GreatMark/claude-goal-prompt-builder/raw/main/claude-goal-prompt-builder.skill
mkdir -p ~/.claude/skills && unzip -o /tmp/claude-goal-prompt-builder.skill -d ~/.claude/skills/

# 使用(在任何 Claude Code 会话里)
你: 帮我写一个 /goal,把 auth 模块从 passport-jwt 迁到 jose
Claude: [skill 触发,带你走 6 步,输出 paste-ready /goal 条件]
```

---

## 你拿到的

一个 `.skill` bundle,包含:

| 文件 | 用途 |
|---|---|
| `SKILL.md` | Mental model + 6 步工作流 + 硬规则 + 可选高风险模式 |
| `references/project-types.md` | Node / Python / Swift / Go / Rust / static 的默认值 —— 测试命令、transcript 陷阱、CLAUDE.md 探测问题 |
| `references/scenarios.md` | 7 个场景骨架(Migrate / Spec implementation / Split / Backlog / Refactor / Audit / Custom),全部展平成单字符串条件 |
| `references/examples.md` | 5 个端到端的输入→输出示例 |

---

## 为什么需要这个

Claude 的 `/goal` evaluator(默认 Haiku)读的是**对话 transcript**,不是 prompt 结构。它**不能调用工具**。所以唯一值得写的条件,是**真值能在 transcript 里直接看到**的那种:

- `npm test 退出 0,summary 显示 0 failures` —— 好,运行输出落进 transcript
- `代码干净、设计优秀` —— 烂,evaluator 没法从 transcript 判定

大多数用户写的条件长这样:

```
/goal 修好所有 flaky 测试,把代码库收拾干净
```

Evaluator 没法对"所有"或"收拾干净"判 yes/no —— 要么让 Claude 永远跑下去(没设 bound),要么对"测试通过"这种含混的证据放行(可能意味着"我把失败的测试删了")。怎么走都是输。

这个 skill 存在的意义,是确保你生成的每一个 `/goal` 都有 evaluator 能真的验证的结构。

---

## skill 做什么

被触发时,Claude 走 6 步:

1. **选交互模式** —— 询问式 / 全描述式 / 混合式(默认)
2. **自动识别项目类型** —— 看 `package.json` / `Cargo.toml` / `*.xcodeproj` 等,或抓 repo URL。读 `CLAUDE.md` / `AGENTS.md`(如果有)。
3. **选场景模板** —— 7 种(A-D 对齐 Claude 官方文档列出的 4 个 canonical use case:Migrate / Spec implementation / Split / Backlog;E-G 覆盖 Refactor / Audit / Custom)
4. **收集 4 段** —— End state / Proof channel / Out-of-scope / Bound
5. **预测 evaluator-verifiability** —— 内部评分;任何一段过于模糊就拒绝渲染
6. **渲染** —— 可复制粘贴的 `/goal` 条件(< 4000 字符)+ 关键设计选择简述 + auto/headless 搭配建议

输出长这样:

```
/goal <End state — 完成时什么为真>。

How to prove it (post in each turn):
  - <命令 1 + 期待的输出>
  - <证据 2(文件存在 / 计数 / git status / 队列长度)>
  - <证据 3>

Do not modify:
  - <out-of-scope 路径 / 模块 / 扩展名>
  - <CLAUDE.md 硬规则>

Stop after <N> turns or <T> hours, whichever first; 停止前的最后一轮用纯文本总结 blocker。
```

---

## 安装

### 方式 1:一行安装

```bash
curl -L -o /tmp/claude-goal-prompt-builder.skill \
  https://github.com/GreatMark/claude-goal-prompt-builder/raw/main/claude-goal-prompt-builder.skill
mkdir -p ~/.claude/skills
unzip -o /tmp/claude-goal-prompt-builder.skill -d ~/.claude/skills/
rm /tmp/claude-goal-prompt-builder.skill
```

### 方式 2:克隆 + symlink

```bash
git clone https://github.com/GreatMark/claude-goal-prompt-builder.git
ln -s "$(pwd)/claude-goal-prompt-builder/claude-goal-prompt-builder" \
  ~/.claude/skills/claude-goal-prompt-builder
```

### 方式 3:手动复制

```bash
git clone https://github.com/GreatMark/claude-goal-prompt-builder.git
cp -r claude-goal-prompt-builder/claude-goal-prompt-builder ~/.claude/skills/
```

---

## 使用示例

### 触发短语

下面任何一个都能触发:

- "帮我写一个 /goal,把 auth 模块重构一下"
- "设计一个 /goal,让 Claude 一直跑到 migration 测试通过"
- "review 一下我写的这个 /goal 条件,evaluator 友好吗"
- "做一个 /goal 清空 bug 队列"
- "/goal vs /loop vs Stop hook —— 这种场景用哪个"

### 完整流程

```
你: 我想要一个 /goal,把 src/auth/* 从 passport-jwt 迁到 jose。

Claude: [Step 0: 模式]
你希望用哪种方式生成 /goal？
- A. 询问式
- B. 全描述式
- C. 混合式（默认）

你: C

Claude: [Step 1: 项目检测]
检测到 Node/TypeScript 项目（package.json + AGENTS.md，conventional-commits）。

[Step 2: 场景]
看起来是 Migrate（A）。确认？

你: 对

Claude: [Step 3a: end state]
端到端测试通过就算完成 —— 给我精确的测试命令？

你: npm test -- tests/auth

Claude: [Step 3b-3d 合批]
再确认几件事：
- Out of scope: db schema, migrations/, anything outside src/auth/?
- Bound: 30 turns 或 4 小时 OK？

你: 都 OK

Claude: [Step 5: 渲染]

/goal Every call site of `passport-jwt` under src/auth/ is migrated to `jose`, and `npm test -- tests/auth` exits 0 with zero failures and zero skips.

How to prove it (post in each turn):
  - `git grep -n 'passport-jwt' -- 'src/auth/*'` should output nothing.
  - `npm test -- tests/auth` exit code, plus the final summary line.
  - `npx tsc --noEmit` exit code, plus the final summary line.
  - `git status --short` so the changed-files list is visible.

Do not modify:
  - db schema, migrations/, anything outside src/auth/ or tests/auth/.
  - existing tests beyond updating imports / types for the new API; no `.skip` / `.todo`.
  - package.json `dependencies` beyond removing `passport-jwt` and adding `jose`.

Stop after 30 turns or 4 hours, whichever first. In the final turn before stopping, paste `git diff --stat` and a one-paragraph blocker summary.

Length: ~870 / 4000.

搭配: auto mode (`/auto on`) 适合无人值守跑。

关键设计选择:
- `git grep` 旧 import 名是"every call site migrated"最干净的 evaluator-visible 证据
- Out-of-scope 显式列出 db / migrations
- "package.json dependencies 除了 X→Y 这次替换之外"精确编码了意图
- 30 turn 上限 ≈ 每个 call site 一轮 + retry 缓冲
```

---

## 与 Codex 版的区别

本 skill 是 [`win4r/goal-prompt-builder`](https://github.com/win4r/goal-prompt-builder) 的改写版,后者针对 OpenAI Codex CLI 的 `/goal`。两个命令同名,但是完全不同的系统。

| | Codex `/goal`(原仓库) | Claude `/goal`(本仓库) |
|---|---|---|
| 输出形状 | 5 段结构化文档(Objective / Scope / Constraints / Done when / Stop if) | 单字符串 condition,< 4000 字符 |
| 评估机制 | `continuation.md` 审计 prompt → prompt-to-artifact checklist | Haiku 读对话 transcript → yes/no |
| 软停 | `Use a token budget of N tokens for this goal` | 条件内嵌 `Stop after N turns or T hours` |
| 友好度指标 | audit-friendliness | evaluator-verifiability(fresh-context 的 Haiku 只读 transcript 能否判 yes/no) |
| 首动作模式 | `First action: read X. Wait for ack.` | `On turn 1, read X and post counts.`(没有 ack —— 设 `/goal` 立刻就开一轮) |
| 项目规则来源 | AGENTS.md 优先 | CLAUDE.md 优先,AGENTS.md 兜底 |
| 额外可选模式 | 无 | 高风险模式:显式完成 token(如 `<done>READY_TO_MERGE</done>`),用于不可逆操作 |

需要 Codex 版的,用原仓库。在 Claude Code 上的,用本仓库。

---

## 烧进 skill 的硬规则

不可妥协 —— skill 会拒绝渲染违反这些规则的条件:

1. **每个条件必须从 transcript 单独可验证。** 如果 fresh-context Haiku 只读对话 transcript 没法判 yes/no,条件就是坏的。
2. **永远包含 turn/time 上限。** 不然不可达的终态会跑到用户发现为止。
3. **永远指明 Claude 每轮要 post 什么。** 否则 evaluator 看不到结构化证据。
4. **永远不超过 4000 字符。**
5. **永远不用"all" / "everything" / "全部"**,除非有可枚举的来源。
6. **触及被测代码的 goal 永远加 regression guard。**
7. **单 goal 单终态。** 两件事就跑两个 goal,顺序执行。

---

## 致谢

- 原版 [`win4r/goal-prompt-builder`](https://github.com/win4r/goal-prompt-builder) —— Codex 取向的前身,其架构与 prompt engineering 的模式是本 skill 的底子。
- Native /goal 出来之前的端口 [`chrischabot/claude-code-goal`](https://github.com/chrischabot/claude-code-goal) —— 可选高风险模式中的显式完成 token 模式借鉴自此。
- [Claude Code `/goal` 文档](https://code.claude.com/docs/en/goal) —— 唯一的权威机制说明。

---

## 协议

MIT。见 [LICENSE](./LICENSE)。本仓库为 `win4r/goal-prompt-builder`(亦 MIT)的派生作品,原版权声明保留。
