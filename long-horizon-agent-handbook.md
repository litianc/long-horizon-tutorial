# 长程自主智能体开发手册

> 基于行业调研（2025-2026）与 Claude Code + Superpowers + 云服务器的实践方案

---

## 目录

1. [行业背景与核心挑战](#1-行业背景与核心挑战)
2. [行业方案全景](#2-行业方案全景)
3. [Claude Code 功能可用性分析](#3-claude-code-功能可用性分析)
4. [架构设计：Claude Code 原生 Harness](#4-架构设计claude-code-原生-harness)
5. [状态持久化设计](#5-状态持久化设计)
6. [防失败模式](#6-防失败模式)
7. [云服务器部署指南](#7-云服务器部署指南)
8. [Superpowers 工作流集成](#8-superpowers-工作流集成)
9. [参考资料](#9-参考资料)

---

## 1. 行业背景与核心挑战

### 1.1 什么是长程智能体

长程智能体（Long-Horizon Agent）是指能够持续数小时甚至数天，自主完成复杂多步骤任务的 AI 智能体。区别于单轮问答或短对话场景，长程智能体需要：

- **跨会话持续工作**：任务无法在单次上下文窗口内完成
- **自主规划和执行**：不需要人类每一步都介入
- **状态记忆和恢复**：能记住之前做了什么、接下来该做什么
- **自我验证和纠错**：能检测错误并回滚或修复

### 1.2 核心挑战

所有长程智能体面临一个根本问题：**上下文窗口有限，复杂任务无法在单次会话中完成**。

类比：想象一个软件项目由轮班工程师开发，但每个新工程师上班时完全不记得上一班做了什么。

#### 四大失败模式

| 失败模式 | 表现 | 根因 |
|---------|------|------|
| **一次性贪多** | Agent 试图一次完成所有功能，中途上下文耗尽，留下半成品代码 | 缺乏任务分解约束 |
| **过早宣布完成** | 看到已有进展就认为整个项目已结束 | 缺乏明确的完成标准 |
| **标记完成但未验证** | 写了代码但没有端到端测试就标记功能完成 | 缺乏验证机制 |
| **留下脏状态** | 代码有 bug、未提交的更改、未文档化的进度 | 缺乏状态清理要求 |

### 1.3 行业趋势（2025 → 2026）

- **从单智能体到多智能体**：Gartner 预测到 2026 年中 40% 的企业应用会嵌入 AI 智能体（比 2025 年初的 5% 增长 8 倍）
- **图式编排成为主流**：LangGraph 和 AutoGen 0.4 都采用了显式图定义
- **持久化 + 可恢复**：Checkpointing 从可选变必选
- **云端自治**：Routines 让智能体在云端 24/7 运行
- **协议标准化**：A2A 等协议让跨框架协作成为可能

---

## 2. 行业方案全景

### 2.1 Anthropic 官方方案：双智能体 Harness

来源：[Anthropic Engineering Blog](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)

Anthropic 通过构建一个 claude.ai 克隆应用验证了此方案，核心是两个角色的智能体：

**Initializer Agent（首次运行）**
- 分析用户需求，拆解为 200+ 条具体特性
- 创建 `feature_list.json`（所有特性标记为 `passes: false`）
- 创建 `init.sh` 环境启动脚本
- 创建 `claude-progress.txt` 进度日志
- 初始化 Git 仓库并提交

**Coding Agent（后续每次运行）**
1. 运行 `pwd` 确认工作目录
2. 读取 Git 日志和进度文件了解上次做了什么
3. 读取 feature_list.json，选择优先级最高的未完成特性
4. 运行 `init.sh` 启动开发服务器
5. 做基础功能验证（确保之前的功能还能工作）
6. 实现一个新特性
7. 端到端测试验证
8. Git commit + 更新进度文件

关键设计决策：
- 用 JSON 而非 Markdown 存储特性列表（模型不太会随意篡改 JSON）
- 每次只做一个特性（防止贪多）
- 强制端到端验证（用浏览器自动化工具测试）
- Git 作为状态回滚机制

### 2.2 Python Agent 框架生态

| 框架 | 编排模型 | 长程能力 | 适合场景 | 维护方 |
|------|---------|---------|---------|--------|
| **LangGraph** | 状态图（nodes + edges） | 一等公民级 checkpointing，支持暂停/恢复 | 复杂有状态多步工作流 | LangChain |
| **CrewAI** | 角色制（Agent + Task + Crew） | 内置短期/长期/实体记忆 | 快速原型多智能体团队 | CrewAI |
| **AutoGen 0.4+** | 图 + 对话 | 改进的状态管理 | 研究和对话型智能体 | Microsoft |
| **OpenAI Agents SDK** | 轻量 Python | 追踪/评估工具 | OpenAI 平台用户 | OpenAI |
| **Google ADK** | 层级智能体树 | 短期/长期记忆 | GCP 生态用户 | Google |
| **Pydantic AI** | 类型安全 | 基础 | 需要类型安全的项目 | Pydantic |

**LangGraph** 详解（长程能力最强）：
- **Checkpointing**：线程级状态快照，保存到 SQLite/Postgres/内存，支持暂停后恢复
- **Cycles/loops**：原生支持循环（重试、重规划、反思）— 长程任务的关键
- **Human-in-the-loop**：内置断点、审批、中断支持
- **Subgraphs**：支持嵌套图的模块化组合

### 2.3 跨框架协议

**Google A2A Protocol（Agent-to-Agent）**
- 2025 年发布，允许不同框架/供应商的智能体互相发现、协商、协作
- 支持长程任务的安全协作
- 已获 150+ 组织采纳
- 开源仓库：https://github.com/a2aproject/A2A

### 2.4 记忆/状态管理架构

行业共识的分层记忆模型：

```
┌─────────────────────────────────────────┐
│           工作记忆 (Working Memory)       │  ← 上下文窗口内
│         当前任务推理用                     │
├─────────────────────────────────────────┤
│           短期记忆 (Short-term)           │  ← 单次会话
│         线程级状态，会话内跨轮次            │
├─────────────────────────────────────────┤
│           情景记忆 (Episodic)             │  ← 跨会话
│         "上次做了什么" — 进度文件、Git 日志  │
├─────────────────────────────────────────┤
│           语义记忆 (Semantic)             │  ← 持久
│         "项目是什么结构" — 文档、知识库       │
├─────────────────────────────────────────┤
│           长期记忆 (Long-term)            │  ← 持久
│         用户偏好、历史经验 — 数据库/文件      │
└─────────────────────────────────────────┘
```

关键模式：**状态应与 Harness 解耦** — 智能体记忆应存放在独立的状态层，这样即使更换 Harness 框架，状态也不会丢失。

---

## 3. Claude Code 功能可用性分析

### 3.1 两种使用模式

| 维度 | 订阅模式 (Pro/Max) | API 模式（按 token 付费） |
|------|-------------------|------------------------|
| 认证方式 | OAuth token（claude.ai 账号） | API Key（sk-ant-...） |
| 计费 | 固定月费 $20-200/月 | 按 token 用量 |
| 使用入口 | claude.ai + CLI + Desktop | CLI only |
| 适合场景 | 交互式开发、重度使用 | 自动化、批量、程序化调用 |

### 3.2 完整功能可用性矩阵

| 功能 | API 用户 | 订阅用户 | 说明 |
|------|:--------:|:--------:|------|
| **Claude Code CLI 基础** | ✅ | ✅ | 核心交互、文件编辑、Bash 执行 |
| **Task Tool / Subagents** | ✅ | ✅ | 单会话内生成子智能体并行工作 |
| **Agent Teams** | ✅ | ✅ | 需设 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` |
| **Skills / Superpowers** | ✅ | ✅ | 插件系统完全可用 |
| **MCP Servers** | ✅ | ✅ | 第三方工具集成 |
| **Git Worktrees** | ✅ | ✅ | 隔离工作环境 |
| **Compaction / 上下文压缩** | ✅ | ✅ | 长会话自动压缩管理 |
| **/loop + CronCreate** | ✅ | ✅ | 会话内定时调度（需保持终端开启） |
| **Memory 持久记忆** | ✅ | ✅ | 本地文件系统，无限制 |
| **Subagent 自定义定义** | ✅ | ✅ | `.claude/agents/` 目录 |
| **自定义 Skills** | ✅ | ✅ | `.claude/skills/` 目录 |
| **Hooks** | ✅ | ✅ | 工具调用前后触发脚本 |
| **Routines（云端定时）** | ❌ | ✅ | Pro/Max/Team/Enterprise 专属 |
| **Claude Code on the Web** | ❌ | ✅ | 需 claude.ai 订阅 |
| **Cloud Environments** | ❌ | ✅ | Routines 基础设施的一部分 |
| **Connectors（Slack/Linear 等）** | ❌ | ✅ | 绑定 claude.ai 账号 |
| **Remote Triggers（API 触发）** | ❌ | ✅ | 绑定 Routines |
| **GitHub Triggers** | ❌ | ✅ | 绑定 Routines |

### 3.3 API 用户的云端自治替代方案

| 方案 | 实现方式 | 优点 | 缺点 |
|------|---------|------|------|
| **自有云服务器** | VM + Claude Code CLI + cron + API key | 完全控制，无额外月费 | 需自行维护基础设施 |
| **Claude Agent SDK** | Python harness + Anthropic API | 最灵活，可精确控制 | 开发量较大 |
| **本地调度** | Mac + launchd + CLI + API key | 零成本 | 需保持机器开启 |
| **升级订阅** | Claude Pro $20/月 或 Max $100-200/月 | 最省事，功能齐全 | 有月费 |

**推荐方案：自有云服务器**
- 在云 VM 上安装 Claude Code CLI
- 配置 API Key 认证
- 用 cron/systemd 定时触发
- 用 tmux/screen 保持会话

---

## 4. 架构设计：Claude Code 原生 Harness

### 4.1 整体架构图

```
┌──────────────────────────────────────────────────────┐
│                  云服务器 (你的 VM)                     │
│                                                        │
│  ┌────────────┐   cron/定时    ┌────────────────────┐ │
│  │  调度器     │ ─────────────→ │  Claude Code CLI   │ │
│  │ (crontab)  │                │  + API Key 认证     │ │
│  │            │                │  + Superpowers      │ │
│  └────────────┘                └────────┬───────────┘ │
│                                         │              │
│                    ┌────────────────────┼──────────┐  │
│                    ▼                    ▼          ▼  │
│              ┌──────────┐      ┌──────────┐ ┌─────┐  │
│              │Superpowers│      │ Agent    │ │ MCP │  │
│              │流程引擎   │      │ Teams    │ │ Srv │  │
│              │          │      │ (可选)    │ │     │  │
│              └──────────┘      └──────────┘ └─────┘  │
│                                                        │
│  ┌──────────────────────────────────────────────────┐ │
│  │                 状态持久层                         │ │
│  │  .agent-state/                                   │ │
│  │  ├── feature_list.json   特性清单                 │ │
│  │  ├── progress.json       进度日志                 │ │
│  │  ├── init.sh             环境启动脚本              │ │
│  │  └── session_log/        会话摘要日志              │ │
│  │  Git repo (版本控制 + 回滚)                        │ │
│  └──────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────┘
```

### 4.2 双智能体 Harness

基于 Anthropic 官方验证的最佳实践，采用 Initializer + Worker 双角色设计。

#### Initializer Agent（首次运行）

**触发条件**：`progress.json` 不存在

**职责**：
1. 分析用户需求描述
2. 将需求拆解为具体特性列表（写入 `feature_list.json`）
3. 创建项目脚手架代码
4. 创建 `init.sh` 环境启动脚本
5. 初始化 Git 仓库
6. 写入初始 `progress.json`

**feature_list.json 格式**：
```json
[
  {
    "id": "F001",
    "category": "core",
    "description": "游戏画布显示一个 20x20 的网格",
    "steps": [
      "创建 HTML 文件包含 canvas 元素",
      "设置 canvas 大小为 400x400",
      "绘制 20x20 网格线"
    ],
    "priority": 1,
    "passes": false
  },
  {
    "id": "F002",
    "category": "core",
    "description": "蛇可以用键盘方向键控制移动方向",
    "steps": [
      "监听键盘 keydown 事件",
      "映射方向键到蛇的移动方向",
      "防止蛇反向移动（如向右时不能直接向左）"
    ],
    "priority": 2,
    "passes": false
  }
]
```

**progress.json 格式**：
```json
{
  "project_name": "snake-case",
  "created_at": "2026-05-06T10:00:00Z",
  "current_status": "initializing",
  "total_features": 15,
  "completed_features": 0,
  "current_feature": null,
  "sessions": [
    {
      "session_id": "S001",
      "timestamp": "2026-05-06T10:00:00Z",
      "role": "initializer",
      "summary": "项目初始化，拆解为 15 个特性",
      "features_completed": []
    }
  ]
}
```

#### Worker Agent（后续每次运行）

**触发条件**：`progress.json` 存在且仍有 `passes: false` 的特性

**每次会话的固定流程**：

```
1. 定位    → pwd，确认工作目录
2. 回顾    → 读 progress.json + git log，了解上次做了什么
3. 选任务  → 读 feature_list.json，选优先级最高的未完成特性
4. 验证    → 运行 init.sh，确认已有功能正常
5. 实现    → 实现选定的特性（一次只做一个）
6. 测试    → 端到端测试验证
7. 提交    → git commit + 更新 progress.json + 标记 feature passes
```

### 4.3 调度层设计

#### 简单版：crontab

```bash
# 每小时启动一个新的 worker session
0 * * * * cd /home/user/projects/snake-case && /home/user/orchestrator.sh >> /var/log/agent.log 2>&1
```

#### 编排脚本：orchestrator.sh

```bash
#!/bin/bash
set -e

PROJECT_DIR="/home/user/projects/snake-case"
API_KEY="${ANTHROPIC_API_KEY}"
LOG_DIR="${PROJECT_DIR}/.agent-state/session_log"

cd "$PROJECT_DIR"

# 确保日志目录存在
mkdir -p "$LOG_DIR"

# 判断运行哪个角色
if [ ! -f ".agent-state/progress.json" ]; then
    ROLE="initializer"
    PROMPT="You are the Initializer Agent. Analyze the task described in CLAUDE.md, create feature_list.json with all features, set up the project scaffold, create init.sh, initialize git, and write progress.json."
else
    # 检查是否所有特性都已完成
    REMAINING=$(python3 -c "import json; f=json.load(open('.agent-state/feature_list.json')); print(sum(1 for x in f if not x['passes']))")
    if [ "$REMAINING" -eq 0 ]; then
        echo "All features completed. Exiting."
        exit 0
    fi
    ROLE="worker"
    PROMPT="You are the Worker Agent. Read progress.json and git log, pick the highest-priority incomplete feature from feature_list.json, run init.sh to verify existing functionality, implement the feature, test it end-to-end, then git commit and update progress.json."
fi

SESSION_ID="S$(date +%Y%m%d%H%M%S)"
LOG_FILE="${LOG_DIR}/${SESSION_ID}.md"

echo "[$(date)] Starting ${ROLE} session ${SESSION_ID}" | tee "$LOG_FILE"

claude -p "$PROMPT" 2>&1 | tee -a "$LOG_FILE"

echo "[$(date)] Session ${SESSION_ID} completed" | tee -a "$LOG_FILE"
```

### 4.4 多智能体协作（可选增强）

对于可以并行的工作，启用 Agent Teams：

```bash
CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1 claude -p "Create a team with 3 workers to implement the next 3 features in parallel..."
```

适用场景：
- 多个独立特性可以同时开发
- 需要从不同角度调研问题
- 一个 worker 实现、一个 worker 写测试、一个 worker 做代码审查

注意事项：
- 每个 teammate 有独立上下文窗口，token 消耗倍增
- 需避免多 teammate 编辑同一文件
- 适合 3-5 个 teammate 的规模

---

## 5. 状态持久化设计

### 5.1 文件结构

```
project/
├── .claude/
│   ├── CLAUDE.md                 # 项目上下文 + Agent 行为指南
│   ├── agents/
│   │   ├── initializer.md        # Initializer Agent 定义
│   │   └── worker.md             # Worker Agent 定义
│   └── skills/
│       └── (自定义 skills)
├── .agent-state/
│   ├── feature_list.json         # 结构化特性清单
│   ├── progress.json             # 进度日志
│   ├── init.sh                   # 环境启动脚本
│   └── session_log/
│       ├── S20260506100000.md    # 每次会话摘要
│       └── S20260506110000.md
├── docs/
│   └── superpowers/
│       └── specs/                # Superpowers 设计文档
└── (项目源代码)
```

### 5.2 CLAUDE.md 关键内容

CLAUDE.md 中应包含以下 Agent 行为约束：

```markdown
## Agent 行为规则

### 双角色模式
- 如果 .agent-state/progress.json 不存在 → 你是 Initializer Agent
- 如果存在且有未完成特性 → 你是 Worker Agent
- 如果所有特性都完成 → 报告项目完成

### Worker Agent 必须遵守
1. 每次只实现一个特性
2. 必须运行 init.sh 验证现有功能
3. 必须做端到端测试后才能标记 passes: true
4. 绝不能删除或修改 feature_list.json 中的特性描述
5. 每次会话结束必须 git commit + 更新 progress.json
6. 如果发现之前的 bug，先修复再继续新特性

### Git 规范
- commit message 格式: [F###] 简要描述
- 一个特性一个 commit
```

### 5.3 为什么用 JSON 而非 Markdown

Anthropic 的实验发现：
- Markdown 文件中，模型更容易「顺手」修改内容（删除特性、改写描述、调整优先级）
- JSON 格式有结构约束，模型更倾向于只修改 `passes` 字段
- 这降低了 Agent 意外破坏状态数据的风险

---

## 6. 防失败模式

### 6.1 四大失败模式对照表

| 问题 | Initializer 的预防措施 | Worker 的应对措施 |
|------|----------------------|-----------------|
| Agent 一次做太多 | 拆解为细粒度特性列表 | 每次只选一个特性实现 |
| 过早宣布完成 | 建立明确的 feature_list.json 完成标准 | 只标记经过验证的特性 |
| 标记完成但未验证 | 特性包含 steps 测试步骤 | 必须端到端测试后才能标 passing |
| 留下脏状态 | 初始化 Git + 进度文件 | 每次结束 git commit + 更新 progress |

### 6.2 上下文耗尽时的处理

当上下文接近上限时（Claude Code 会自动触发 compaction）：
- compaction 会压缩之前的对话历史
- 关键状态信息通过文件系统保存，不受 compaction 影响
- 下一个 session 会从文件中恢复完整状态

### 6.3 错误恢复

```bash
# 如果某个 session 留下了坏代码
git log --oneline -10          # 查看最近 commit
git diff HEAD~1                # 看最近更改
git revert HEAD                # 回滚最近 commit

# 如果 progress.json 和实际状态不一致
# 手动编辑 progress.json 修正状态
```

---

## 7. 云服务器部署指南

### 7.1 服务器准备

```bash
# 1. 选择云服务商（AWS EC2 / GCP Compute / 阿里云 ECS 等）
# 推荐：2 vCPU, 4GB RAM, Ubuntu 22.04+

# 2. 安装 Node.js（Claude Code CLI 需要）
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# 3. 安装 Claude Code CLI
npm install -g @anthropic-ai/claude-code

# 4. 验证安装
claude --version

# 5. 配置 API Key（写入环境变量）
echo 'export ANTHROPIC_API_KEY=sk-ant-your-key-here' >> ~/.bashrc
source ~/.bashrc
```

### 7.2 Superpowers 插件安装

```bash
# 安装 Superpowers 插件
claude plugin add superpowers

# 验证
claude plugin list
```

### 7.3 项目初始化

```bash
# 创建项目目录
mkdir -p ~/projects/my-project && cd ~/projects/my-project

# 初始化 Git
git init

# 创建状态目录
mkdir -p .agent-state/session_log

# 创建 CLAUDE.md（写入项目描述和 Agent 行为规则）
```

### 7.4 定时调度设置

```bash
# 编辑 crontab
crontab -e

# 添加（每小时执行一次）
0 * * * * /home/user/orchestrator.sh >> /var/log/agent.log 2>&1

# 或者（每 30 分钟执行一次）
*/30 * * * * /home/user/orchestrator.sh >> /var/log/agent.log 2>&1
```

### 7.5 监控

```bash
# 查看执行日志
tail -f /var/log/agent.log

# 查看会话日志
ls -lt .agent-state/session_log/

# 查看项目进度
python3 -c "
import json
p = json.load(open('.agent-state/progress.json'))
f = json.load(open('.agent-state/feature_list.json'))
done = sum(1 for x in f if x['passes'])
print(f'Progress: {done}/{len(f)} features completed')
print(f'Status: {p[\"current_status\"]}')
"

# 查看 Git 历史
git log --oneline -20
```

---

## 8. Superpowers 工作流集成

### 8.1 Superpowers 流程概览

Superpowers 提供了一套标准化的软件开发工作流 skills：

```
brainstorming → writing-plans → executing-plans → verification → commit
```

每个阶段都有对应的 skill 提供结构化指导。

### 8.2 与双智能体 Harness 的结合

**Initializer Agent** 使用：
- `brainstorming` — 拆解需求、探索方案
- `writing-plans` — 生成 feature_list.json 和实现计划

**Worker Agent** 使用：
- `executing-plans` — 按计划实现特性
- `verification-before-completion` — 验证后再标记完成
- `systematic-debugging` — 遇到 bug 时系统化调试
- `requesting-code-review` — 完成后自审代码

### 8.3 Skill 触发时机

| 阶段 | 触发 Skill | 产出 |
|------|-----------|------|
| 需求分析 | `superpowers:brainstorming` | 设计文档 (spec) |
| 规划 | `superpowers:writing-plans` | 实现计划 |
| 实现 | `superpowers:executing-plans` | 代码变更 |
| 调试 | `superpowers:systematic-debugging` | Bug 修复 |
| 验证 | `superpowers:verification-before-completion` | 测试通过 |
| 审查 | `superpowers:requesting-code-review` | 审查报告 |

### 8.4 在 CLAUDE.md 中配置 Skill 使用

```markdown
## Skill 使用规则

### 初始化阶段
- 必须使用 superpowers:brainstorming 分析需求
- 必须使用 superpowers:writing-plans 编写实现计划
- 设计文档保存到 docs/superpowers/specs/

### 实现阶段
- 必须使用 superpowers:executing-plans 执行计划
- 遇到 bug 时使用 superpowers:systematic-debugging
- 完成前必须使用 superpowers:verification-before-completion
```

---

## 9. 参考资料

### 官方文档
- [Anthropic: Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Claude Code Routines 官方文档](https://code.claude.com/docs/en/routines)
- [Claude Code Agent Teams 官方文档](https://code.claude.com/docs/en/agent-teams)

### 框架对比
- [AI Agent Frameworks Comparison 2026](https://www.morphllm.com/ai-agent-framework)
- [Best Multi-Agent Frameworks 2026](https://gurusup.com/blog/best-multi-agent-frameworks-2026)
- [10 AI Agent Frameworks You Should Know in 2026](https://medium.com/@atnoforgenai/10-ai-agent-frameworks-you-should-know-in-2026-langgraph-crewai-autogen-more-2e0be4055556)

### 记忆与状态
- [LangGraph Memory Architecture](https://dev.to/sreeni5018/the-architecture-of-agent-memory-how-langgraph-really-works-59ne)
- [Agent Harness State Layer (TiDB)](https://www.pingcap.com/blog/ai-agent-harness-state-layer/)
- [Google ADK Memory Patterns](https://medium.com/@purusharthyadav.py/memory-management-state-in-google-adk-practical-patterns-for-real-world-ai-agents-e62953ba71e5)

### 定价与可用性
- [Claude Code Pricing 2026](https://www.productcompass.pm/p/claude-code-pricing)
- [Claude Code Subscriptions vs API Keys](https://www.linkedin.com/pulse/claude-code-subscriptions-vs-api-keys-tom-patros-7aqie)

### 跨框架协议
- [Google A2A Protocol](https://github.com/a2aproject/A2A)
- [A2A Protocol v1 2026 详解](https://medium.com/@richardhightower/a2a-protocol-v1-2026-how-ai-agents-actually-talk-to-each-other-c500079bca73)

### 研究论文
- [daVinci-Agency: Unlocking Long-Horizon Agency Data-Efficiently](https://arxiv.org/html/2602.02619v2)
- [OECD: The Agentic AI Landscape and its Conceptual Foundations](https://www.oecd.org/content/dam/oecd/en/publications/reports/2026/02/the-agentic-ai-landscape-and-its-conceptual-foundations_a9d4b451/396cf758-en.pdf)

### 开源项目
- [Claude Code Swarm Orchestration](https://github.com/am-will/swarms)
- [Claude-007 Agents](https://github.com/avivl/claude-007-agents)
- [AI Agent Papers Collection](https://github.com/masamasa59/ai-agent-papers)
