# RO2 / Rising Storm AI Overhaul

**v0.1.0-beta5.2** · Windows · 本地单人领土模式 / Local single-player Territories

[下载玩家版 / Download for Windows](https://github.com/ishtli/RO2-RS-AI-Overhaul/releases/download/v0.1.0-beta5.2/RO2-RS-AI-Overhaul-v0.1.0-beta5.2-player-windows.zip) · [更新说明与校验文件 / Release notes and checksum](https://github.com/ishtli/RO2-RS-AI-Overhaul/releases/tag/v0.1.0-beta5.2) · [反馈 / Report an issue](https://github.com/ishtli/RO2-RS-AI-Overhaul/issues)

## 中文

在《Red Orchestra 2》和《Rising Storm》的领土模式里，和 Bot 一起攻守据点。推荐先试 **硫磺岛**（RSTE-IwoJima）、**德鲁日纳大桥**（TE-Bridges_of_Druzhina_MCP）或 **公寓**（TE-Apartments）。

### 安装与更新

**已有旧版**　退出游戏和启动器。把新版 ZIP 解压到原启动器目录，覆盖同名文件，保留 `Options.txt` 和 `Local`。打开 `RO2Launcher.exe`，运行一次「安装 / 修复」。校验通过的文件会直接复用。

**首次安装**

1. 在 Steam 安装 Red Orchestra 2 多人版并登录。太平洋地图需要相应的 Rising Storm 内容。
2. 把 ZIP 完整解压到游戏目录以外的可写文件夹。安装至少留 600 MB，另给游戏和日志预留空间。
3. 运行 `RO2Launcher.exe`，进入「安装 / 修复」。确认游戏根目录中有 `Binaries` 和 `ROGame`，点击「开始安装 / 修复」。启动器在旁边创建独立的 `Local` 目录，直接读取 Steam 游戏资源，保留原版安装。
4. 在「开局」选地图和 Bot 数，点「开始本地对局」，进图后选择阵营、兵种和出生点。先试 48 个 Bot，若运行不流畅可降到 24 或 32 个。

### 本版变化

- 在大桥和硫磺岛，步兵有时会一路冲过空地，或到了掩体却看不见交火方向。现在士兵会尝试利用沿途遮挡，选择能观察交火区域的位置。机枪手优先考虑适合架枪的掩体。
- 苏德战场的步兵会尝试用烟幕掩护渡河和穿越开阔地。
- 修复了开启个人加速重生、确认出生点后仍需等全队增援的问题。等待上限从阵亡时开始算。仍需确认有效出生点，并有剩余兵力。
- 画面设置只提供可选帧率上限。启动器保留分辨率、窗口、特效、灵敏度、开镜倍率和按键设置。

### 调整与反馈

- 刚露头就中枪，可以调高「首枪确认时间」。想让 Bot 更常打偏，可以降低「枪法」。降低「推进谨慎度」会鼓励冒险进点，提高「主动清点」会鼓励在争夺区内换位寻找对手。进入对局后，可切回启动器使用「局内调整」。
- 可选地图取决于已安装的内容，两大战场共 32 张步兵及混合领土图。本版在上述三张推荐图上做了 48 Bot 短局测试，尚未逐图重跑完整对局。硫磺岛的攻方在开阔地仍可能连续损失，公寓入口有时会拥堵。车组表现尚不成熟，暂不推荐纯坦克图。
- Bot 和个人行为记录默认开启，可在「开局」或「对局日志」分别关闭。记录只保存在本机。默认退出游戏后自动压缩，归档预算为 512 MB。运行中的日志额外占用空间。开局剩余空间不足 2 GB 时跳过详细记录。
- 遇到问题，请在 [Issues](https://github.com/ishtli/RO2-RS-AI-Overhaul/issues) 说明地图、据点、人数、设置和复现过程。可从「对局日志」导出 ZIP 到桌面。日志可能包含昵称和本机路径，请先检查再分享。详见包内的《安装前推荐阅读.txt》。

## English

Play Territories with bots in Red Orchestra 2 and Rising Storm. Try **RSTE-IwoJima** for beach fighting, **TE-Bridges_of_Druzhina_MCP** for river crossings or **TE-Apartments** for close urban combat.

### Install or update

**Updating** — Close the game and launcher. Extract the new ZIP over the previous launcher. Keep `Options.txt` and `Local`. Open `RO2Launcher.exe` and run **Install / repair** once. The launcher reuses verified files.

**First installation**

1. Install Red Orchestra 2 multiplayer in Steam and sign in. Pacific maps require the corresponding Rising Storm content.
2. Extract the entire ZIP into a writable folder outside the game. Allow at least 600 MB for installation, plus room for logs and gameplay.
3. Open `RO2Launcher.exe`. On **Install**, select the game folder containing `Binaries` and `ROGame`, then click **Install / repair**. The launcher creates a separate `Local` folder and reads resources from the original Steam installation without changing it.
4. On **Play**, select a map and bot count. Start a match and choose your side, role and spawn. Try 48 bots first. Reduce to 24 or 32 if performance drops.

### What's changed

- On Bridges and Iwo Jima, infantry sometimes crossed open ground without cover or stopped where they could not see the fight. Bots now look for cover along the way and positions overlooking active fighting. Machine gunners prefer cover suitable for their bipods.
- On the Eastern Front, infantry may use smoke to cover river crossings and movement across open ground.
- Fixed an issue where players with a personal respawn limit still had to wait for the next wave after confirming a spawn. The timer starts at death. You still need tickets and a confirmed, available spawn.
- The only optional graphics adjustment is a frame cap. Resolution, window settings, effects, sensitivity, zoom and key bindings are preserved.

### Tuning and feedback

- Raise **First-shot confirmation** for more time to react or lower **Accuracy** to make bots miss more often. Lower **Caution** encourages riskier pushes. Raise **Search contested ground** to encourage movement inside contested objectives. Open **Live tuning** in the launcher while a match is running to adjust the current game.
- Up to 32 infantry and combined-arms Territories maps are available depending on installed content. This build was tested in short 48-bot matches on the three recommended maps. Full matches on every map have not been retested. Attackers can still take repeated losses on Iwo Jima, and entrances on Apartments can get crowded. Tank crews remain experimental. We recommend skipping the tank-only map.
- **Bot log** and **My actions** are on by default. Toggle them independently on **Play** or **Match logs**. Records stay on your PC. Logs are archived on exit by default with a 512 MB archive budget. The active log uses additional space. Detailed recording is skipped if less than 2 GB is available at launch.
- For [bug reports](https://github.com/ishtli/RO2-RS-AI-Overhaul/issues), include the map, objective, bot count, settings and steps to reproduce. Export a ZIP to your desktop from **Match logs**. Check for names and local paths before sharing. See `readme.txt` in the ZIP for details.
