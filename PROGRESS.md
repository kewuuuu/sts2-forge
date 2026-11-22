# 进度

## 2026-11-22 立项

- 项目与骨架建立，规格写入 docs/design.md。

## 2026-11-22 v0.1.0-beta 落地

- 火堆选项、五档等级效果、四键配置与联机同步、图标、本地化（自建 forge_ui 表）。
- 无头验收：12/12 补丁、exit=0、零本模组 [ERROR]。修掉 `ModelDb.Inject(ForgeCombatListener)` 造成的启动崩溃（AbstractModel 构造函数自己会注册，ModelDb.Init 再构造一次就 DuplicateModelException），改为 `ModHelper.SubscribeForCombatStateHooks` 惰性解析。

## 2026-11-22 火堆锻铸会话

- 新增独立 Godot 页面，支持手选目标和每轮材料，保留每轮结果与消耗。
- 逐阶段复用原版选择同步，只有操作者看到页面。完成至少一轮的会话在退出时登记一次。

## 2026-11-22 强化界面与美术

- 玩家可见名称改为「强化」，采用暗铁与炭火风格重绘独立页，更新火堆图标。
- Release 构建通过，已安装并逐字节核对。无头 exit=0，12/12 补丁、26+3 本地化键。待实机确认页面、动画与多人流程。

- 2026-11-22 美术修正。火堆行动改用带炉火背景的 512px 插画，直接接入按钮重载。强化页换用新版徽章。 Release 已在本地安装并通过无头加载。下一步实机确认显示效果。

- 火堆行动与页首改用材料牌燃入凤凰牌的原创横幅。原版画幅 256×169，安装资源逐字节验证、无头加载通过，待实机确认。

- 0.2.0 已本地安装。强化等级使用新规则，+5 获得奇迹。无头加载 13/13，真实程序集探针通过生命保护、费用、重放和弃牌前减层检查。待实机验证图标、存档及联机。

- 0.2.0 火堆点强化空白：根因为进入等待前同步为每张候选牌实建 NCard（40 张=40 次）。改为下一帧按视口懒建、滚出用 QueueFreeSafely 归池，并加四行追踪日志。隔离 Godot 4.7.1 + 0.113.1 程序集 A/B：旧 DLL 40 次，新 DLL 0→1→2。Release 0 警告 0 错误，bin 与 dist 均为 d7f0b591…。待实机安装验证。

- 修复版 d7f0b591… 已装入 mods/sts2-forge（与 dist 逐字节一致），无头 PASS，13/13 补丁挂载。待实机点「强化」确认选牌页正常出现。

## 2026-11-23 0.3.0 发布到创意工坊

- 修复强化页空白（FitHeader 按屏高比例留白）、遗物与悬浮提示被压住（删 ZIndex 200）、火堆第 4 个选项被右边缘裁掉（选项行等比缩放）。
- 提交 `38229ef`，无头验收 13/13、exit=0；本地安装与 dist 逐字节一致。
- 工坊条目：**3844297757**（public），https://steamcommunity.com/sharedfiles/filedetails/?id=3844297757
- content = sts2-forge.dll 215552 B + sts2-forge.json 421 B（共 215973 B）；预览 assets/icons/workshop_preview.png 512×512 / 379059 B；文案 workshop/{title.txt,description.bbcode,changelog.txt}（正文 3730 UTF-8 字节）。
- 上传工具 tools/WorkshopUploader 从 roaring 项目拷来后改三处硬编码：ModId、FindRepoRoot 的 csproj 名、默认预览图。
- pack-workshop.ps1 不再把 assets/icons/*.png 塞进 content：图标是 DLL 内嵌资源，工坊内容只需 dll+json。
