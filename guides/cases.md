# REF-22 · 从游戏案例提取可测试的设计

[首页](../README.md) · [游戏成瘾性与复玩](replay.md) · [参考目录](../references/README.md)

先写出玩家在两个互斥选项之间的犹豫，再决定需要怎样的地图、单位与镜头。下列实验是设计提案。商店评价和作者标题都不能证明某一机制让人重玩。

## 两条实机参考

| 直接来源 | 片段中能看到的内容 | 值得验证的问题 |
|---|---|---|
| [yogurt_123 · 纯 AI 做的肉鸽塔防](https://www.bilibili.com/video/BV1FbysziEmW/) | 约 00:08 岛屿全景与多入口，00:12 前后商店补给，00:20 弯道交叉火力，随后出现三选一强化 | 同样的钱用来补缺口、扩大覆盖或押注下一次成长，能否产生不同布阵？ |
| [羊脂球_菌 · 军团塔防](https://www.bilibili.com/video/BV1ziy4zBEVD/) | 00:15 分支天赋，13:20 六边形布建，32:24 采石场，41:48 多块阵地与射程，56:52 选项含解锁矛兵，62:29 生产与防御共用空间 | 临时关闭局外属性成长，玩家还会为下一次领地规划主动重开吗？ |

以上为抽看的公开片段。第一条只看到开头约半分钟，第二条按时间点抽看。保留原链接与观察，未归档视频文件。

## 四个可以分别验证的原型

| 原型 | 最小规则 | 观察什么 | 何时推翻 |
|---|---|---|---|
| 选择下一场的对手 | 两支队伍只够截住一支，其余加入决战 | 玩家能否预测留下谁会改变决战打法 | 每次都先清同一支，与构筑无关 |
| 借用另一体系 | 只能借一个能力，交给一名现有单位 | 是否换了部署、攻击顺序或触发方式 | 只比较面板伤害 |
| 前线远征 | 中心与外部据点共享一支预备队 | 是否主动撤守、换线、断补给 | 地图拉大后只增加拖动距离 |
| 以战养城 | 同一块地今天生产或今天布防 | 玩家是否根据下一批威胁调整投资 | 开局固定攒钱或永远只买火力 |

**一个反例**。初版守点试验中，守住门口攒资源也能直接击破两侧目标，扩张缺少理由。可比较两种规则，一种出击始终同效，另一种让有人驻守的前哨延长出击范围。保留原地防守也能获胜的路线，观察是否有人根据战况改选。自动通关只能验证流程，无法回答玩家是否喜欢这种取舍。

## 长期案例库

| 研究问题 | 对照来源 | 迁移时的限制 |
|---|---|---|
| 未来的遭遇能否由当下选择改变 | [Slay the Spire](https://store.steampowered.com/app/646570/) · [Mega Crit 复盘](https://www.gdcvault.com/play/1025731) · [Into the Breach](https://store.steampowered.com/app/590380/) | 先让玩家看懂下一步威胁，再测试是否会为它改招 |
| 两套能力如何产生新解 | [Monster Train](https://store.steampowered.com/app/1102190/) · [Element TD 2](https://store.steampowered.com/app/1018830/) · [TFT 设计复盘](https://teamfighttactics.leagueoflegends.com/en-us/news/dev/dev-teamfight-tactics-reckoning-learnings/) | 记录玩家实际用出的组合，区分内容数量与有效策略 |
| 扩张怎样影响下一场交战 | [Rogue Tower](https://store.steampowered.com/app/1843760/) · [Against the Storm 开发复盘](https://eremitegames.com/cycles-reforged-update/) | 记录扩张后改变了哪条路线、哪种收益和哪项责任 |
| 经济和即时战力如何冲突 | [Legion TD 2 手册](https://beta.legiontd2.com/manual/) · [PvE 调整](https://store.steampowered.com/news/posts/?appids=469600&enddate=1752716835&feed=steam_community_announcements) · [Thronefall 主创访谈](https://www.gamedeveloper.com/design/mastering-minimalism-and-layering-complexity-with-strategy-game-thronefall) | 单人模式要重新检验投资回收期和操作负担 |
| 防线失守能否产生第二次决定 | [They Are Billions](https://store.steampowered.com/app/644930/) · [Cataclismo](https://store.steampowered.com/app/1422440/) | 比较立即结束与局部失守后可撤退的体验 |
| 玩家为什么离开安全区 | [Dome Keeper](https://store.steampowered.com/app/1637320/) · [The Riftbreaker](https://store.steampowered.com/app/780310/) | 衡量出去的收益、守方的代价和能否提前判断回程 |
| 地形、密度与光影怎样传递威胁 | [Creeper World 4](https://store.steampowered.com/app/848480/) · [Diplomacy is Not an Option](https://store.steampowered.com/app/1272320/) · [Age of Darkness](https://store.steampowered.com/app/1426450/) | 关掉标记后，让玩家指出危险来源和下一处交战点 |

再读 [REF-19](../references/notes/ref19-td-core-mechanics-and-lighting-identity.md) 的八个单机制案例。植物大战僵尸、Bloons TD 6、Emberward、Thronefall、Mindustry、Rogue Tower、Infinitode 2、Isle of Arrows 各取一项做对照。旧研究的四个原型与出处已在上方整理，项目特有的胜率、存档和测试入口不迁移。
