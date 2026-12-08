---
name: practical-learning-handbook
description: >-
  Generates and iterates work-oriented study handbooks (L1 practical mastery):
  thin workflow + concept/ops/read subdocs, stage-only navigation, operable pass
  criteria, conversational intake, learning-point detail tiers (thick/thin,
  else standard), and learning-time fixes (notes-first, promote sparingly). Use
  when creating/auditing a learning handbook, study guide, 学习手册, study/
  docs, regenerating a handbook like highway-mobile/study, or when the learner
  is stuck on a handbook step and wants the doc improved.
---

# Practical Learning Handbook

Generate and maintain a **work-oriented** learning handbook for an experienced
developer learning a new stack/repo/topic. Not interview cram sheets.

**Scope**: topic-agnostic (backend, frontend, infra, tools…).  
**Reference example** (structure & quality bar only—do **not** copy its tech stack):
a mature `study/` shaped like `highway-mobile/study/`（目录 + 工作流 + 概念/实操/跟读）.

Also read in this skill folder: `prompt-starter.md`, `templates.md`, `quality-checklist.md`.

## Modes

| Mode | When | Goal |
|------|------|------|
| **Generate** | New handbook / major regenerate | Dialogue intake → outline → learning-point tiers → write |
| **Iterate** | Learner stuck, “太笼统”, “按手册报错”, “加厚” | Fix docs with minimal churn; notes-first for one-off failures |

Do not re-run full generation for a single stuck step.

---

## When invoked (Generate)

**Do not** open with a giant fill-in form. Use **short dialogue** (1～2 questions per turn). Full script: `prompt-starter.md`.

### Phase A — Conversational intake (before heavy scan/write)

Walk through (merge turns if user already answered):

1. Stack + topic/repo + L1 goal  
2. Capability checklist: 会 / 会一点 / 不会（adapt items to topic; IDE, CLI, Git, data/API client, debugger, etc.）  
3. Environment constraints (local only / practice server; existing infra; red lines)  
4. 1～3 worry keywords（生疏点）  
5. Brief echo-back confirmation → then scan  

If user says「按你默认」: infer from worry keywords; prefer 标准; mark deploy/deep ops 薄·后置 unless they asked for it—and **state assumptions**.

### Phase B — Outline + learning-point list (stop)

1. Scan repo lightly: modules, runnable entrypoints, golden path, traffic lights.  
2. Propose **adaptable stages**（**≤8，非固定八阶段**）: merge/split/rename to fit topic and L1; cover delivery lifecycle, not only reading code.  
3. List planned **learning points**（约 8～15 条）= intended C/O/R（and key refs）, **grouped by stage**, numbered.  
4. Pre-mark 【建议厚】from intake worries.  
5. **STOP** — do not bulk-write thick labs yet（thin `目录/00/Fx` shells OK）.

### Phase C — Detail confirmation (by learning point)

Explain three tiers once, then ask for a **short reply** (not a full table to fill):

| 档 | Meaning |
|----|---------|
| **厚** | Copy-paste steps, capped failure rows, acceptance funnel; teach tool primitives if pass needs them |
| **标准** | **Default for anything unmentioned** — operable pass ↔ steps, not encyclopedic |
| **薄·后置** | Skip/defer; shrink or defer pass items so nothing requires untaught skills |

User reply shape: `厚：3,7,8` and/or `薄：12`（rest = 标准）. Soft-cap: suggest ≤3～5 厚.  

Derive each Fx 详略 from its points（all 薄 → stage 薄·后置; any 厚 → note in 目录排期）.

### Phase D — Write

Write per confirmed tiers (`templates.md`) → optional entrypoint map → `手册生成说明.md` → link from 目录 → navigation + `quality-checklist.md`.

---

## When invoked (Iterate)

1. Identify intent: too thin / can't follow / failed while following doc / thicken points / audit only.  
2. Unblock in chat with a concrete fix.  
3. **Record decision** (below)—default `笔记/`, promote sparingly.  
4. Edit owning subdoc (+ Fx links if needed); short checklist on touched paths.  
5. Reply: what changed (or only noted) + resume step.

### Failure / stuck → where to write

