# RO2 / Rising Storm AI Overhaul

**v0.1.0-beta3** · Windows · 本地单人领土模式 / Local single-player Territories

[下载玩家版 / Download for Windows](https://github.com/ishtli/RO2-RS-AI-Overhaul/releases/download/v0.1.0-beta3/RO2-RS-AI-Overhaul-v0.1.0-beta3-player-windows.zip) · [更新说明和校验文件 / Release notes and checksum](https://github.com/ishtli/RO2-RS-AI-Overhaul/releases/tag/v0.1.0-beta3) · [反馈 / Report an issue](https://github.com/ishtli/RO2-RS-AI-Overhaul/issues)

## 中文

在《Red Orchestra 2》和《Rising Storm》的领土模式里，与 Bot 一起进攻和防守。可以在同一局里调整战斗难度和节奏。想先体验巷战，推荐 **TE-Apartments（公寓）**。想试太平洋战场，可以从 **RSTE-IwoJima（硫磺岛）** 开始。

### 安装和更新

- **已有旧版**。退出游戏和启动器，把新版 ZIP 解压到原启动器所在的目录，覆盖同名文件。保留 Options.txt 和 Local。打开启动器，运行一次「安装 / 修复」，通过校验的文件会被复用。
- **首次安装**。登录 Steam，安装 Red Orchestra 2 多人版。太平洋地图需要相应的 Rising Storm 内容。完整解压到游戏目录外的可写文件夹，至少预留 600 MB 安装空间，另留日志和运行空间。
- 打开 **RO2Launcher.exe**，在「安装 / 修复」里确认包含 Binaries 和 ROGame 的游戏根目录，点击「开始安装 / 修复」。程序从 Steam 原版读取资源，保留原有安装。
- 选择地图和人数，点击「开始本地对局」。进图后选择阵营、兵种和出生点。建议先试 48 个 Bot，卡顿时降至 24 或 32。

### 这一版的变化

- 之前在车站等地图，后排士兵有时会继续往堵住的入口挤。现在步兵更愿意分路、绕开受阻位置，赶路时也能更连贯地冲刺。
- 近距离遇敌时，部分步兵过去会迟迟不还击。这一版改善了近敌反应和栓动步枪的首枪表现。想给自己更多探头时间，先调高「首枪确认时间」。想让 Bot 更容易打偏，调低「枪法」。
- 对局开始后，切回启动器打开「局内调整」。可以改变人数、枪法、首枪确认时间、混合枪法、推进谨慎度、主动清点和指挥官支援。应用后回到游戏，人数会随补员和阵亡逐步变化。
- 「玩法设置」可改初始票数、步兵重生间隔、友军伤害、回合数和练习辅助。「画质设置」提供可选的效果精简和帧率上限，保留分辨率及窗口大小。

### 测试范围与反馈

覆盖苏德和太平洋两个战场的 **32 张步兵及混合领土地图**。开发期间每张图都完成过至少一局 48 Bot 自然对战，部分地图另做了复测。测试分批进行，期间有调整，部分对局未打到最后一个目标。载具维持原有行为，纯坦克图 TE-Gumrak 暂缓。磷矿（RSTE-PhosphatePlant_MCP）的 D 点对攻方尤其困难。马马耶夫岗（TE-MamayevKurgan）的壕沟和高差处仍可能让个别士兵停顿。

「对局日志」默认在游戏退出后压缩本次运行的完整记录，归档预算为 512 MB，可修改或关闭。遇到问题可从这里导出 ZIP 到桌面，在 [Issues](https://github.com/ishtli/RO2-RS-AI-Overhaul/issues) 写明地图、据点、人数、设置、发生时间和复现步骤。日志可能含本机路径或昵称，分享前请检查。详细说明见压缩包内的《安装前推荐阅读.txt》。

## English

Play local Territories matches with bots in Red Orchestra 2 and Rising Storm. Try **TE-Apartments** for close urban fighting or **RSTE-IwoJima** for the Pacific theatre.

### Install or update

- **Updating an existing copy** — Close the game and launcher. Extract the new ZIP over the previous launcher, keeping Options.txt and Local. Run **Install / repair** once to check and reuse existing files.
- **First installation** — Sign into Steam and install Red Orchestra 2 multiplayer. Pacific maps require the corresponding Rising Storm content. Extract the whole ZIP to a writable folder outside the game. Allow at least 600 MB for installation and additional room for logs and play.
- Open **RO2Launcher.exe**. Under **Install**, select the game folder containing Binaries and ROGame, then click **Install / repair**. Keep the original Steam installation in place.
- Choose a map and a bot count, start a local match and pick a side, role and spawn. Try 48 bots first or 24–32 if your game slows down.

### Changes in beta3

- On maps such as Station, soldiers would sometimes pile up behind a blocked entrance. Infantry now try other approaches more often and make better use of sprinting on the way in.
- Some soldiers hesitated when an enemy appeared at close range. Close contact reactions and first shots with bolt-action rifles have been adjusted. Raise **First-shot confirmation** to give yourself more time to peek, or lower **Accuracy** to make bots miss more often.
- Switch back to the launcher during a match and open **Live tuning**. Adjust bot numbers, accuracy, first-shot timing, mixed aim, caution, movement on contested ground and commander support. Return to the game after applying changes. Headcounts settle over time as soldiers die and reinforcements arrive.
- **Rules** covers starting tickets, infantry wave delay, friendly damage, round limit and practice aids. **Graphics** offers effects reductions and frame caps while preserving your resolution and window size.

### Testing and feedback

All **32 infantry and combined-arms Territories maps** completed at least one unassisted 48-bot match during development. Some received additional playtests. These runs span several builds and some matches ended before all objectives opened. Vehicles keep their original behaviour. The tank-only TE-Gumrak map is outside this release. D on RSTE-PhosphatePlant_MCP remains particularly difficult to attack. Individual soldiers can still stall around trenches and changes in elevation on TE-MamayevKurgan.

**Match logs** archives the original log after the game exits. You can adjust the default 512 MB archive budget or turn archiving off. Export a ZIP to your desktop if needed. Include the map, objective, bot count, settings, time and steps to reproduce in [Issues](https://github.com/ishtli/RO2-RS-AI-Overhaul/issues). Check for private information before sharing logs. See readme.txt in the ZIP for details.
