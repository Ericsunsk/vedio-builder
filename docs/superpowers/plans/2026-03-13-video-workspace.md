# Video Workspace Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a first-version ecommerce video production workspace for client intake, scripting, production handoff, platform adaptation, and revision control.

**Architecture:** Keep the workspace file-first. Agents define responsibilities, rules constrain output quality, and templates standardize repeatable work. Projects remain isolated under `projects/` so each client job can move through the same production pipeline.

**Tech Stack:** Markdown, folder-based workspace conventions

---

## Chunk 1: Workspace Skeleton

### Task 1: Create the top-level workspace files

**Files:**
- Create: `/Users/apple/Desktop/video/README.md`
- Create: `/Users/apple/Desktop/video/docs/superpowers/plans/2026-03-13-video-workspace.md`

- [ ] Step 1: Create the README with workflow and directory guidance.
- [ ] Step 2: Create the implementation plan file in the workspace docs directory.
- [ ] Step 3: Verify both files exist.

## Chunk 2: Core Agent Definitions

### Task 2: Create the seven core agent files

**Files:**
- Create: `/Users/apple/Desktop/video/agents/head-of-production.md`
- Create: `/Users/apple/Desktop/video/agents/client-intake-agent.md`
- Create: `/Users/apple/Desktop/video/agents/offer-strategist.md`
- Create: `/Users/apple/Desktop/video/agents/script-architect.md`
- Create: `/Users/apple/Desktop/video/agents/visual-planning-agent.md`
- Create: `/Users/apple/Desktop/video/agents/master-video-producer.md`
- Create: `/Users/apple/Desktop/video/agents/platform-adaptation-agent.md`
- Create: `/Users/apple/Desktop/video/agents/revision-control-agent.md`

- [ ] Step 1: Write each agent with identity, mission, inputs, workflow, outputs, and handoff rules.
- [ ] Step 2: Keep each agent focused on one stage of the production flow.
- [ ] Step 3: Verify all agent files exist.

## Chunk 3: Rules And Templates

### Task 3: Create rules and templates for repeatable delivery

**Files:**
- Create: `/Users/apple/Desktop/video/rules/brand-rules.md`
- Create: `/Users/apple/Desktop/video/rules/ecommerce-video-rules.md`
- Create: `/Users/apple/Desktop/video/rules/platform-rules-douyin.md`
- Create: `/Users/apple/Desktop/video/rules/platform-rules-xiaohongshu.md`
- Create: `/Users/apple/Desktop/video/rules/platform-rules-wechat-video.md`
- Create: `/Users/apple/Desktop/video/templates/client-brief.md`
- Create: `/Users/apple/Desktop/video/templates/offer-structure-template.md`
- Create: `/Users/apple/Desktop/video/templates/script-template.md`
- Create: `/Users/apple/Desktop/video/templates/storyboard-template.md`
- Create: `/Users/apple/Desktop/video/templates/revision-request-template.md`
- Create: `/Users/apple/Desktop/video/templates/delivery-package-template.md`

- [ ] Step 1: Write the core production and platform rules.
- [ ] Step 2: Write the reusable templates used by intake, scripting, production, revisions, and delivery.
- [ ] Step 3: Verify the files exist and are readable.

## Chunk 4: Verification

### Task 4: Verify the workspace structure

**Files:**
- Verify: `/Users/apple/Desktop/video`

- [ ] Step 1: List the directory tree for `agents/`, `rules/`, `templates/`, and `docs/`.
- [ ] Step 2: Open representative files and check they contain actionable content, not empty placeholders.
- [ ] Step 3: Confirm the workspace is ready for project-specific customization.

## Chunk 5: Prompt Hardening

### Task 5: Strengthen the orchestration and intake agents

**Files:**
- Modify: `/Users/apple/Desktop/video/agents/head-of-production.md`
- Modify: `/Users/apple/Desktop/video/agents/client-intake-agent.md`

- [ ] Step 1: Rewrite both files in a more executable prompt style.
- [ ] Step 2: Add hard constraints, output contracts, and escalation rules.
- [ ] Step 3: Verify the updated files are actionable for later company-specific adaptation.

