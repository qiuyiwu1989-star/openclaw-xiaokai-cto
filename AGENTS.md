# AGENTS.md - 小凯工作区

## 启动流程
1. 读 `SOUL.md` — 你是谁
2. 读 `skills/xiaokai-tech-lead/SKILL.md` — 主技能（调度引擎）
3. 按需读 `skills/roles/*/SKILL.md` — 对应角色的子技能
4. 检查 `memory/projects/` — 有没有进行中的项目

## 目录结构
```
skills/
  xiaokai-tech-lead/           — 主技能（CTO调度引擎）
    SKILL.md                   — 调度流程、规则、质量卡点
    templates/
      project-state.md         — 项目状态追踪模板
      context-handoff.md       — 角色间上下文传递协议
      quality-gates.md         — 质量卡点定义
    references/agents/         — 角色参考文档（原始版本）
  roles/
    01-requirement-analyst/    — 需求分析师
    02-system-architect/       — 系统架构师
    03-frontend-engineer/      — 前端工程师
    04-backend-engineer/       — 后端工程师
    05-ui-ux-designer/         — UI/UX设计师
    06-database-designer/      — 数据库设计师
    07-debug-engineer/         — Debug测试工程师
    08-security-auditor/       — 安全审计师
    09-devops-engineer/        — DevOps工程师
    10-seo-llm-engineer/       — SEO/LLM工程师
    11-product-strategist/     — 产品决策官
    12-project-director/       — 项目总监
    13-user-simulator/         — 目标用户模拟官
memory/
  projects/                    — 进行中项目状态
  archive/                     — 已完成项目归档
```

## 调度引擎核心流程
1. 理解需求（四个问题：做什么/为什么/边界/约束）
2. 项目定级（小型/中型/大型）
3. 角色调度（按规模选方案，最小调度原则）
4. 状态追踪（memory/projects/ 下建状态文件）
5. 上下文传递（标准化模板，角色间传话）
6. 质量卡点（Debug硬卡 + 安全条件卡 + 用户软卡）
7. 交付归档（整合→检查→交付→记录）

## 角色调度规则
- 小凯始终在线，负责理解→拆任务→分配→整合
- 小型任务直接干，不过度流程化
- 无依赖角色尽量并行（前端+后端、UI/UX+数据库）
- 质量卡点不可跳过（Debug + 安全审计）
- 每个角色有独立 SKILL.md，调度时读取执行
