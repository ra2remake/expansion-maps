# 扩展地图库

`@ra2remake/expansion-maps` 提供可单独开关的 `ww:expansion-maps`，依赖 `ww:ra2`。在遭遇战的地图所属 MOD 中选择“扩展地图库”，可将参战人数设为 16。前 8 个位置沿用原图，9–16 号分别与 1–8 号配对。队伍由玩家自行设置。

| 地图 | 原图所属包 | 16 人地图标识 |
| --- | --- | --- |
| 冰天雪地 | ra2 | `xmp32s8-16` |
| 北极圈 | ra2 | `xmp22s8-16` |
| 俄罗斯轮盘 | official-maps | `xroulette-16` |
| 坚守领土 | official-maps | `xterritor-16` |
| 长征 | official-maps | `xmp27t8-16` |

地图索引位于 `maps/index.json`。每张图有同名的 `maps/<hash>.json.gz` 逻辑文件和 `scenes/<hash>.json.gz` 场景文件。原版 8 人地图仍可单独选择。关闭官方地图库不影响已安装的扩展版。游戏图块和单位美术由本地媒体库提供。

在开发工作区根目录执行 `npm run generate:expansion`，可从本地 `assets` 或 `RTS_ASSETS` 重新生成扩展图及预览标记。运行 `npm test` 验证各图的 16 个出生点和基地展开。运行 `npm run check:publish` 检查打包清单。对外分发前请确认相关地图及场景的授权。
