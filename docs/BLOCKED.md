# BLOCKED.md — 待裁决清单

## 1. VCMI config/creatures/*.json 无生物数值字段（已降级，非阻塞）
- 实测（2026-08-02）：develop 分支、tag 1.7.4、1.5.7、roe-demo mod 的城堡/据点/元素生物 JSON 均只有
  index/level/faction/upgrades/abilities/graphics/sound/shots 等字段，**没有 attack/defense/damage/health/speed**。
- 原因：VCMI 运行时生物数值来自 H3 原版游戏本体数据文件（lod），config JSON 仅做增量覆盖，数值不入库。
- 已执行替代方案（第二阶段）：批量抓取 HoMM3 权威 wiki（heroes.thelazy.net）的 `Creature table row` 模板，
  145 个生物全量数值（与 VCMI 生物 key 一一对应），来源标注于 PROGRESS.md 对照表。
- 宝物效果量化字段同样不在 artifacts.json（仅 index/type），宝物数据取自 wiki `ArtifactNewSB` 模板（101 件）。

## 2. VCMI 仓库不含 H3 素材；「字面一比一」超出单会话能力边界（领导已确认，非阻塞）
- 实测：VCMI 仓库 39MB，仅代码（31 万行 C++）+ UI 教学视频 + roe-demo 演示 mod；H3 生物/地图/音乐素材在正版游戏 .lod 文件，仓库下载不到；VCMI 无 Emscripten/Web 编译支持。
- 领导已拍板：素材用 VCMI 仓库现有素材 + Kenney（CC0），验收按「尽可能一比一」执行。
- 本阶段交付：数据全量还原（145 生物/101 宝物/7 资源/9 阵营）+ 核心玩法还原 + 像素风画面，单文件 heroes3.html 108KB。
- 如后续要继续逼近字面一比一：需要正版 H3 数据文件 + 长期多阶段工程（无法单会话完成）。

## 无其他待裁决事项。

## 3. 第三阶段未实现功能（已如实记录，非阻塞）
- H3 全功能对照清单见 PROGRESS.md「未实现清单」：多英雄/酒馆、地下层/传送门/海战、宝屋、
  全 70+ 魔法与 AI 施法、六边形战场/攻城城墙、热座多玩家、难度选择等。
- 均为增量工程项，可按优先级分批在后续阶段实现。
## 4. 第四阶段说明（非阻塞）
- 地图兵种精灵：wiki 为 webp 格式，node/浏览器无内置解码器，未内嵌（战斗/城镇已用原版 PNG 头像替代）。
- 战场为 12×8 方格（非原版 15×11 六边形），六边形渲染留待后续阶段。
- 原版地图地形图块在游戏 .lod 文件（VCMI 仓库与 wiki 均无完整 tileset），地形沿用 Kenney 瓦片。
## 5. 第七阶段说明（非阻塞）
- 未实现清单 13 项已全部实现（见 PROGRESS.md 第七阶段）。
- 剩余如实项：六边形战场、自绘地图编辑器、音效、联网对战、webp 地图精灵。
## 6. 第九阶段说明（非阻塞）
- 28 技能/船与海战/灯塔/急救帐篷/英雄赎回/战役自绘地图/图标 wiki 化已全部实现（PROGRESS 第九阶段）。
- 唯一剩余：联网实时对战（需服务器组件，超出单文件范围，已有存档异步对战替代）。