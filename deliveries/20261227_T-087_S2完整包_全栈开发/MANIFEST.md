# MANIFEST — T-087 S2 完整包累计投递

- 任务号：T-087（上传通道切换 · 首次投递）
- 日期：2026-12-27
- 投递人：全栈开发
- 仓库基线：9ed1e9b（host 已有该档）→ **tip：2592014**（s2-prop-world 分支）
- 投递物：`t086-fix5-cumulative_9ed1e9b-2592014.bundle`（累计 bundle，前置 9ed1e9b）+ `logs/` 真实静态自检日志

## 范围（9ed1e9b → 2592014 累计包含）

1. **T-081/T-082 物件层与 2.5D 选型（84a1a16）**：s2_props.json 真源表 14 件；玩家/搭子 CharacterBody2D + move_and_slide() 物理挡墙；物件 StaticBody2D（footprint 贴地）+ 四边物理墙封死无限世界；y_sort 三级嵌套脚底排序；可采集/不可采集辨识（AO/近距出名/采集反馈 vs 无 AO 不出名调暗）。
2. **LAW-1702 收口（9377d34）**：walkmask blocked 格 → WalkmaskWall 物理墙（mask bake）；深水 HACK 按四要素移除；腐犬/夜袭体/partner_micro mover 物理化。
3. **T-084 刷怪根因修复（5843a91）**：ThreatAI 门禁 map_is_v1() → map_mask_active()（map2_v1 恒 false 为根因）+ spawn 不卡物件重试；threat_spawn_map2_test 回归。
4. **T-085 三生态（b97ba7f / 7f6efe5）**：三生态独立体系（wl/oa/mu 前缀，s2_ecos.json 真源）；FXKit 方案 B 接入 GameTables 吃 TuningOverrides。
5. **T-086 完整包集成（a9917b4 / 3c1292e）**：8 向接入（dirs8 表驱动）+ 打击感实挂（闪白/顿帧/震动/预警圈/blob）+ 三生态竖三带 zones v2（wl x<40m / oa 40–84m / mu x≥84m，出生/营地在废土荒原）+ 合成/建造链路。
6. **T-086 打回修复（71bf8fc）**：threat_ai 重名声明（st→st_trauma）；t086_wheel_zoom_test 缩进统一；blob_shadow shader 分支化修复；fx_kit 无树守卫；FXKit 11 处 autoload 引用改 get_node_or_null 缺席守卫。
7. **T-086 第 5 条补修（2592014）**：画师 A-111-ART 修正版 8 向 sheet 5 张按原路径入仓，s1_visual dirs8 零改动自动生效；**程序化占位标注保持**（真美术件数 0，手绘另行排队）。

## 怎么验

### 本机已做（静态自检，真实日志见 logs/static_checks_20261227.log）
- scan_hardcode：**files=58, hits=2101, exit=0（unreg=0）**。
- gdparse 全仓 129 个 .gd：**exit=0 全过**。
- t086_wheel_zoom_test.gd：tab 残留 **0 行**（grep 复核）。
- HACK 标记：非测试代码仅 3 处**历史收口说明注释**（记录已删除的旧 HACK），无活动标记。
- git bundle verify：**okay**（前置 9ed1e9b，sha1）。
- 8 向 sheet 逐像素复核（A-112-ENG）：walk 8 行签名互异、64 帧全唯一、5/5 md5 与画师 kit 一致。

### 主环境复跑步骤（本机无 Godot，未跑）
```bash
git clone <主工程> && cd <工程>
git bundle verify t086-fix5-cumulative_9ed1e9b-2592014.bundle
git fetch t086-fix5-cumulative_9ed1e9b-2592014.bundle HEAD:s2-prop-world-t087 && git checkout s2-prop-world-t087
godot --headless --import   # 首跑必做（重建类缓存）
godot --headless --script project/godot/tests/s2_vfx_test.gd
godot --headless --script project/godot/tests/eco_independence_test.gd
godot --headless --script project/godot/tests/threat_spawn_map2_test.gd
godot --headless --script project/godot/tests/t081_props_test.gd
godot --headless --script project/godot/tests/t086_wheel_zoom_test.gd
# data_separation + S1 回归（ps1 脚本，host 主环境）
```

### host 黑盒实机（验收）
- 撞树/石/墙被挡沿边滑；不踩树冠/蘑菇/巨石；树后遮人。
- 合成：B 包制作面板开 → 配方/材料可见 → 做火把/营火 → 产出进包/快捷栏。
- 建造：V 模式 → 1–9 选建筑 → 落点预览/合法性 → 放置扣资源 → 碰撞/遮挡/修理/拆除（营火/工作台/墙）。
- 8 向行走（尤其斜向朝向）+ attack/gather/hit 动作；滚轮缩放 0.6–2.0；F9 调校；三生态各 1/3 不串戏；>15m 补刷正常。

## 已知问题 / 没验的项（诚实分级）

**未经引擎验证，待 host 复跑（本机无 Godot，不做全绿声明）**：
- 上述全部引擎实跑项（--import、五个测试脚本、data_sep/S1 回归、打包）均未在本机运行过。
- blob_shadow shader 实编译与上屏表现未验证。
- 正式运行（非 --script）下 FXKit get_node_or_null 链路行为未实机回归。
- 8 向 sheet 的游戏内朝向/动作上屏未实机验证。

**已知限制**：
- 初始 threat_01 静态撒点在 props/walls 注册前执行，不查占用（最小改动保留）。
- 全部人物/物件素材为程序化占位（真美术件数 0，画师手绘清单另行排队）。
- 战斗反馈参数（顿帧时长/击退初速/震动 trauma）读 config 表，数值未经手感调优。

**通道说明**：本目录经专用投递仓库推送（见群内 1 行回执），密钥未入群未入仓。
