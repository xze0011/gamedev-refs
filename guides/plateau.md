# REF-25 · Project PLATEAU｜日本真实城市 3D 数据

[首页](../README.md) · [原帖线索](https://x.com/kabumaru555/status/2138271387579977777/video/1) · [日本国土交通省入门指南](https://www.mlit.go.jp/plateau/start-guide/)

适合从真实街区起步的驾驶、探索、城市模拟和场景原型。先用街道宽度、建筑体量、路口和地形验证路线。近景门面、室内、碰撞、导航、招牌和灯光要单独验收。原帖中的京都视频和 AI 制作过程未经复核，不作为素材来源。

## 找一段街区

| 任务 | 入口与检查项 |
|---|---|
| 浏览城市 | 从[官方指南](https://www.mlit.go.jp/plateau/start-guide/)打开 PLATEAU VIEW。先确认目标区域建筑、道路、地形、纹理和细节等级，避免按一张宣传图估计全城精度。 |
| 下载 | [G 空间信息中心的 PLATEAU 专区](https://front.geospatial.jp/plateau_portal_site/)按城市与年度查找。东京可搜「東京都23区」。对照[数据格式与图幅说明](https://www.mlit.go.jp/plateau/learning/tpc03-1/)找网格编号。优先取一小片，保留坐标系和高程说明。 |
| 引擎 | [官方 Unity SDK](https://github.com/Project-PLATEAU/PLATEAU-SDK-for-Unity) · [官方 Unreal SDK](https://github.com/Project-PLATEAU/PLATEAU-SDK-for-Unreal)。按所用版本核对支持的引擎、导入导出格式和许可证。 |
| Blender / Three.js | 先查数据包是否已提供兼容格式。若只有 CityGML，先裁切并转换为适用的网格格式。将坐标移到街区附近的局部原点，记录偏移量和单位。进 Blender 检查朝向、法线和贴图，再按街区导出 GLB。 |

## 商用和交付

[国交省常见问题](https://www.mlit.go.jp/plateau/start-guide/)说明其开放城市模型可免费商用，列出 PDL 1.0、CC BY 4.0、ODC BY 和 ODbL 等许可。逐包查看下载页和附带说明，核对权利人、适用许可及其条件。另见[官网政策](https://www.mlit.go.jp/plateau/site-policy/)。不要把网站内容、城市数据、SDK、第三方底图或视频混作同一授权。

建议在项目中保存下列记录，发布前按适用许可补齐署名、许可链接和修改说明。涉及数据库再分发时，另查是否有相同方式共享等义务。

> 数据集全名与年度 / 自治体及权利人 / 下载页和取得日期 / 图幅、图层、LOD / 所用许可和链接 / 裁切、简化、重贴图等改动 / 游戏内署名位置

## 最小试验

选一个有岔路和地标的街口，先做一条能走通的短路线。与手工白盒比较准备时间、包体、帧时和玩家辨路表现。若修补几何和碰撞的时间超过白盒搭建，或真实街宽不利于玩法，改用街区尺度作参考。此条只收录链接与方法，未缓存城市包，也未实测导入。
