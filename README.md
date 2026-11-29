# Mosslight Camp · 草地竞技场

[下载 Windows x64 试玩包 · Download for Windows](https://github.com/Also916/Pokemen_3DPVP-Demo/releases/latest/download/MosslightCamp-Windows-x64.zip) · [版本更新记录 · Changelog](CHANGELOG.md) · [所有版本 · Releases](https://github.com/Also916/Pokemen_3DPVP-Demo/releases)

## 玩法

在草地竞技场里操控一只宝可梦，进行实时 1 对 1 对战。用走位躲开弹道，用闪避避过关键攻击，在对方技能冷却时抓机会反击。闪避和多数招式共用能量，出招前可以看到预计消耗。默认每局 120 秒，场地会逐步缩小。击倒对手立即获胜；超时按剩余生命比例判定，相同则平局。

- **营地练习**　按 1–6 切换皮卡丘、小火龙、杰尼龟、妙蛙种子、卡比兽和鲤鱼王。在卡比兽木偶前测试伤害和连招，也可以去池塘游泳。鲤鱼王是趣味角色，唯一招式是 Q 水溅跃，威力为 0。
- **人机特训（F6）**　第一次试玩推荐从这里开始。选好自己和对手，拖动滑块分配最多 66 点努力值，单项上限 32 点。备战页可查看招式威力，AI 使用角色预设。
- **双人联机（F9）**　两台 Windows 电脑运行同一版本并连接同一局域网。房主创建房间，来宾输入房主的局域网 IPv4 地址及端口（默认 UDP 7777）。瞄准对方按 F4 邀战，对方按 Y 接受，双方选角、分配努力值后开战。结算后可再来一局。同一台电脑双开时，来宾可连接 `127.0.0.1`。

**启动游戏**　下载上方 ZIP，右键选择“全部解压”，保留解压后的目录结构。双击 **Play-Windowed.cmd** 以 1280×720 窗口启动，或运行 **MosslightCamp.exe**。包内已含 Unity 运行时，无需安装编辑器。游戏内界面为中文。

| 操作 | 按键 |
| --- | --- |
| 移动 / 跳跃 / 闪避 | WASD / 空格 / Shift |
| 普攻 / 招式 | 鼠标左键 / Q、E、F、R，以当前角色技能栏为准 |
| 锁定或解除目标 / 镜头缩放 | Tab 或鼠标中键 / 滚轮 |
| 操作帮助 / 招式详情 / 声音设置 | F1 / F5 / F11 |

反馈问题时请附上版本号、使用角色、游戏模式和复现步骤。

## How to play

Control one Pokémon in a real-time, third-person duel. Sidestep projectiles, dodge a big hit and counter while the opponent’s move is on cooldown. Dodging and most moves draw from the same energy pool. A standard match lasts 120 seconds and the arena gradually shrinks. A knockout wins immediately. At timeout, the higher percentage of remaining health wins; equal percentages result in a draw.

- **Practice in camp.** Press 1–6 to switch between Pikachu, Charmander, Squirtle, Bulbasaur, Snorlax and Magikarp. Try combos against the Snorlax training dummy or swim in the pond. Magikarp is a novelty fighter with a single move, Splash (Q), which deals zero damage.
- **Train against the AI (F6).** Start here for a first match. Pick both fighters, then use the sliders to allocate up to 66 effort points, with a maximum of 32 in any one stat. The preparation screen shows move power. The AI uses a preset build.
- **Play a LAN duel (F9).** Use the same build on both Windows PCs and connect to the same LAN. The host creates a room. The guest enters the host’s LAN IPv4 address and port (UDP 7777 by default). Aim at the other player and press F4 to invite them. Press Y to accept, then pick fighters and allocate effort points. Both players can opt into a rematch. For two copies on one PC, connect to `127.0.0.1`.

**Launch on Windows x64.** Download the ZIP above, choose **Extract All**, and keep the files together. Open **Play-Windowed.cmd** for a 1280×720 window or launch **MosslightCamp.exe** directly. The Unity runtime is included. The in-game interface is in Chinese.

| Action | Input |
| --- | --- |
| Move / jump / dodge | WASD / Space / Shift |
| Basic attack / equipped moves | Left mouse button / Q, E, F, R, as shown on the fighter’s HUD |
| Toggle target lock / zoom | Tab or middle mouse button / scroll wheel |
| Controls / move details / audio settings | F1 / F5 / F11 |

When reporting an issue, include the release tag, fighter, game mode and steps to reproduce.
