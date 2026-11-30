# 更新日志 · Changelog

## demo-2026.11.30

### 中文

- 更新营地试玩版 UI。
- 调整暴击与破招打断倍率、达人带与焦点镜的参数，以及妙蛙种子、小火龙、皮卡丘、卡比兽和杰尼龟的部分招式数值。

### English

- Updated the camp demo UI.
- Adjusted critical-hit and charge-interrupt multipliers, Expert Belt and Scope Lens parameters, and selected moves for Bulbasaur, Charmander, Pikachu, Snorlax, and Squirtle.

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
