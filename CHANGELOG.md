# 更新日志 · Changelog

## demo-2026.11.30

### 中文

**对战机制**

- **蓄力可以被破招打断。** 在对手带「蓄力」标签的主动招式出手前，用 Q、E、F 或 R 的直接伤害命中即可打断。该次伤害变为 **1.25 倍**，攻方获得 **8 点能量**。被断方失衡 0.2 秒，返还实际耗能的 50%，剩余冷却设为完整冷却的 40%。普攻、持续跳伤和反伤均不能破招。卡比兽 Q、R 的霸体期间完全免疫破招。联机由房主裁定，双方同步清除失效的蓄力预警。
- **人机与联机新增两波场内争夺。** 开战 **30 秒**刷新营地文柚果，独占 0.4 秒可回复 10% 最大生命和 30 点能量。**65 秒**刷新过载星核，独占 0.8 秒可获得 12 秒增幅，攻击与特攻各升 1 级，技能冷却缩短 20%。双方同圈暂停读条，读条方离圈、闪避或受到硬控会丢失进度。场内光圈和顶部提示会预告刷新，人机对手也会进圈争夺。

**角色与配装**

- **六只宝可梦加入特性。** 皮卡丘的「静电」在受到接触招式伤害时有 30% 概率使攻击者速度下降 2 级，持续 3 秒。小火龙「猛火」、杰尼龟「激流」、妙蛙种子「茂盛」在生命低于 1/3 时，使对应属性的攻击招式威力提高 50%。卡比兽「厚脂肪」使受到的火、冰招式威力减半。鲤鱼王保留「悠游自如」，待加入雨天后生效。
- **备战可选择 10 种携带道具。** 生命宝珠、突击背心、凸凸头盔、弱点保险、贝壳之铃、焦点镜、达人带、强力香草、气势披带和机变骰子均已加入。凸凸头盔对同一次接触施法最多反伤一次。强力香草让本场首次蓄力主动招式的前摇缩短 60%，适用于任意主动槽位。
- **妙蛙种子的种子机关枪改为随机连射。** 每次发射 5～8 颗，5、6 颗各占 35%，7、8 颗各占 15%。携带机变骰子后，7、8 颗各占 50%。每颗种子独立追踪、命中并判定要害。
- **招式与道具数值调整。** 调整妙蛙种子的飞叶快刀、种子机关枪与寄生种子，小火龙的喷射火焰、皮卡丘的十万伏特、卡比兽的普攻与泰山压顶，以及杰尼龟的水炮与喷射水柱。焦点镜的暴击率调至 28%，达人带在属性克制时额外提供 1.20 倍伤害。

**备战界面与调参**

- 备战时可并排查看角色卡、招式和努力值。卡面六维图标上方显示特性，道具选择移到招式下方。点击招式可展开简短描述、伤害计算与配装相关标签，也可在营地按 **F5** 查看招式详情。
- **F8** 支持编辑招式标签、破招规则、道具和争夺点参数，也可立即刷新文柚果或过载星核。战斗平衡改由统一的 v3 配置管理，已保存的平衡参数随试玩包分发。木偶练习配装单独保存，联机每局使用房主开场时的配置。

### English

**Combat**

- **Interrupt charged moves during startup.** Land a direct hit with Q, E, F or R before an opponent's Charge-tagged move comes out. The hit deals **1.25× damage** and grants the attacker **8 energy**. The defender staggers for 0.2 seconds, recovers 50% of the energy spent and has 40% of the move's full cooldown remaining. Basic attacks, damage-over-time ticks and reflected damage cannot interrupt. Snorlax is immune during the super armor on Q and R. The host resolves interrupts and both players see the canceled telegraph disappear.
- **Two objectives now appear in AI training and multiplayer.** At **30 seconds**, hold the Sitrus Berry zone for 0.4 seconds to recover 10% max HP and 30 energy. At **65 seconds**, hold the Overload Core zone for 0.8 seconds to gain one Attack and Special Attack stage each and 20% shorter skill cooldowns for 12 seconds. Both fighters inside the zone pause capture. Leaving, dodging or being hit by hard crowd control resets the capturer's progress. Ground markers and banners announce each spawn, and AI opponents contest the zones.

**Fighters and loadouts**

- **All six fighters have abilities.** When Pikachu takes damage from a contact move, Static has a 30% chance to lower the attacker's Speed by two stages for three seconds. Below one-third HP, Charmander's Blaze, Squirtle's Torrent and Bulbasaur's Overgrow boost their respective elemental attack moves by 50%. Snorlax's Thick Fat halves incoming Fire and Ice move power. Magikarp has Swift Swim, pending the addition of rain.
- **Choose from 10 held items during preparation.** Life Orb, Assault Vest, Rocky Helmet, Weakness Policy, Shell Bell, Scope Lens, Expert Belt, Power Herb, Focus Sash and Loaded Dice are available. Rocky Helmet retaliates at most once per contact cast. Power Herb shortens the startup of the first charged active move by 60%, regardless of its slot.
- **Bulbasaur's Bullet Seed now fires a variable volley.** Five and six shots each have a 35% chance, and seven and eight each have a 15% chance. With Loaded Dice, seven and eight are equally likely. Each seed tracks, hits and rolls for a critical hit independently.
- **Move and item tuning.** Revised Bulbasaur's Razor Leaf and seed moves, Charmander's Flamethrower, Pikachu's Thunderbolt, Snorlax's basic attack and Body Slam, and Squirtle's Hydro Pump and water spray. Scope Lens now sets critical-hit chance to 28%. Expert Belt grants an extra 1.20× multiplier on super-effective damage.