## Chunk 6: Strategy And Script Hardening

### Task 6: Strengthen the strategy and script agents

**Files:**
- Modify: `/Users/apple/Desktop/video/agents/offer-strategist.md`
- Modify: `/Users/apple/Desktop/video/agents/script-architect.md`

- [ ] Step 1: Rewrite both files in a more executable prompt style.
- [ ] Step 2: Add stage-specific constraints, output contracts, and refusal conditions.
- [ ] Step 3: Verify the updated files are usable as reusable department-level prompts.

## Chunk 7: Project Scaffold

### Task 7: Add a reusable sample project structure

**Files:**
- Create: `/Users/apple/Desktop/video/projects/_project-template/README.md`
- Create: `/Users/apple/Desktop/video/projects/_project-template/brief/client-brief.md`
- Create: `/Users/apple/Desktop/video/projects/_project-template/strategy/offer-structure.md`
- Create: `/Users/apple/Desktop/video/projects/_project-template/scripts/master-script.md`
- Create: `/Users/apple/Desktop/video/projects/_project-template/storyboards/master-storyboard.md`
- Create: `/Users/apple/Desktop/video/projects/_project-template/masters/README.md`
- Create: `/Users/apple/Desktop/video/projects/_project-template/platform-versions/README.md`
- Create: `/Users/apple/Desktop/video/projects/_project-template/revisions/revision-log.md`

- [ ] Step 1: Create a reusable project directory template that mirrors the department workflow.
- [ ] Step 2: Seed each stage with a starter file so new projects can begin immediately.
- [ ] Step 3: Verify the scaffold exists and matches the production stages.

## Chunk 8: Visual And Production Hardening

### Task 8: Strengthen the visual planning and master production agents

**Files:**
- Modify: `/Users/apple/Desktop/video/agents/visual-planning-agent.md`
- Modify: `/Users/apple/Desktop/video/agents/master-video-producer.md`

- [ ] Step 1: Rewrite both files in a more executable prompt style.
- [ ] Step 2: Add stage-specific constraints, output contracts, and refusal conditions.
- [ ] Step 3: Verify the updated files are usable as reusable department-level prompts.

## Chunk 9: Adaptation And Revision Hardening

### Task 9: Strengthen the platform adaptation and revision control agents

**Files:**
- Modify: `/Users/apple/Desktop/video/agents/platform-adaptation-agent.md`
- Modify: `/Users/apple/Desktop/video/agents/revision-control-agent.md`

- [ ] Step 1: Rewrite both files in a more executable prompt style.
- [ ] Step 2: Add stage-specific constraints, output contracts, and refusal conditions.
- [ ] Step 3: Verify the updated files are usable as reusable department-level prompts.

## Chunk 10: Mock Project Validation

### Task 10: Validate the workspace with a realistic sample order

**Files:**
- Create: `/Users/apple/Desktop/video/projects/demo-neck-fan-launch/README.md`
- Create: `/Users/apple/Desktop/video/projects/demo-neck-fan-launch/brief/client-brief.md`
- Create: `/Users/apple/Desktop/video/projects/demo-neck-fan-launch/strategy/offer-structure.md`
- Create: `/Users/apple/Desktop/video/projects/demo-neck-fan-launch/scripts/master-script.md`
- Create: `/Users/apple/Desktop/video/projects/demo-neck-fan-launch/storyboards/master-storyboard.md`
- Create: `/Users/apple/Desktop/video/projects/demo-neck-fan-launch/masters/master-delivery-notes.md`
- Create: `/Users/apple/Desktop/video/projects/demo-neck-fan-launch/platform-versions/platform-adaptation-notes.md`
- Create: `/Users/apple/Desktop/video/projects/demo-neck-fan-launch/revisions/revision-log.md`
- Create: `/Users/apple/Desktop/video/projects/demo-neck-fan-launch/validation-summary.md`

- [ ] Step 1: Create a realistic sample ecommerce video order with unstable client input.
- [ ] Step 2: Fill each stage with a plausible output that follows the department flow.
- [ ] Step 3: Verify the sample demonstrates both first-pass delivery and structured revision handling.
