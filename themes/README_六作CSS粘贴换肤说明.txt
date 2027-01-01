英雄传说：轨迹系列 V9 —— 六套独立 CSS 粘贴换肤包使用指南
================================================================

目录文件清单：
  0. kiseki_v9_base.css               —— 通用基础底座样式（默认：界之轨迹·星穹）
  1. 01_theme_sky_空之轨迹.css         —— 空之轨迹（蔡斯古铜黑曜×黄铜金×翡翠青 · 6孔怀表 · BP游击士评级）
  2. 02_theme_zero_azure_零碧轨迹.css  —— 零/碧之轨迹（克州钴海深蓝×碧树苍青 · ENIGMA II · DP特务支援科评级）
  3. 03_theme_cold_steel_闪之轨迹.css  —— 闪之轨迹（冷锻黑铁钢灰×灰骑白银×帝国赤金 · ARCUS II · AP托尔兹连结）
  4. 04_theme_reverie_创之轨迹.css     —— 创之轨迹（梦幻回廊纯白银镜×苍穹幻蓝×香槟金 · ARCUS II纯白镜核 · RP三线交汇）
  5. 05_theme_daybreak_黎之轨迹.css    —— 黎之轨迹（卡尔瓦德绯红暗夜×霓虹血红×黎明金 · XIPHA GEN-V · L.G.C阵营）
  6. 06_theme_kai_界之轨迹.css         —— 界之轨迹（星穹暗曜靛蓝×晶片冰青×破晓白金 · XIPHA GEN-VI · L.G.C阵营）

如何切换主题（无需修改任何 HTML）：
  方法 A（酒馆 SillyTavern）：
    1) 先将 kiseki_v9_base.css 放入自定义 CSS；
    2) 开局想玩哪一作，直接把对应 01~06 的 CSS 粘贴到末尾覆盖即可；下次换作品直接替换末尾这段主题 CSS。
  方法 B（单文件独立 HTML 预览）：
    将 <style> 末尾原本的主题块替换为任意一份 01~06 CSS，按 F5 刷新即可全站变身。

默认展开与折叠规范：
  - 常驻展开：片头 »HEAD、原厂中/大地图 »MAP、正文剧场 »STORY、行动选项 »ACT、页脚 »FOOT；
  - 默认折叠：»LOCK、»NAVI、»CHAT、»NEWS、»PRO、»CHAR、»MEM 与正文原厂 CG 折叠条（点哪栏开哪栏）。