**Preparation and tuning**

- The preparation screen shows the fighter card, moves and effort allocation side by side. The card shows the ability above its six stats, and the item picker sits below the move list. Click a move for its description, damage formula and loadout-relevant tags. **F5** opens move details in camp.
- **F8** now exposes move tags, interrupt rules, item and objective values, plus buttons to spawn either objective immediately. The v3 balance configuration ships saved tuning with the demo. Practice-dummy loadouts save separately, and each multiplayer round uses the host's settings at round start.

## demo-2026.11.29.2

### 中文

- **鲤鱼王加入第六个角色位**。选人卡、努力值备战、人机和联机均可使用。唯一招式 Q「水溅跃」在岸上或水面原地跃起，零威力、零耗能。水面闪避改用直向摆尾，陆地和水面待机时都会眨眼。旧版五只角色的调参与努力值可迁移。
- **战斗数值与 HUD**。能力升降按基础种族值的 10%、20%、30% 计算，再加回努力值。移动速度继续从速度属性换算。状态栏用同一套六维图标显示能力等级；技能就绪有属性色提示，冷却中图标变暗。调整了斜切生命条、分段能量条和消耗预览，能量条按角色属性着色，生命降至 30% 时变色提醒。
- **操作与受击表现**。锁定视角也可滚轮缩放，按体型调整近景构图和俯角。增加卡比兽闪避距离，改进人机卡比兽大招落点和妙蛙种子种子机关枪的有限追踪。终局 KO 使用布娃娃自然落地，移除了稳定后额外播放的倒地或起身动作。
- **音频**。按 F11 可分别调节音乐、脚步和战斗音效。加入对战音乐与胜利提示，调整胜利提示的音量。
- **开发端**。Unity 编辑器进入 Play 后自动使用与 Windows 试玩版相同的 Camp Balanced 中配和 60 FPS 目标。Game 视图大小可自由调整，退出 Play 恢复编辑前的画质与帧率设置。

联机双方请使用本版本，才能同步新增的水面动作。

### English

- **Magikarp joins the roster.** Its selection card, effort allocation and single move work in camp, AI training and multiplayer. Splash (Q) hops in place on land or water, costs no energy and deals zero damage. Magikarp now dashes straight through water with a tail stroke and blinks while resting on land or afloat. Existing five-fighter tuning and effort presets migrate to the expanded roster.
- **Battle stats and HUD.** Stat stages apply 10%, 20% or 30% to the species’ base stat before adding effort points. Run speed still follows the existing speed-stat curve. The status bar uses the six stat icons for stage changes. Ready moves get an element-colored highlight and cooling moves are dimmed. Updated the slanted health bar, segmented energy bar and cost preview. Energy uses the fighter’s element color; health changes color at 30%.
- **Controls and hit reactions.** Scroll to zoom while locked on. Close-up framing and pitch adapt to fighter size. Snorlax dodges farther, AI Snorlax adjusts its ultimate landing point, and Bulbasaur’s Bullet Seed tracks moving targets more closely. KO ragdolls settle naturally without a second fall or stand-up animation.
- **Audio.** Press F11 for separate music, footstep and combat volume controls. Added battle music and a victory cue, with adjusted victory volume.
- **Editor.** Unity Play Mode uses the same Camp Balanced quality profile and 60 FPS target as the Windows demo. The Game view remains freely resizable. Leaving Play Mode restores the previous editor quality and frame-rate settings.

Both players should use this release for the updated water movement animations.

## demo-2026.11.29

### 中文

- **树木与远景**　树木按每棵树与相机的距离切换细节。中配从 64 米延长到 88 米才切换为远景树影，线性雾终点由 158 米推至 190 米。近处草地保留原有密度和清晰度。
- **性能**　默认中配使用原生分辨率、4× MSAA 和 60 FPS 上限。草甸复用网格批次，跳过视野外的草花，战斗 HUD 复用文本和绘制数据。按 F10 可查看本机表现。在 RTX 5060、1280×720 的池岸转镜测试中，新版 240 帧的整帧中位数为 16.67 毫秒，GPU 中位数为 2.62 毫秒。
- **界面**　战斗 HUD、选人卡片和努力值面板随窗口缩放，修正了按钮点击区、准星和伤害数字的位置换算。已在 720p、1080p、1440p、4K 和 1920×1200（16:10）验证界面布局与交互。

### English

- **Trees and draw distance** — Trees change detail based on their individual distance from the camera. On the Balanced preset, distant tree billboards now start at 88 m, up from 64 m. Fog reaches full density at 190 m, up from 158 m. Nearby grass retains its density and sharpness.
- **Performance** — Balanced defaults to native resolution, 4× MSAA and a 60 FPS cap. The meadow reuses mesh batches and skips off-screen grass and flower groups. The battle HUD reuses text and drawing data. Press F10 to see performance on your PC. In a 240-frame pond-side camera pan on an RTX 5060 at 1280×720, the median frame interval was 16.67 ms and median GPU time was 2.62 ms.
- **UI** — The battle HUD, fighter cards and effort-point screen scale with the window. Button hit areas, the reticle and damage numbers now use consistent coordinates. Layout and interaction were tested at 720p, 1080p, 1440p, 4K and 1920×1200 (16:10).
