# 英雄传说：轨迹系列 V9.3 全 13 作合一酒馆 / Rili 生产套件（空之轨迹 → 界之轨迹）

> **五批次全量复查与架构验收状态**：**53 / 53 PASS (100.0%)**（详见 `V9_TRIGGER_TEST_REPORT.md`）
> **V9.3 旗舰全量亮点**：
> 1. **66/66 核心反派与非路人 NPC 零缺失补全 + Anti-OOC 灵魂红线**：补齐全部 51 名缺失反派/重要配角世界书档案、黑箱剧透掩码与官图立绘（含梅尔基奥/维欧拉/约鲁达/阿里欧克/西梅翁/乌尔莉卡等 6 名黎/界高危反派与 50 项高频中文别名）；
> 2. **25 核心角色 × 9 格 = 225 张透明 WebP 实时纯 CSS 表情差分**：基于世界书性格与 Anti-OOC 定制生成，通过 `»D|` / `»DU|` 的 `data-em` 与近义词矩阵实时无刷新切换高清差分半身立绘（支持 Plain 与酒馆 `.custom-` 双模式）；
> 3. **112 幕两阶段预载缓冲桥**（`111` 条跨幕/跨章衔接桥 `0` 断链 + `22` 条跨章/跨作悬崖红牌硬锁，严禁断章强行收兵）；
> 4. **每幕顶部硬边界 + GM 机密暗线导演层** + **四大部 13 作物理隔离总导航表** + **常驻塞姆利亚核心世界观总纲**；
> 5. **三维四级身份认知权限黑箱（`L0 < L1 < L2 < L3`）** + **50 条卧底/伏笔零泄底掩码**；
> 6. **全 89 条正则通过 Rili `safe-regex` 硬检**（`sh_all <= 1`、`q <= 10`、0 逆向环视、JS `/u` 零错）+ `set-textinput` / `append-textinput` + **CSS2 真 `16:9` 免疫防裁切** + **纯存档 1-Hit 熔断**。

## 一、核心交付文件与 jsDelivr CDN 直链

| 模块 | 文件路径 | jsDelivr CDN 直链 |
|---|---|---|
| **统一自动触发 CSS（推荐 · 含225张表情切图）** | `css/kiseki_v9_unified_cdn.css` | `https://cdn.jsdelivr.net/gh/pengyanchang1-glitch/dididala@kiseki_release_v9/css/kiseki_v9_unified_cdn.css` |
| **6套单作粘贴主题 CSS** | `css/themes_cdn/01..06_*.css` | `https://cdn.jsdelivr.net/gh/pengyanchang1-glitch/dididala@kiseki_release_v9/css/themes_cdn/` |
| **全 13 作原典世界书（634 条目 / 3.12 MiB · 含常驻世界观+51反派NPC+Anti-OOC）** | `worldbook/英雄传说轨迹系列_V9全13作合一完全原典世界书.json` | `https://cdn.jsdelivr.net/gh/pengyanchang1-glitch/dididala@kiseki_release_v9/worldbook/英雄传说轨迹系列_V9全13作合一完全原典世界书.json` |
| **V9.3 安全正则包（89 规则）** | `regex/kiseki_v9_unified_regex.json` | `https://cdn.jsdelivr.net/gh/pengyanchang1-glitch/dididala@kiseki_release_v9/regex/kiseki_v9_unified_regex.json` |
| **四端联动总控提示词** | `prompt/kiseki_v9_master_prompt.md` | `https://cdn.jsdelivr.net/gh/pengyanchang1-glitch/dididala@kiseki_release_v9/prompt/kiseki_v9_master_prompt.md` |
| **24角色 Anti-OOC 表情提示词清册** | `prompt/kiseki_expression_prompts_manifest.md` | `https://cdn.jsdelivr.net/gh/pengyanchang1-glitch/dididala@kiseki_release_v9/prompt/kiseki_expression_prompts_manifest.md` |
| **五批次全量复查测试报告** | `V9_TRIGGER_TEST_REPORT.md` | `https://cdn.jsdelivr.net/gh/pengyanchang1-glitch/dididala@kiseki_release_v9/V9_TRIGGER_TEST_REPORT.md` |

## 二、关联资产分片分支（全部 HTTP 200）
- `kiseki_core` / `kiseki_maps` / `kiseki_chars_rip` / `kiseki_avatars` / `kiseki_portraits_a` / `kiseki_portraits_b` / `kiseki_lore` / `kiseki_release_v9`（含 `assets/expressions/` 225 张透明表情 WebP 与 `assets/villains/` 6 张补全反派 WebP）
