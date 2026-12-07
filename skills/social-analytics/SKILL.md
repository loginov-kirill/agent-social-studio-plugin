---
name: social-analytics
description: >-
  Audit social health, outlier velocity multipliers, save-to-like ratios,
  TOFU/MOFU/BOFU funnel balance, and 48-hour post-mortem diagnostics in
  Agent Social Studio. Use when the user asks why content grew or stalled,
  wants analytics insights, or needs data-backed editorial recommendations.
---

# Agent Social Studio — Analytics & Outlier Diagnosis Workflow

Use the bundled `agent-social-studio_studio` Remote MCP server to turn raw channel metrics into concrete editorial decisions.

## 1. Full Workspace Health & Coverage Check
1. Call `studio_get_social_health` to inspect:
   - Overall **Social Health Score (`0–100`)**
   - Scheduled queue runway per channel (identifying channels with empty upcoming slots)
   - Telemetry freshness across follower snapshots, post metrics, comments, and stories.

## 2. Outlier Velocity & Prime-Window Analysis
1. Call `studio_get_analytics_insights` (optionally filtered by `channel`) to retrieve:
   - Follower growth trajectories and net deltas
   - **Outlier Multiplier ($M = V / \widetilde{V}$)** comparing each post's views/impressions against the channel's rolling median
   - **Save-to-Like & Bookmark Ratios** (separating high-trust practitioner breakdowns from shallow reach)
   - Empirical best-performing posting hours in UTC and workspace local time.

## 3. Funnel Balance & 48-Hour `2x2` Post-Mortem
1. Call `studio_get_funnel_balance` to compare the active calendar against the recommended `50% TOFU (Reach) / 35% MOFU (Trust & Saves) / 15% BOFU (Conversion)` split.
2. Call `studio_diagnose_posts` to classify recent posts into actionable quadrants:
   - **Scale Winners** (`>= 1.6x` reach + high saves): Expand across remaining channels via `studio_plan_repurposing_waterfall` and schedule a follow-up episode in the same series (`studio_upsert_series`).
   - **Hidden Gems** (`< 0.85x` reach + high save-to-like ratio): Strong core insight held back by weak opening packaging — rewrite the hook/cover and re-test after 21 days.
   - **Empty Reach Traps** (`>= 1.6x` reach + low saves/profile clicks): Avoid shifting core brand pillars toward off-audience novelty.
   - **Thesis Misses** (`< 0.85x` reach + low saves): Retire the angle and test a sharper audience pain point from `studio_get_creator_strategy`.
