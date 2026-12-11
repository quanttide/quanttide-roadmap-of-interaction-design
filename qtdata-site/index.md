# QtData Site 路线图

一格一验收，顺序由洞察撑着。档案侧五篇在 `data/profile/qtdata-site/`，文件与本仓同名。

## 读者与目标（本次定的）

- **读者是自己人**：先让内部的人明白这个产品是什么、有哪几个端、各自干什么；对外营销叙事等有了再谈。
- **没有的事实不写**：团队背书、客户案例、数据指标这类当前无素材的内容一律不上站，有了再加。
- **站的性质是内部地图**：一屏说清「量潮数据是什么」并给出端的分岔，不承担卖点包装。

## 顺序

1. 首屏说清产品是什么（结构层：定位句）
2. 端地图常驻首屏（骨架层：五个端各一行）
3. 每个端下面列它能做的事（结构层：第二层）
4. 按 Nielsen 十条自评一遍（判据层，按内部读者重写判据）
5. 视觉四项收一遍（表面层）

前四格都在补「内部人看不明白」这件事；视觉最后，因为版面救不了缺内容的首屏。

## 两道发布门（每次改完都跑）

- **新人能说清**：没参与过这个产品的人看完首屏，能说出它干什么、五个端各自干什么、自己该去哪个端；
- **两步可达**：从进页到点进任一端 ≤ 2 次点击，且不滚动。

## 分篇

- [ux-structure.md](ux-structure.md)：格 1 定位句、格 3 端下功能
- [ui-skeleton.md](ui-skeleton.md)：格 2 端地图
- [ux-heuristics.md](ux-heuristics.md)：格 4 十条自评
- [ui-surface.md](ui-surface.md)：格 5 视觉四项

## 依据

档案（`data/profile/qtdata-site/` 四篇）与仓内现状：`src/site/src/App.tsx` 70 行，只有 `section.hero`（一句「量潮数据云」）与 `section.clouds`（产品名列表）；端的真实构成见 `src/{site,lite,studio,cli,provider}` 与 README 的仓库结构。归属仓：`quanttide-data/apps/qtcloud-data/src/site`。
