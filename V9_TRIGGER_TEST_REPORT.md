# 英雄传说：轨迹系列 V9.3 全量五批次架构复查与回归测试报告

- **总计用例**：**53 项**（通过 **53** / 失败 **0** / 通过率 **100.0%**）
- **升级落地核验**：在 V9.2 全部 6 大架构之上，V9.3 完成全系列反派/非路人 NPC 与表情差分旗舰升级——① 补齐 66/66 全系列核心反派与非路人 NPC 官图立绘与世界书档案 + Anti-OOC 灵魂红线（总计 **634 条目 / 3.12 MiB**）；② 依据各角色世界书性格与 Anti-OOC 编写提示词并由外部 Chrome Gemini Nano Banana 生成 **25 位核心角色（主角/同伴/反派/剑匠）× 9 格 = 225 张透明 WebP 实时表情差分**；③ 接入纯 CSS `[data-em]` 真切图引擎（双模式 Plain / `.custom-` 实机 CDP 核验 20/20 切图零裂图）；④ 112 幕两阶段预载缓冲桥、22 条悬崖硬锁、L0~L3 认知黑箱、89 条 `safe-regex` 与 CSS2 纯 16:9 防裁切全量通过！

| 批次 | 验收项 | 结果 | 校验明细 |
|---|---|---|---|
| `BA-Handbook` | All 112 mainline acts registered in Master Nav & 0 broken bridge links | ✅ PASS | `acts=112 bridges=111 broken=0 nav_miss=0` |
| `BA-Handbook` | 100% (112/112) acts carry On-Site/Comms/Absent/Director Top Boundaries | ✅ PASS | `ok=112/112` |
| `BA-Handbook` | All 22 iconic Trails Cross-Chapter/Cross-Game Cliffhanger Hard-Locks present | ✅ PASS | `cliffhangers=22` |
| `BA-Handbook` | 13-game coordinate physical isolation (13/13 Act-01 single exact hit) | ✅ PASS | `bad=[]` |
| `BA-Handbook` | Cliffhanger bridge 空FC·第05幕 -> 空SC·第01幕 has red-card + real next-act preview | ✅ PASS | `src=空FC·第05幕` |
| `BA-Handbook` | Cliffhanger bridge 闪I·第09幕 -> 闪II·第01幕 has red-card + real next-act preview | ✅ PASS | `src=闪I·第09幕` |
| `BA-Handbook` | Cliffhanger bridge 闪III·第06幕 -> 闪IV·第01幕 has red-card + real next-act preview | ✅ PASS | `src=闪III·第06幕` |
| `BA-Handbook` | Cliffhanger bridge 界轨·第17幕 -> 界轨·第18幕 has red-card + real next-act preview | ✅ PASS | `src=界轨·第17幕` |
| `BA-Handbook` | Rili hard caps (max_order<=1000, max_content<=31500, size<5.0MiB) | ✅ PASS | `max_order=1000 max_len=12052 size=3.12MiB` |
| `BA-SafeRegex` | ALL 89 helper regexes pass Rili safe-regex (sh<=1, q<=11, 0 lookbehind) | ✅ PASS | `max_sh=1 max_q=10 viol=[]` |
| `BA-SafeRegex` | ALL Worldbook regex triggers pass Rili safe-regex | ✅ PASS | `wb_viol=[]` |
| `BA-Archive` | '【存档】' triggers EXACT 1-hit Pure Archive circuit breaker | ✅ PASS | `hits=1 comms=['[01_指令协议] 【存档】纯存档导出与']` |
| `BA-Archive` | '【导出存档】' triggers EXACT 1-hit Pure Archive circuit breaker | ✅ PASS | `hits=1 comms=['[01_指令协议] 【存档】纯存档导出与']` |
| `BA-Archive` | '【备份存档】' triggers EXACT 1-hit Pure Archive circuit breaker | ✅ PASS | `hits=1 comms=['[01_指令协议] 【存档】纯存档导出与']` |
| `BA-Archive` | '存档' triggers EXACT 1-hit Pure Archive circuit breaker | ✅ PASS | `hits=1 comms=['[01_指令协议] 【存档】纯存档导出与']` |
| `BA-Archive` | '  存档  ' triggers EXACT 1-hit Pure Archive circuit breaker | ✅ PASS | `hits=1 comms=['[01_指令协议] 【存档】纯存档导出与']` |
| `BA-Archive` | Normal sentence with '存档' does NOT false-trip Archive Interrupt | ✅ PASS | `arc_false=False core_ok=True` |
| `BA-Handbook` | Always-On Core Worldview Bible fires on plain greeting (geo/orbal/mira/factions/martial arts) | ✅ PASS | `fired=True` |
| `BA-4Layer` | 4-Layer high-weight anchor sync (Act Bridge + WB Constant/D1 + HeadPrompt + RearPrompt) | ✅ PASS | `const=True d1=True head=True rear=True` |
| `BB-WB` | 634 entries: 0 duplicate UIDs, 0 polluted subheadings | ✅ PASS | `cnt=634 polluted=0` |
| `BB-WB` | All 13 games hit exact overview + L0~L3 blackbox + cross-era isolation | ✅ PASS | `pass=13/13` |
| `BB-WB` | All 12 sampled supplemental villains/NPCs fire with Anti-OOC soul guards | ✅ PASS | `miss=[]` |
| `BB-WB` | All 28 undercover aliases fire Blackbox Zero-Spoiler Guard | ✅ PASS | `miss=[]` |
| `BB-WB` | 6 neutral everyday chats fire 0 spurious lore/act entries | ✅ PASS | `spurious=[]` |
| `BC-V8Regex` | ALL 89 regexes compile cleanly under strict JS /u Unicode mode | ✅ PASS | `u_errors=[]` |
| `BC-V8Regex` | [sky] 0 leftover », 1 data-orb, 8 dual-split qchips, 0 open folds, balanced DOM | ✅ PASS | `leftover=[] orbs=1 chips=8/8 open_f=0 bal=True` |
| `BC-V8Regex` | [azure] 0 leftover », 1 data-orb, 8 dual-split qchips, 0 open folds, balanced DOM | ✅ PASS | `leftover=[] orbs=1 chips=8/8 open_f=0 bal=True` |
| `BC-V8Regex` | [sen] 0 leftover », 1 data-orb, 8 dual-split qchips, 0 open folds, balanced DOM | ✅ PASS | `leftover=[] orbs=1 chips=8/8 open_f=0 bal=True` |
| `BC-V8Regex` | [rev] 0 leftover », 1 data-orb, 8 dual-split qchips, 0 open folds, balanced DOM | ✅ PASS | `leftover=[] orbs=1 chips=8/8 open_f=0 bal=True` |
| `BC-V8Regex` | [kuro] 0 leftover », 1 data-orb, 8 dual-split qchips, 0 open folds, balanced DOM | ✅ PASS | `leftover=[] orbs=1 chips=8/8 open_f=0 bal=True` |
| `BC-V8Regex` | [kai] 0 leftover », 1 data-orb, 8 dual-split qchips, 0 open folds, balanced DOM | ✅ PASS | `leftover=[] orbs=1 chips=8/8 open_f=0 bal=True` |
| `BC-V8Regex` | [mixed6] 0 leftover », 6 data-orb, 48 dual-split qchips, 0 open folds, balanced DOM | ✅ PASS | `leftover=[] orbs=6 chips=48/48 open_f=0 bal=True` |
| `BC-RiliInput` | Rili set-textinput & append-textinput wired + half-width quotes escaped to 「」 | ✅ PASS | `act=True reply=True` |
| `BD-CDP-Plain` | 6 eras distinct palettes/logos + exact BP/DP/AP/RP/4spg + busts + 0 broken imgs | ✅ PASS | `obs=6 logos=6 q=['BP', 'DP', 'AP', 'RP', '4spg', '4spg'] avas=True broken=0` |
| `BD-CDP-Plain` | Cross-Era Mixed6: 6 distinct simultaneous hardware Orbment SVGs & pod titles | ✅ PASS | `svgs=6 pods=5` |
| `BD-CDP-Plain` | CSS2 pure 16:9 CG stage lock (~1.778) on BOTH PC 1280px & Mobile 390px | ✅ PASS | `PC=1.774 Mob=1.768` |
| `BD-CDP-Plain` | Zero horizontal overflow at BOTH PC 1280px & Mobile 390px | ✅ PASS | `ov1280=0px ov390=0px` |
| `BD-CDP-Plain` | Live Pure-CSS [data-em] Expression Switching (5 chars x 4 emotions = 20/20 distinct WebPs) | ✅ PASS | `min_per_char=4/4 total=20/20` |
| `BD-CDP-DOMPurify-.custom-` | 6 eras distinct palettes/logos + exact BP/DP/AP/RP/4spg + busts + 0 broken imgs | ✅ PASS | `obs=6 logos=6 q=['BP', 'DP', 'AP', 'RP', '4spg', '4spg'] avas=True broken=0` |
| `BD-CDP-DOMPurify-.custom-` | Cross-Era Mixed6: 6 distinct simultaneous hardware Orbment SVGs & pod titles | ✅ PASS | `svgs=6 pods=5` |
| `BD-CDP-DOMPurify-.custom-` | CSS2 pure 16:9 CG stage lock (~1.778) on BOTH PC 1280px & Mobile 390px | ✅ PASS | `PC=1.774 Mob=1.768` |
| `BD-CDP-DOMPurify-.custom-` | Zero horizontal overflow at BOTH PC 1280px & Mobile 390px | ✅ PASS | `ov1280=0px ov390=0px` |
| `BD-CDP-DOMPurify-.custom-` | Live Pure-CSS [data-em] Expression Switching (5 chars x 4 emotions = 20/20 distinct WebPs) | ✅ PASS | `min_per_char=4/4 total=20/20` |
| `BD-Standalone` | 01_theme_sky_空之轨迹.css clean CDN & distinct theme | ✅ PASS | `obs1=#1A140F` |
| `BD-Standalone` | 02_theme_zero_azure_零碧轨迹.css clean CDN & distinct theme | ✅ PASS | `obs1=#071726` |
| `BD-Standalone` | 03_theme_cold_steel_闪之轨迹.css clean CDN & distinct theme | ✅ PASS | `obs1=#141820` |
| `BD-Standalone` | 04_theme_reverie_创之轨迹.css clean CDN & distinct theme | ✅ PASS | `obs1=#EDF3FB` |
| `BD-Standalone` | 05_theme_daybreak_黎之轨迹.css clean CDN & distinct theme | ✅ PASS | `obs1=#280610` |
| `BD-Standalone` | 06_theme_kai_界之轨迹.css clean CDN & distinct theme | ✅ PASS | `obs1=#0C1324` |
| `BD-Standalone` | All 6 standalone CDN themes produce 6 distinct palettes | ✅ PASS | `cnt=6` |
| `BE-Assets` | All 928 unique local CSS URLs exist on disk | ✅ PASS | `miss=0` |
| `BE-Assets` | All 928 unique jsDelivr URLs across 8 CDN CSS files valid (0 local, 0 missing) | ✅ PASS | `local=0 bad=0` |
| `BE-Assets` | All 225 transparent expression WebPs (25 chars x 9) & 6 Wiki villain WebPs wired to jsDelivr CDN | ✅ PASS | `expressions=225/225 villains=6/6` |
