# 更新日志 · Changelog

## demo-2026.11.29

### 中文

- **树木与远景**　树木按每棵树与相机的距离切换细节。中配从 64 米延长到 88 米才切换为远景树影，线性雾终点由 158 米推至 190 米。近处草地保留原有密度和清晰度。
- **性能**　默认中配使用原生分辨率、4× MSAA 和 60 FPS 上限。草甸复用网格批次，跳过视野外的草花，战斗 HUD 复用文本和绘制数据。按 F10 可查看本机表现。在 RTX 5060、1280×720 的池岸转镜测试中，新版 240 帧的整帧中位数为 16.67 毫秒，GPU 中位数为 2.62 毫秒。
- **界面**　战斗 HUD、选人卡片和努力值面板随窗口缩放，修正了按钮点击区、准星和伤害数字的位置换算。已在 720p、1080p、1440p、4K 和 1920×1200（16:10）验证界面布局与交互。

### English

- **Trees and draw distance** — Trees change detail based on their individual distance from the camera. On the Balanced preset, distant tree billboards now start at 88 m, up from 64 m. Fog reaches full density at 190 m, up from 158 m. Nearby grass retains its density and sharpness.
- **Performance** — Balanced defaults to native resolution, 4× MSAA and a 60 FPS cap. The meadow reuses mesh batches and skips off-screen grass and flower groups. The battle HUD reuses text and drawing data. Press F10 to see performance on your PC. In a 240-frame pond-side camera pan on an RTX 5060 at 1280×720, the median frame interval was 16.67 ms and median GPU time was 2.62 ms.
- **UI** — The battle HUD, fighter cards and effort-point screen scale with the window. Button hit areas, the reticle and damage numbers now use consistent coordinates. Layout and interaction were tested at 720p, 1080p, 1440p, 4K and 1920×1200 (16:10).
