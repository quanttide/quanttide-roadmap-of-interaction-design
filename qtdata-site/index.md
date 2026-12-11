# QtData Site 路线图

一格一验收，顺序由洞察撑着。档案侧五篇在 `data/profile/qtdata-site/`，文件与本仓同名，查档与查活不走两套。

## 顺序

1. 首屏补齐四问（结构层：内容清单）
2. 三个去处入口常驻（骨架层）
3. 产品段每项给「解决什么问题」（结构层：第二层内容）
4. 按 Nielsen 十条自评一遍（判据层）
5. 视觉四项收一遍（表面层）

前四格都在补「该给的没给」——店招当前的问题不是给多了，是读者问的三问她找不到答案。视觉放最后，因为版式救不了缺内容的首屏。

## 两道发布门（每次改完都跑）

- **能复述**：陌生人看完第一屏能说出「这里卖什么」，并说出自己下一步该点哪；
- **两步可达**：从进页到点进任一去处 ≤ 2 次点击，且不滚动。

## 分篇

- [ux-structure.md](ux-structure.md)：格 1 首屏四问、格 3 产品段第二层
- [ui-skeleton.md](ui-skeleton.md)：格 2 三个去处入口
- [ux-heuristics.md](ux-heuristics.md)：格 4 十条自评
- [ui-surface.md](ui-surface.md)：格 5 视觉四项

## 依据

档案（`data/profile/qtdata-site/` 四篇）与仓内现状：`src/site/src/App.tsx` 70 行，只有 `section.hero`（一句「量潮数据云」）与 `section.clouds`（产品名列表），角色分岔与去处入口尚未在上层表达。归属仓：`quanttide-data/apps/qtcloud-data/src/site`。