```text
卡住或报错
  ├─ 手册步骤写错/写缺     → 修正主路径（优先）
  ├─ 高概率、按本文会再踩   → 手册「失败时」加一行（每 Step ≤3～5 行）
  └─ 环境特有 / 长排查过程 → 只写入 笔记/
                             建议升格：先提案一行，确认后再改手册
```

Prefer fixing the happy path. No long triage novels in 实操/跟读.

---

## Hard principles

1. **L1 = can deliver**: pass checklists + artifacts in `笔记/`; not “know everything”.  
2. **Stages are adaptive**（≤8 cap）: workstation → deps → run minimal → change behavior → collaboration → quality/debug → deploy (often deferred) → graduation—**names/count follow the topic**.  
3. **Detail tiers chosen on learning points**, stages only organize the list.  
4. **Content A/B/C**: A = repo-specific in 实操/跟读; B = goal+pass+search keywords; C = named defer.  
5. **Doc layout** (roles > exact names): `目录`, `00`, `工作流/F*`, `概念/`, `实操/`, `跟读/`, `参考/`, `笔记/`; `手册生成说明.md` = **learning-assist prompts first**, generate/meta brief; optional entrypoint map if ≥2 runnables.  
6. **Workflow order**: 要掌握什么 → 去做什么 → 过关标准 → 未过关时.  
7. **Navigation**: stage jumps only via 工作流; subdocs 「学完后回 Fx」; no cross-stage fake next.  
8. **Pass operable** + **跟读 quality floor** (file/UI list, required path A, observe points, ≤8 takeaways, 卡点, note template).  
9. **0→1 lab contract** when claiming 照着做: variables, linear steps, skip table,「在干什么」, step acceptance, capped failures.  
10. **Acceptance funnel** + **probe path = runtime path**.  
11. **Idempotent ops** + **config/env layering** + **multi-entrypoint map** when applicable.  
12. **Traffic lights**; concepts = prior-stack map; main path short; runbook tone; example ≠ required stack.  
13. **Dialogue over forms** for intake and tier confirm; tables only as optional summary after answers.

---

## Generation procedure

```text
Dialogue intake (能力/目标/环境/生疏点) → echo-back
  → map repo (lights + golden path + entrypoints)
  → propose adaptive stages F1…Fn (≤8) + numbered learning points (8～15)
  → STOP: 厚：a,b / 薄：c  （未提 = 标准；建议厚已标）
  → write 目录 + 00 + thin 工作流
  → write C/O/R per point tier; link from owning Fx
  → optional 参考/入口地图
  → 目录起步顺序 + 加厚排期（厚学习点）
  → 手册生成说明.md + 目录链接
  → navigation + checklist
```

### Subdoc ownership

| Kind | Typical content | Nav back to |
|------|-----------------|-------------|
| 概念 C* | Prior-skill analogies | Owning Fx |
| 实操 O* | Install/run/config | Owning Fx |
| 跟读 R* | File/UI anchors, observe/edit | Owning Fx |

Same-stage sequential links OK. Cross-stage: “open from Fy later”.

### First vertical slice

If huge: after tier confirm, ship `00` + early Fx + key samples first; expand later. Never invent paths—verify in repo.

---

## Anti-patterns

- Giant intake/tier spreadsheets as the only UX  
- Fixed “must be eight stages” for every topic  
- Choosing thickness only by stage when points are clearer  
- Syllabus without operable labs; pass with no steps; symbol-only 跟读  
- Auto-thickening everything; writing thick labs before confirmation (unless user waived)  
- Triage dumps into 实操; leaving doc bugs only in chat  
- Copying example handbook tech stack; editing unrelated product code while generating  

---

## Done means

### Generate

- [ ] Dialogue intake done (or user waived with stated defaults)  
- [ ] Learning-point tier confirm done（厚/薄 明示，其余标准）或用户跳过  
- [ ] `quality-checklist.md` critical items pass  
- [ ] `手册生成说明.md` present (learning-assist first)  
- [ ] User told: entry path + week-1 order + which **learning points** are 厚  

### Iterate

- [ ] Learner can resume from a named step  
- [ ] Notes and/or handbook updated per decision tree  
- [ ] No pass↔steps regression on touched docs  
