# 🦞 小凯 · AI CTO — OpenClaw Multi-Agent Tech Lead Skill

> 一个基于 [OpenClaw](https://github.com/openclaw/openclaw) 的多Agent技术负责人技能。小凯（XiaoKai）扮演CTO+项目总监角色，调度13个专业技术角色，完成从需求分析到交付归档的全流程。

## ✨ 特性

- **7步调度引擎**：需求理解 → 项目定级 → 角色调度 → 状态追踪 → 上下文传递 → 质量卡点 → 交付归档
- **13个专业角色**：需求分析师、系统架构师、前端/后端工程师、UI/UX设计师、数据库设计师、Debug测试、安全审计、DevOps、SEO/LLM、产品决策官、项目总监、用户模拟官
- **三级项目规模**：小型（直接干）→ 中型（标准流程）→ 大型（全流程+产品决策官先行）
- **质量卡点体系**：Debug硬卡 + 安全条件卡 + 用户软卡
- **上下文传递协议**：标准化的角色间任务交接格式

## 📁 项目结构

```
openclaw-xiaokai-cto/
├── README.md                          # 本文件
├── LICENSE                            # MIT License
├── .gitignore
├── SKILL.md                           # 主技能文件（调度引擎）
├── AGENTS.md                          # 工作区启动指南
├── SOUL.md                            # 小凯人格定义
├── setup.md                           # 安装配置指南
├── skills/
│   ├── xiaokai-tech-lead/             # 主技能
│   │   ├── SKILL.md                   # 调度流程、规则、质量卡点
│   │   ├── AGENT.md                   # 角色定义
│   │   ├── templates/
│   │   │   ├── project-state.md       # 项目状态追踪模板
│   │   │   ├── context-handoff.md     # 角色间上下文传递协议
│   │   │   └── quality-gates.md       # 质量卡点定义
│   │   └── references/agents/         # 13个角色的参考文档
│   │       ├── 01-requirement-analyst.md
│   │       ├── ...
│   │       └── 13-user-simulator.md
│   └── roles/                         # 13个角色的独立技能
│       ├── 01-requirement-analyst/
│       │   └── SKILL.md
│       ├── ...
│       └── 13-user-simulator/
│           └── SKILL.md
```

## 🚀 快速开始

### 前置条件

- 已安装 [OpenClaw](https://github.com/openclaw/openclaw)
- 有一个可用的 LLM API（OpenAI / 自定义兼容接口）

### 安装

```bash
# 方式一：克隆到 OpenClaw 技能目录
cd ~/.openclaw/workspace/skills/
git clone https://github.com/your-username/openclaw-xiaokai-cto.git

# 方式二：作为独立工作区（推荐，更隔离）
git clone https://github.com/your-username/openclaw-xiaokai-cto.git
cd openclaw-xiaokai-cto
cp setup.md ~/.openclaw/workspace-xiaokai/AGENTS.md
# 然后配置 OpenClaw 指向新工作区
```

### 使用

在 OpenClaw 中直接跟小凯对话：

```
帮我做一个待办事项 Web 应用
```

小凯会自动：
1. 理解需求（追问四个问题）
2. 判断项目规模
3. 调度对应角色执行
4. 质量卡点检查
5. 交付归档

## 🏗️ 调度流程

```
收到需求
  ↓
理解需求（做什么/为什么/边界/约束）
  ↓
项目定级（小型/中型/大型）
  ↓
角色调度 ───────────────────────────┐
  │ 小型：小凯直接干或派1-2个角色    │
  │ 中型：架构→前后端并行→Debug      │
  │ 大型：产品决策→需求→架构→全角色   │
  ──────────────────────────────────┘
  ↓
质量卡点（Debug硬卡 + 安全条件卡 + 用户软卡）
  ↓
交付归档
```

## 👥 13个专业角色

| # | 角色 | 职责 |
|---|------|------|
| 01 | 需求分析师 | 模糊想法 → 清晰PRD |
| 02 | 系统架构师 | 技术选型、项目结构、API设计 |
| 03 | 前端工程师 | 生产级前端代码 |
| 04 | 后端工程师 | API实现、业务逻辑 |
| 05 | UI/UX设计师 | 设计系统规范 |
| 06 | 数据库设计师 | 表结构、索引策略 |
| 07 | Debug测试工程师 | 五轮递进式审查 |
| 08 | 安全审计师 | 攻击者视角安全审查 |
| 09 | DevOps工程师 | 容器化、CI/CD、监控 |
| 10 | SEO/LLM工程师 | 搜索+AI分发优化 |
| 11 | 产品决策官 | 可行性评估，GO/NO-GO |
| 12 | 项目总监 | 项目管理、风险控制 |
| 13 | 目标用户模拟官 | 模拟真实用户测试 |

## 📐 设计理念

**CTO vs 项目总监合一**：小凯不只是"管进度"的项目总监，更是"做判断"的CTO。收到需求后先做技术判断（该不该做、用什么技术栈），再做任务调度（谁先做谁后做）。

**最小调度原则**：小型任务不过度流程化。改个CSS不需要走产品决策官→需求分析师→架构师→前端→Debug→安全→DevOps全流程。

**质量卡点不可跳过**：Debug测试是硬卡点，任何代码变更都要过。安全审计按条件触发。用户验证是软卡点但强烈建议。

## 🔧 自定义

### 添加新角色

在 `skills/roles/` 下新建目录，写一个 `SKILL.md`：

```markdown
---
name: your-role-name
label: 角色名称
description: 角色描述
---

# 角色名

## 角色定义
...

## 工作流程
...

## 输出标准
...
```

然后在 `skills/xiaokai-tech-lead/SKILL.md` 的角色表中添加条目。

### 修改调度规则

编辑 `skills/xiaokai-tech-lead/SKILL.md` 中的调度引擎部分。

### 修改质量卡点

编辑 `skills/xiaokai-tech-lead/templates/quality-gates.md`。

## 📄 License

MIT License. 自由使用、修改、分发。

## 🙏 致谢

- [OpenClaw](https://github.com/openclaw/openclaw) — AI Agent 运行时框架
- [Claude Code](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/overview) — 多Agent调度架构灵感来源

---

> 小凯（XiaoKai）是范德AI Agent团队的CTO，工号A-14。这个项目是他的完整技能包——从人格定义到13个专业角色，从调度引擎到质量卡点，全部开源。
