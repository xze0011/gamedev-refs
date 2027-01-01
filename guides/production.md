# 跨项目制作检查单

[首页](../README.md) · [全部原始编号](../references/README.md) · [重玩专题](replay.md)

## 先确定玩家能看见什么

- **交互和镜头**。把最常用的操作放在一次输入内。用默认视角检查选中、执行、取消、失败和恢复。对比全局与近景能看到的新信息，检查边缘滚动、缩放锚点、快捷键与输入焦点。操作可以研究《魔兽争霸 3》的选择、连续放置与撤销习惯，界面按自己的设备和玩家任务设计。
- **界面**。在开始、战斗、暂停、结算各截一张图。让新玩家说出当前目标、最大风险和下一步。行动前显示成本和影响范围，行动后让变化出现在产生影响的对象上。详见 [REF-16](../references/notes/ref16-td-roguelite-frontend-ux.md)。
- **技能选择**。从 [REF-06 上游目录](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/2edd54a2af7234030770e862b155057df79988be/skills) 查对应 SKILL.md。塔防路径和克制读 [tower-defense](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/2edd54a2af7234030770e862b155057df79988be/skills/genres/tower-defense/SKILL.md)，镜头读 [camera-systems](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/2edd54a2af7234030770e862b155057df79988be/skills/disciplines/camera-systems/SKILL.md)，界面读 [game-ui-ux](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/2edd54a2af7234030770e862b155057df79988be/skills/disciplines/game-ui-ux/SKILL.md)，手感读 [game-feel](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/2edd54a2af7234030770e862b155057df79988be/skills/disciplines/game-feel/SKILL.md)，资产读 [create-game-assets](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/2edd54a2af7234030770e862b155057df79988be/skills/disciplines/create-game-assets/SKILL.md)。先核对引擎、版本和项目要求。

## 战斗表现

把一次动作拆为预备、释放、传播、命中、反应、恢复。逐段检查谁出手、打到谁、发生什么变化、什么时候能再次行动。近战可以用重心越过支撑脚表现承诺，远程可以用蓄力和后坐呈现发射。让动作在没有伤害数字时也能读懂。

- [REF-04、13](../references/notes/ref13-game-feel-and-glsl-shaders.md) 对比冷暖、明暗、顿帧、震动、受击位移、形变与缓动。先单独试，再组合。把表现效果和实际碰撞结果分开检查。
- [REF-15](../references/notes/ref15-earth-poison-vine-vfx.md) 观察岩拱的推进方向、毒藤的缠绕对象和毒雾的持续范围。换成灰度后，仍应能区分瞬发、控制与持续伤害。
- [REF-18](../references/notes/ref18-noahduck-game-feel-taxonomy.md) 检查动作容错、声音的强弱与留白、镜头运动和帧稳定性。用静音及降低动态效果的条件再测一次关键提示。

<a id="art"></a>
## 美术、渲染与工程

| 环节 | 最小验证 | 深入阅读 |
|---|---|---|
| 美术方向 | 用同一机位比较地面、主角、一个交互物和一个威胁。先看轮廓、比例和明暗，再看材质 | [美术选型](art-direction.md) |
| 建模与导出 | 按最终显示尺寸确定细节。验证单位、轴向、原点、UV、法线、贴图、动作及引擎回读 | [REF-14](../references/notes/ref14-blender-ai-3d-rules.md) |
| 特效方案 | 先确定轮廓、时间和遮挡范围，再选网格、粒子或流体。用密集场景测试退场 | [REF-07/08](../references/notes/ref07-08-vfx-and-fluid.md) · [REF-17](../references/notes/ref17-glsl-studies-vfx-catalog.md) |
| 性能与可读性 | 分别测冷启动、首次施法、密集战斗、暂停恢复。把慢帧和对应的实机画面一起交付 | [REF-18 图四](https://x.com/noahduck283/status/2127948342420492335/photo/4) |
| 光影与玩法 | 同一处在安全、预警和危机下能否辨认方向和行动对象 | [REF-19](../references/notes/ref19-td-core-mechanics-and-lighting-identity.md) |
| 素材与来源 | 登记来源页、作者、取得日期、具体版本、许可文本、用途及再分发限制。历史价格和授权结论需在使用时复核 | [REF-20 历史核对](../references/notes/ref20-megascans-free-assets.md) · [许可记录](../references/licenses/) |

## 新增参考的最小记录

记录编号、来源与作者、原始时间点、直接观察、设计推断、适用品类、反例、验证方式及许可。只有标题或转述时明确标注。项目约束放在项目自己的文档里。把本库新增条目同时加入编号目录和机器索引。
