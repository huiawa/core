# pummel party 16人联机模组

> 归档自 huiawa/pummel-party-16- issue #1（原作者 huiawa）。该 issue 已通过 GitHub `transferIssue` 原样迁移至 huiawa/core issue #1。
> 原始地址: https://github.com/huiawa/pummel-party-16-/issues/1
> 现地址:   https://github.com/huiawa/core/issues/1
> 迁移时间: 2026-12-24T18:34:40Z

---
# Pummel Party 16 Players（v0.1.0）

非官方 BepInEx 5 / Harmony 模组，将 Pummel Party 的联机大厅、棋盘回合、团队分配与小游戏人数上限从原生 8 人扩展到 16 人。当前版本在本机用 **1 名真人 Host + 15 个 AI 玩家** 完成了 16 人大厅、棋盘首轮与一局完整的 16 人小游戏验证。

## 功能

- 创建/加入联机大厅时可设置 2–16 人；最多 16 个玩家槽位。
- 大厅 UI 每页显示 8 个槽位：按 **F9** 上一页、**F10** 下一页，顶部栏显示当前页与人数上限。
- 团队模式（Team Mode）下 16 人自动均分为 4 队（每队 4 人）；其他人数尽量均分。
- 棋盘回合、道具、节点上的玩家名、网络状态数组等按 16 槽位扩容。
- 16 人时小游戏自动使用游戏原生回退小游戏 **击鼓传弹 / Explosive Exchange（PassTheBomb）**；模组将它的炸弹计时器、计分 UI、出生点、结算界面（3D 角色与 2D 排名表）都从 8 扩展到 16。
- 附带兼容补丁：CountingController 计分板材质、RacerController 排名数组、ElementalMages 成就数组；以及小游戏排名 UI 的 16 槽位转译补丁。
- 其他原生小游戏设计上限为 2–8 人，会被游戏自身选池规则过滤，因此 16 人局不会轮到它们。

## 安装

1. 安装 64 位 **BepInEx 5.4.x** 到 Pummel Party 游戏目录（即 `PummelParty.exe` 所在目录，让 `winhttp.dll`、`doorstop_config.ini` 与 `BepInEx\` 位于此处）。本模组在 BepInEx 5.4.23.5、Unity 2021.3.45、x64 环境验证。
2. 将压缩包内的 `BepInEx` 文件夹整体复制到游戏目录（实际文件为 `BepInEx\plugins\PummelParty16.dll`）。
3. 启动一次游戏，检查 `BepInEx\LogOutput.log`，应出现 `[PP16] patches applied` 以及 `[PP16] loaded. Press F9/F10 ...`。
4. 在 `Multiplayer` 创建/加入房间时选择最多 16 名玩家。大厅内用 F9/F10 切换 1–8 与 9–16 号槽位页。
5. 所有联机玩家需安装相同版本的 BepInEx 与 `PummelParty16.dll`。

## 卸载 / 回退

删除游戏目录下 `BepInEx\plugins\PummelParty16.dll` 即可恢复原生行为。若曾放入测试包，同时删除 `PummelParty16.TestHarness.dll`。BepInEx 本身可保留供其他模组使用。

## 验证记录

2026-12-24 在本机验证（1 名真人 Host + 15 个游戏原生 AI 补位）：

- 16 人大厅成功创建并进入棋盘，棋盘首轮 16 名玩家依序行动、团队均分为 4 队（每队 4 人）。
- 16 人小游戏自然选池回退到“击鼓传弹 / PassTheBomb”（在上一候选构建 `5796681F…` 上验证）。
- 最终发布构建 `E8F1D913…` 经本地测试插件强制进入同一 16 人击鼓传弹，完整运行约 7 分钟后进入结算界面，`UIMinigameResultScreen` 与 `ResultSceenScene` 均自动扩展至 16 人槽位，并成功返回棋盘继续回合；游戏日志异常计数为 **0**。强制入口仅用于本地验证，不包含在发布包中。
- 更详细的日志证据、两个构建的分工与未验证项见 `VALIDATION.md`。

说明：完整 30 轮后的终局排行榜/颁奖典礼防御补丁（`EndScreenManager.SpawnSoloPlayers`、`GobletChallengeAwards.GetSpawnPoint`）只通过了编译和启动时的补丁注册检查，尚未实际游玩到终局验证；真实跨机 16 人联机也仍需要在多人环境实测。

## 已知限制

- **真实跨机 16 人尚未验证**：本机只有一份游戏，验证采用 Host + 15 个 AI 玩家（游戏原生大厅支持添加 AI 补位）。真实 16 个 Steam 账号、跨机延迟、掉线重连与 NAT 穿透需要在多人环境继续实测。
- 16 人时只支持“击鼓传弹”这一种小游戏，且单排一局约需 7–8 分钟（每次爆炸间隔 27–33 秒，原生节奏）。
- 结算界面的 16 人布局由 8 人布局自动推导为两行排列；功能上可显示 16 个名次与角色，视觉精细度可能逊于原生 8 人版。
- 模组基于当前游戏版本的内部类名与流程，游戏更新后可能失效。
- 进行大规模联机前建议备份存档目录 `%USERPROFILE%\AppData\LocalLow\Rebuilt Games\Pummel Party`。

## 源码与构建

- 源码目录：`src/`（`Patches.cs`、`Plugin.cs`、`LobbyPages.cs`、`LobbyOverlayBehaviour.cs`）
- 构建：需要 .NET SDK 与 BepInEx 5 核心 DLL；执行 `dotnet build src\PummelParty16.csproj -c Release`
- 打包：`powershell -NoProfile -ExecutionPolicy Bypass -File tools\package-release.ps1`（Windows PowerShell 5.1 可直接运行）
- 测试目录：`test/TestPlugin.cs` 仅用于本地自动化验证，**不在**发布压缩包内。

本项目为非官方社区模组，与 Rebuilt Games 无关。

[pummel party16人联机模组.zip](https://github.com/user-attachments/files/36788832/pummel.party16.zip)