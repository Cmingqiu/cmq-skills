# 本地 tracker 映射

上游技能（`to-spec`、`to-tickets`、`wayfinder`）说的「issue tracker」「发布」「抓取票」在这里一律解释为 `.scratch/` 下的文件操作——本仓库没有外部 tracker。模板、切片规则、写法以原技能为准，这里只放本地约定。

## Spec

`.scratch/<feature-slug>/spec.md`，状态行 `ready-for-agent`。

## 实现票

- 一张票一个文件：`.scratch/<feature-slug>/issues/NN-<slug>.md`，按依赖顺序从 `01` 编号。
- 状态只有两个：`ready-for-agent`、`done`。
- **frontier** = 所有 blocker 已 `done`、自己还不是 `done` 的票。

## 决策工单（大工程）

- 地图：`.scratch/<effort>/map.md`，正文结构按 `wayfinder` 的 map body 写。
- 决策票：`.scratch/<effort>/decisions/NN-<slug>.md`，加 `Type:`（research / prototype / grilling / task）、`Status:`（claimed / resolved）、`Blocked by:` 三行；开工前标 `claimed`，答案追加在 `## Answer`、标 `resolved`，再把要点回填 map 的「已决事项」。
- **frontier**：扫 `decisions/` 里未 resolved、无未完成 blocker、未 claimed 的文件，编号小的先做。
- **收口**：frontier 为空，且剩下的 fog 写不出新决策票 → 进阶段 2 写 spec。

## 归档

`.scratch/` 默认不入库（开工时确保 `.gitignore` 里有它）；要归档就整目录移进 `docs/`。
