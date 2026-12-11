# Margin Overflow — Weekly Publishing Plan

**Goal:** publish at least one post every week, starting the week of 14 Dec 2026.

Folders that start with `_` (like `_planning/` and `_drafts/`) are not published by Jekyll, so this plan and unfinished drafts stay off the live site.

---

## 1. Where things stand

| Year | Posts |
|------|-------|
| 2015–2017 | 11 |
| 2024 | 2 (Attention explainer, Learn PyTorch #1) |
| 2026 | 2 (both on 19 Feb, Product Development Engineer series) |

Most posts come in bursts with long gaps between them. Writing is not the problem; a steady habit is. The plan below fixes three things:
a **set publish day**, a **list of topics to pick from**, and **finished posts kept in reserve** for busy weeks.

---

## 2. Weekly routine (about 3–4 hours a week)

Publish day: **Thursday** (as most recent posts were).

| Day | Task | Time |
|-----|------|------|
| Mon | Pick the topic from the calendar below and write a 3-line outline (hook, main point, takeaway) | 15 min |
| Tue | Research and gather code or diagrams | 45 min |
| Wed | Write the first draft in `_drafts/` (start from `_drafts/_post-template.md`) | 90 min |
| Thu | Edit, check locally (`bundle exec jekyll serve --drafts`), move to `_posts/YYYY-MM-DD-slug.md`, push | 45 min |
| Fri | Share on LinkedIn / X; note anything to follow up in the backlog | 15 min |

**Rules**
- **Small posts count.** 400–700 words is fine. Deep dives (1,200+ words) at most every other week.
- **Keep 2 finished posts in reserve.** If a week goes badly, publish one of those instead of skipping.
- **Never miss twice.** If a week is missed, the next post is a short one, sent that week.
- **Planning time:** 30 minutes on the last Sunday of each month to update the calendar and backlog.

---

## 3. Weekly topic types

Rotate four kinds of post so no week starts from scratch:

| Type | What it is | Length | Ongoing series |
|------|------------|--------|----------------|
| **A — Engineer's Craft** | One of the eight pillars, with a real story and an exercise | 800–1,200 | Product Development Engineer |
| **B — Hands-on** | Runnable code, one concept per post | 500–900 | Learn PyTorch |
| **C — Paper / Idea Explainer** | Plain-language walk-through with analogies and Mermaid diagrams | 1,000–1,500 | in the style of "Attention is all you need" |
| **D — Short Note** | A lesson, a tool, a decision, a book note | 300–600 | Margin Notes |

Repeating cycle: **A → B → C → D**.

---

## 4. 13-week calendar (Q1 cycle)

| # | Publish (Thu) | Type | Title (working) | Category |
|---|---------------|------|-----------------|----------|
| 1 | 17 Dec 2026 | D | Shipping weekly: why I'm committing to one post a week | productivity |
| 2 | 24 Dec 2026 | B | Learn PyTorch #2: Tensors, the building blocks | pytorch |
| 3 | 31 Dec 2026 | D | 2026 in review: what AI-assisted engineering changed for me | productivity |
| 4 | 07 Jan 2027 | A | Pillar 1 in practice: tracing a feature from business goal to code | productivity |
| 5 | 14 Jan 2027 | B | Learn PyTorch #3: Datasets and DataLoaders | pytorch |
| 6 | 21 Jan 2027 | C | Scaling laws, explained without the math | AI |
| 7 | 28 Jan 2027 | A | Pillar 3 in practice: defining "done" beyond merged code | productivity |
| 8 | 04 Feb 2027 | B | Learn PyTorch #4: Building a model with `nn.Module` | pytorch |
| 9 | 11 Feb 2027 | D | Decision-making revisited: intuition vs. data, ten years later | productivity |
| 10 | 18 Feb 2027 | C | How retrieval-augmented generation (RAG) works | AI |
| 11 | 25 Feb 2027 | A | Pillar 5 in practice: thinking in systems, not tickets | productivity |
| 12 | 04 Mar 2027 | B | Learn PyTorch #5: The training loop, line by line | pytorch |
| 13 | 11 Mar 2027 | D | Quarter retro: what 13 weekly posts taught me | productivity |

Over the holidays (weeks 1–3) the posts are lighter on purpose. Write weeks 4 and 5 early in that period; they become the first two reserve posts.

---

## 5. Backlog (pull from here to swap or add)

**Product Development Engineer (remaining pillars)**
- Pillar 2: Wearing multiple hats without losing depth
- Pillar 4: Start from customer problems: running a 30-minute customer interview
- Pillar 6: When to decide and when to escalate: a simple decision matrix
- Pillar 7: Explaining technical debt in business language
- Pillar 8: Building deep domain knowledge in 90 days

**Learn PyTorch**
- #6 Evaluation and metrics · #7 Saving, loading, and serving a model · #8 Fine-tuning a pretrained model

**Paper / idea explainers**
- BERT · LoRA · Mixture of Experts · Chain-of-thought prompting · Agents and tool use

**Short notes**
- Revisiting old posts: ELK stack, CI, and Ansible in 2027 · My AI-assisted writing workflow · Book notes · Shared understanding in agile teams, revisited

---

## 6. Tracking

Fill in the log each Thursday.

| Week | Planned | Published? | Link | Notes |
|------|---------|------------|------|-------|
| 1 | Shipping weekly | ☐ | | |
| 2 | PyTorch #2 | ☐ | | |
| 3 | 2026 in review | ☐ | | |
| 4 | Pillar 1 | ☐ | | |
| 5 | PyTorch #3 | ☐ | | |
| 6 | Scaling laws | ☐ | | |
| 7 | Pillar 3 | ☐ | | |
| 8 | PyTorch #4 | ☐ | | |
| 9 | Decision-making revisited | ☐ | | |
| 10 | RAG explainer | ☐ | | |
| 11 | Pillar 5 | ☐ | | |
| 12 | PyTorch #5 | ☐ | | |
| 13 | Quarter retro | ☐ | | |

**Success for the quarter:** 13 or more posts, no two weeks missed in a row, 2 posts in reserve at the end of March.
