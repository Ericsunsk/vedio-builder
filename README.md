# Video Builder Workspace

一个面向电商视频交付的文件化工作台，用来把客户的零散输入整理成可执行项目，并稳定推进到母版成片、多平台改版和结构化返工。

它不是剪辑软件，也不是自动生成视频的黑盒 SaaS。  
它是一套可以复制的 `video department operating system`：

- 用 `agents/` 固定角色边界
- 用 `rules/` 固定生产规则
- 用 `templates/` 固定交付格式
- 用 `projects/` 跑真实客户单

## Why This Exists

很多电商视频项目不是卡在“不会剪”，而是卡在这些地方：

- 客户输入不稳定，图、文案、语音、想法全是散的
- 第一版能做出来，但返工很快失控
- 同一条内容要拆抖音、小红书、视频号，越改越乱
- 团队或 AI 助手都在做事，但没有统一流程和交付标准

这个仓库的目标就是把这些问题收束成一个清晰生产链：

`Brief -> Strategy -> Script -> Visual -> Master -> Adaptation -> Revision`

## What You Get

- 一个通用 `video department` 骨架
- 一套面向电商视频交付的 agent 角色定义
- 一套品牌、平台、视频生产规则
- 一组可复制的 Brief / 脚本 / 分镜 / 回改单 / 交付包模板
- 一个项目模板目录
- 一个完整的模拟客户单，验证整条链路可以跑通

## Best Fit

这个仓库最适合你，如果你：

- 接客户电商视频单，而不是只写脚本
- 经常收到图片、视频、文案、语音、参考链接和模糊构思
- 需要交付完整成片和多平台版本
- 想把返工控制成“回退到某一层”，而不是整单重做
- 想把自己的工作流沉淀成可复制部门

## Core Production Chain

### 1. Client Intake Agent

把客户零散输入整理成可生产的标准 Brief。

### 2. Offer Strategist

确定唯一主卖点、次卖点和转化逻辑。

### 3. Script Architect

输出母版脚本，不直接拆成所有平台版本。

### 4. Visual Planning Agent

把脚本变成分镜和画面执行方案。

### 5. Master Video Producer

组织母版成片和母版说明，为后续平台改版打基础。

### 6. Platform Adaptation Agent

在不改核心卖点的前提下，把母版调整成不同平台版本。

### 7. Revision Control Agent

把客户反馈拆成结构化回改单，并决定回退层级。

### 8. Head of Production

总控项目状态、版本号、回退路径和最终交付。

## Repository Structure

```text
.
├── agents/         # 视频部门角色定义
├── department/     # 通用 video 部门骨架
├── docs/           # 实施计划与内部文档
├── projects/       # 项目模板与真实项目
├── rules/          # 品牌规则、平台规则、电商视频规则
└── templates/      # Brief、脚本、分镜、回改单、交付包模板
```

## Quick Start

### 1. Copy the project template

```bash
cp -R projects/_project-template projects/your-project-name
```

### 2. Fill the client brief

编辑：

```text
projects/your-project-name/brief/client-brief.md
```

### 3. Push the project through the pipeline

按顺序完成这些文件和目录：

- `strategy/offer-structure.md`
- `scripts/master-script.md`
- `storyboards/master-storyboard.md`
- `masters/`
- `platform-versions/`
- `revisions/revision-log.md`

### 4. Adapt for a specific company

优先修改：

- `rules/brand-rules.md`
- `rules/platform-rules-*.md`
- 项目目录下的 Brief、文案和交付内容

尽量不要改：

- `department/workflow.md`
- 主生产链角色边界
- 回改单机制

## Demo Project

仓库内置了一个模拟客户单，用来验证整条流程是否真的能跑通：

```text
projects/demo-neck-fan-launch/
```

这个示例覆盖：

- 输入不稳定的客户 Brief
- 卖点策略
- 母版脚本
- 分镜
- 母版说明
- 多平台改版
- 客户返工回单

如果你第一次接触这个工作台，建议先完整看一遍这个示例项目。

## Design Principles

- 没有标准 Brief，不进入生产
- 先有母版，再做平台改版
- 所有修改意见必须结构化记录
- 平台改版只改表现形式，不随意改核心卖点
- 每一轮产出都要可追溯、可解释、可回退

## Current Status

当前仓库已经完成：

- 通用 video 部门骨架
- 8 个核心角色的 prompt 化定义
- 规则与模板基础设施
- 项目模板
- 一个完整模拟客户单验证

下一步可以继续扩展：

- 版本命名规范
- 语音反馈整理模板
- 更细的平台拆分文件
- 公司级品牌配置样板
