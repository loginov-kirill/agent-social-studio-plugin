---
name: content-studio
description: >-
  Plan, lint, package, upload media, and stage multi-channel social posts,
  short-form videos, carousels, and inbox replies in Agent Social Studio.
  Use when the user wants to draft content, manage their content calendar,
  upload media assets, stage omni-channel campaigns, or reply to inbox items.
---

# Agent Social Studio — Content Calendar & Campaign Workflow

Use the bundled `agent-social-studio_studio` Remote MCP server (`https://api.agentsocialstudio.com/mcp`) to plan, lint, package, and stage social content while preserving human-in-the-loop approval safety.

## 1. Load Workspace Context & Brand Rules First
1. Call `studio_get_workspace_overview` to inspect connected channels, active workspace timezone, storage quota usage, and queued calendar items.
2. Call `studio_get_brand_rules` and `studio_get_creator_strategy` to align every draft with the workspace's voice rules, banned terms, content pillars, recurring series (`studio_list_series`), and `TOFU / MOFU / BOFU` targets.
3. Call `studio_get_activity_history` before writing hooks or replies so you never duplicate recent angles or openings.

## 2. Mandatory Guardrail Linting & Packaging Validation
1. **Lint Every Draft (`studio_lint_content`)**:
   - Pass every standalone post, video caption, carousel slide, and inbox reply through `studio_lint_content` before staging.
   - Fix any flagged PII, leaked secrets, typographic AI tells, or channel length violations before proceeding.
2. **Validate Standalone Packaging (`studio_validate_packaging`)**:
   - Score standalone posts, Reels, Shorts, and PDF carousels across Hook clarity, Above-the-Fold truncation (`240c` X, `210c` LinkedIn, `75c` Instagram, `65c` YouTube Shorts), Proof-Over-Claims density, and Singular CTA discipline (target score `>= 80/100`).

## 3. Local-First Video Masters & Media Vault Uploads (`VIDEO_MASTER_MUST_STAY_LOCAL`)
1. **Full Video Masters Stay Local:** For full-resolution Reels, Shorts, and video clips, ALWAYS register the local file on the creator's machine via `studio_register_local_media` (`VIDEO_MASTER_MUST_STAY_LOCAL`). Never upload full video masters directly to cloud S3.
2. **Static Images, PDF Carousels & Small Previews (`<= 12 MiB`):** Request a tenant-isolated presigned upload target via `studio_presign_media_upload` (`filename`, `contentType`, `sizeBytes <= 12 MiB`), upload the image/PDF/preview proxy, and confirm integrity via `studio_finalize_media_upload` to obtain the `mediaAssetId`.

## 4. Stage Single Slots or Multi-Channel Waterfalls (`pending_review`)
1. Check open calendar slots via `studio_get_posting_schedule` (or configure recurring weekly windows via `studio_update_posting_schedule`).
2. For multi-channel launches, call `studio_plan_repurposing_waterfall` to adapt a core thesis across X, LinkedIn, Threads, Instagram Reels/Stories, YouTube Shorts, and TikTok with staggered timing.
3. Stage drafts via `studio_stage_scheduled_item` or `studio_create_omni_campaign`. All newly staged items enter `pending_review` behind the workspace owner's cryptographic SHA-256 human approval lock in the Agent Social Studio Web UI (`https://agentsocialstudio.com/app`).

## 5. Inbox Triage & Versioned Workspace Skills
- **Inbox**: Fetch pending comments/mentions via `studio_get_unanswered_inbox`, lint concise human replies via `studio_lint_content`, and stage them for review with `studio_stage_inbox_replies`.
- **Workspace Skills**: Inspect or version custom workspace playbooks with `studio_list_skills`, `studio_get_skill`, `studio_upsert_skill`, and `studio_restore_skill_revision`.
