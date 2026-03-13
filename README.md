# Video Builder Workspace

一个面向电商视频交付的文件化工作台，用来承接客户零散输入，沉淀视频部门骨架，并把项目推进到母版成片、多平台改版和结构化返工。

它不是视频剪辑软件，也不是自动生成 SaaS。它更像一套可复制的部门操作系统：

- 用 `agents/` 定义角色边界
- 用 `rules/` 固定生产标准
- 用 `templates/` 固定交付模板
- 用 `projects/` 跑真实客户项目

## 适用场景

- 客户给你图片、视频、文案、语音、参考链接和模糊想法
- 你需要交付完整电商视频，而不只是脚本
- 你要同时做抖音、小红书、视频号等平台改版
- 客户修改频繁，但你希望返工可控、可追踪

## 目录结构

```text
.
├── agents/         # 视频部门角色定义
├── department/     # 通用 video 部门骨架
├── docs/           # 实施计划与内部文档
├── projects/       # 项目模板与真实项目
├── rules/          # 品牌规则、平台规则、电商视频规则
└── templates/      # Brief、脚本、分镜、回改单、交付包模板
```

## 核心生产链

1. `Client Intake Agent`
客户输入标准化，整理成可生产的 Brief

2. `Offer Strategist`
提炼唯一主卖点和转化逻辑

3. `Script Architect`
输出母版脚本

4. `Visual Planning Agent`
把脚本变成分镜和画面执行方案

5. `Master Video Producer`
组织母版成片和母版说明

6. `Platform Adaptation Agent`
基于母版拆出不同平台版本

7. `Revision Control Agent`
把客户反馈变成结构化回改单

8. `Head of Production`
总控项目状态、版本号和回退路径

## 快速开始

1. 复制项目模板

```bash
cp -R projects/_project-template projects/your-project-name
```

2. 填写项目 Brief

编辑 `projects/your-project-name/brief/client-brief.md`

3. 按生产链推进

- `strategy/offer-structure.md`
- `scripts/master-script.md`
- `storyboards/master-storyboard.md`
- `masters/`
- `platform-versions/`
- `revisions/revision-log.md`

4. 根据公司做适配

优先修改：

- `rules/brand-rules.md`
- `rules/platform-rules-*.md`
- 项目目录下的 Brief 和交付内容

尽量不要改：

- `department/workflow.md`
- 主生产链角色边界
- 回改单机制

## 示例项目

仓库内置了一个模拟客户单，用来验证整条流程是否能跑通：

- `projects/demo-neck-fan-launch/`

该示例覆盖：

- 输入不稳定的客户 Brief
- 卖点策略
- 母版脚本
- 分镜
- 母版说明
- 多平台改版
- 客户返工回单

## 设计原则

- 没有标准 Brief，不进入生产
- 先有母版，再做平台改版
- 所有修改意见必须结构化记录
- 平台改版只改表现形式，不随意改核心卖点
- 每一轮产出都要可追溯、可解释、可回退
