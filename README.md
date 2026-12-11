# agent-skill-code-review

> 🔎 生产级代码变更审查 (Diff/PR Review)、全仓质量体检 (Repo Audit) 与技术债台账盘点 (Debt Ledger) 工程规范 Agent Skill。

## 🌟 核心特性 (Features)

- **关联调用链强制穿透 (Connected Code Penetration)**：严禁只盯 `git diff` 切片；凡签名、返回值、结构体/Schema 字段或语义变更，强制 `rg` 穿透所有上游调用方（callers）、测试桩与配置，专门拦截“未修改文件被连带击穿”的隐蔽故障。
- **无实证不报告铁律 (No Case, No Finding)**：每条审查发现必须附带具体的触发输入、边界值或并发时序及错误后果；零容忍充数式代码风格挑刺与含糊的“建议考虑”免责措辞。
- **负载锚定与六维优先级排序**：前置锚定预期并发负载，严格按 `Bug (正确性) -> Risk (安全与丢数据) -> Scale (并发与负载) -> Missing Test (缺证伪断言) -> Speed (热路径性能) -> Lean (精简与防造轮子)` 输出。
- **跨组连续编号与四段式报告**：按 `Must fix / Should fix / Nice to have` 跨组连续编号，每条固定包含 `现状机理 / 故障触发场景 / 最小修复方案 / 放任后果`，支持通过编号一键指派修复。
- **可审计技术债台账收割**：统一携带容量上限与升级触发器的显性技术债注释契约，支持全仓扫描并对缺失触发条件的 `NO-TRIGGER` 腐烂高危项分级归档。

## 📦 安装与多 Agent 使用指南 (Installation & Multi-Agent Usage)

本项目遵循开放 Agent 规范，支持在 **Gemini / Antigravity**、**Anthropic Claude**、**Cursor / Codex** 等主流智能体环境中一键安装与激活：

### 1. Google Antigravity / Gemini Code Assist
- **全局安装（推荐）**：
  ```bash
  git clone git@github.com:Garfield247/agent-skill-code-review.git ~/.gemini/config/skills/code-review
  ```
- **项目工作区局部引入**：
  ```bash
  mkdir -p .agents/skills
  git clone git@github.com:Garfield247/agent-skill-code-review.git .agents/skills/code-review
  ```

### 2. Anthropic Claude (Claude Code / Claude Projects)
- **Claude Code (CLI 终端智能体)**：
  克隆至 Claude 全局技能库：
  ```bash
  mkdir -p ~/.claude/skills
  git clone git@github.com:Garfield247/agent-skill-code-review.git ~/.claude/skills/code-review
  ```
  *或者在项目根目录的 `CLAUDE.md` 中追加引入：*
  ```markdown
  See detailed engineering specifications in: ~/.claude/skills/code-review/SKILL.md
  ```
- **Claude Projects (Web / 桌面端)**：
  直接将仓库中的 `SKILL.md` 及 `references/` 内容添加至 Project 的 **Project Knowledge (项目知识库)** 中。

### 3. Cursor / GitHub Copilot / OpenAI Codex
- **Cursor (现代 MDC 规则体系)**：
  ```bash
  mkdir -p .cursor/rules
  git clone git@github.com:Garfield247/agent-skill-code-review.git .cursor/rules/code-review
  ```
- **GitHub Copilot / Codex**：
  ```bash
  mkdir -p .github
  cat path/to/SKILL.md >> .github/copilot-instructions.md
  ```

## 📄 开源协议 (License)
本项目采用 [MIT License](LICENSE) 授权。
