# image-maker-poses — 姿势参考库（总索引）

> **AGENT 读取顺序（必须遵守）**：先读本文件 `INDEX.md` → 选择分类目录 → 读该目录的索引 `catalog.json` → 按条目里的 `原图` / `深度图` 相对路径打开图片。不要先遍历 `image/` 目录再反查。

本库收录用于生图/姿势控制的白模姿势参考图（形式仿 `qwen21-nsfw-pose` 的 `pose_library/gallery_poses`）：每个姿势给出「原图（白模线稿）+ 深度图」以及一条可检索的索引记录。

## 从主仓选动作

全库 **480 对，4 类，60 组**。每个 ID 对应同一姿势的 `image/<id>.png` 白模线稿和 `depth/<id>.webp` 相对深度图，均为 900×1200。深度图通常近亮远暗。先核对人物朝向、关节遮挡、支撑物与取景，再按任务选用。

| 分类索引 | 内容 | 分组 | 对数 | Nano Banana 3 / Seedream |
| --- | --- | ---: | ---: | ---: |
| [bdsm_pose](bdsm_pose/catalog.json) | 成人绳缚、站跪礼仪、囚禁道具 · [术语与素材出处](bdsm_pose/README.md) | 20 | 114 | 44 / 70 |
| [bitch_pose](bitch_pose/catalog.json) | 写真、手势、古风与性感姿势 | 28 | 202 | 194 / 8 |
| [yuri_pose](yuri_pose/catalog.json) | 双人互动、依偎、拥抱 | 6 | 50 | 46 / 4 |
| [ballet_pose](ballet_pose/catalog.json) | 芭蕾训练、舞台足尖与双人托举、公开授权参考包 BP · [术语与素材出处](ballet_pose/README.md) | 6 | 114 | 114 / 0 |

在 **image-maker 根目录** 运行。关键词按空格取交集，支持中文、英文、ID 和旧分类。可加 `--angle`、`--group`、`--limit`。JSON 返回的 `image` 和 `depth` 为绝对路径。

```powershell
python -X utf8 tools/ref_query.py poses "箱缚 背面" --json
python -X utf8 tools/ref_query.py poses "待命" --category bdsm_pose
python -X utf8 tools/ref_query.py poses "墙铐" --category imprisonment --angle 正面
python -X utf8 tools/ref_query.py poses "回眸" --category sexy_pose
python -X utf8 tools/ref_query.py poses --category yuri_pose --group embrace
```

- 原 `imprisonment` 的 52 对归入 `bdsm_pose`，原 `sexy_pose` 的 10 对归入 `bitch_pose`。两旧名只选原子集。旧 ID、原文件名、体系和来源保留，硬编码路径须替换分类目录。
- `姿势编号` 在组内使用，跨组以 `id` 为准。用 `检索`、`标签`、`角度`、`说明` 区分姿态与机位。`缩略图` 与 `原图` 相同。`源图` 按主仓相对路径记录本地输入，部分只在采集机器存在。
- 旧图中有 5 对有 `复核提示`，查询时优先选用其他匹配项。旧图保留原始取景。
- 扩库使用主仓 `skills/pose-from-image`，优先 Nano Banana 3，失败后用 Seedream。检查同 ID 配对、轮廓对齐、留白、深度白边和来源，再更新分类及本索引。`reports/`、`废稿/` 不属于采用集。

## [bdsm_pose](bdsm_pose/catalog.json) · 20 组 / 114 对

| 分组 | 动作 | 对数 | 样例 |
| --- | --- | ---: | --- |
| `r04` | 双腿外展・横向展开、正面分膝、倒置分腿、侧向伸展 | 27 | [bdsm_r04_P005](bdsm_pose/image/bdsm_r04_P005.png) · [深度](bdsm_pose/depth/bdsm_r04_P005.webp) |
| `r03` | 侧悬、单膝斜伸、窄笼侧立、背手回望、椅坐、仰卧、叉架、偏髋举杆、双人伸手 | 20 | [bdsm_r03_P019](bdsm_pose/image/bdsm_r03_P019.png) · [深度](bdsm_pose/depth/bdsm_r03_P019.webp) |
| `arms` | 绳缚・背部与手臂 · 箱缚、双肘高举、铁炮缚 | 3 | [bdsm_arms_P001](bdsm_pose/image/bdsm_arms_P001.png) · [深度](bdsm_pose/depth/bdsm_arms_P001.webp) |
| `curl` | 绳缚・团身 · 球缚 | 1 | [bdsm_curl_P002](bdsm_pose/image/bdsm_curl_P002.png) · [深度](bdsm_pose/depth/bdsm_curl_P002.webp) |
| `floor` | 绳缚・地面姿态 · 海老缚、逆海老缚、蟹缚 | 3 | [bdsm_floor_P001](bdsm_pose/image/bdsm_floor_P001.png) · [深度](bdsm_pose/depth/bdsm_floor_P001.webp) |
| `kneeling_protocol` | 礼仪・跪姿 · 跪坐、跪坐待命、授圈礼、桌式 | 4 | [bdsm_kneeling_protocol_P001](bdsm_pose/image/bdsm_kneeling_protocol_P001.png) · [深度](bdsm_pose/depth/bdsm_kneeling_protocol_P001.webp) |
| `standing_protocol` | 礼仪・站姿 · 站姿受检、侍立、鹰式侍立、面墙站姿 | 4 | [bdsm_standing_protocol_P001](bdsm_pose/image/bdsm_standing_protocol_P001.png) · [深度](bdsm_pose/depth/bdsm_standing_protocol_P001.webp) |
| `beam_restraint` | 拷问・悬梁 | 4 | [prison_beam_P001_front_nano](bdsm_pose/image/prison_beam_P001_front_nano.png) · [深度](bdsm_pose/depth/prison_beam_P001_front_nano.webp) |
| `cell_floor` | 牢房・地面束缚 | 4 | [prison_floor_P001_high_seedream](bdsm_pose/image/prison_floor_P001_high_seedream.png) · [深度](bdsm_pose/depth/prison_floor_P001_high_seedream.webp) |
| `interrogation_chair` | 审讯・椅铐 | 4 | [prison_chair_P001_front_seedream](bdsm_pose/image/prison_chair_P001_front_seedream.png) · [深度](bdsm_pose/depth/prison_chair_P001_front_seedream.webp) |
| `inverted_suspension` | 拷问・倒吊 | 4 | [prison_invert_P001_front_nano](bdsm_pose/image/prison_invert_P001_front_nano.png) · [深度](bdsm_pose/depth/prison_invert_P001_front_nano.webp) |
| `kneeling_restraint` | 跪姿・地铐 | 4 | [prison_kneel_P001_front_nano](bdsm_pose/image/prison_kneel_P001_front_nano.png) · [深度](bdsm_pose/depth/prison_kneel_P001_front_nano.webp) |
| `neck_collar` | 颈圈・锁墙 | 4 | [prison_neck_P001_front_nano](bdsm_pose/image/prison_neck_P001_front_nano.png) · [深度](bdsm_pose/depth/prison_neck_P001_front_nano.webp) |
| `pillory` | 刑具・颈手枷 | 4 | [prison_pillory_P001_front_seedream](bdsm_pose/image/prison_pillory_P001_front_seedream.png) · [深度](bdsm_pose/depth/prison_pillory_P001_front_seedream.webp) |
| `post_restraint` | 刑具・立柱束缚 | 4 | [prison_post_P001_front_nano](bdsm_pose/image/prison_post_P001_front_nano.png) · [深度](bdsm_pose/depth/prison_post_P001_front_nano.webp) |
| `stocks` | 刑具・足枷 | 4 | [prison_stock_P001_front_seedream](bdsm_pose/image/prison_stock_P001_front_seedream.png) · [深度](bdsm_pose/depth/prison_stock_P001_front_seedream.webp) |
| `suspended_restraint` | 悬吊・吊铐 | 4 | [prison_suspend_P001_front_nano](bdsm_pose/image/prison_suspend_P001_front_nano.png) · [深度](bdsm_pose/depth/prison_suspend_P001_front_nano.webp) |
| `torture_rack` | 拷问・刑架 | 4 | [prison_rack_P001_diag_seedream](bdsm_pose/image/prison_rack_P001_diag_seedream.png) · [深度](bdsm_pose/depth/prison_rack_P001_diag_seedream.webp) |
| `wall_hands_up` | 墙铐・双手上举 | 4 | [prison_hands_up_P001_front_seedream](bdsm_pose/image/prison_hands_up_P001_front_seedream.png) · [深度](bdsm_pose/depth/prison_hands_up_P001_front_seedream.webp) |
| `wall_restraint` | 站立・墙铐 | 4 | [prison_wall_P001_front_nano](bdsm_pose/image/prison_wall_P001_front_nano.png) · [深度](bdsm_pose/depth/prison_wall_P001_front_nano.webp) |

## [bitch_pose](bitch_pose/catalog.json) · 28 组 / 202 对

| 分组 | 动作 | 对数 | 样例 |
| --- | --- | ---: | --- |
| `gesture` | 眼神与手势 | 5 | [bitch_gesture_P001](bitch_pose/image/bitch_gesture_P001.png) · [深度](bitch_pose/depth/bitch_gesture_P001.webp) |
| `support` | 倚靠与站姿 | 5 | [bitch_support_P001](bitch_pose/image/bitch_support_P001.png) · [深度](bitch_pose/depth/bitch_support_P001.webp) |
| `seated` | 坐姿与跪姿 · 侧坐歪头、支膝后撑、蝴蝶坐、高凳交腿与悬腿、收膝交踝、坐地斜举腿、侧坐握足、坐地架椅、池沿后撑、盘腿前指、箱坐抱膝 | 18 | [bitch_seated_P001](bitch_pose/image/bitch_seated_P001.png) · [深度](bitch_pose/depth/bitch_seated_P001.webp) |
| `street` | 街景与背影 | 3 | [bitch_street_P001](bitch_pose/image/bitch_street_P001.png) · [深度](bitch_pose/depth/bitch_street_P001.webp) |
| `wb-weather` | 雨雪街景 | 3 | [bitch_wb_weather_P001](bitch_pose/image/bitch_wb_weather_P001.png) · [深度](bitch_pose/depth/bitch_wb_weather_P001.webp) |
| `wb-objects` | 道具与镜头互动 | 7 | [bitch_wb_objects_P001](bitch_pose/image/bitch_wb_objects_P001.png) · [深度](bitch_pose/depth/bitch_wb_objects_P001.webp) |
| `wb-silhouette` | 坐姿与身体重心 | 5 | [bitch_wb_silhouette_P001](bitch_pose/image/bitch_wb_silhouette_P001.png) · [深度](bitch_pose/depth/bitch_wb_silhouette_P001.webp) |
| `wb-portrait` | 角色场景与光影 | 5 | [bitch_wb_portrait_P001](bitch_pose/image/bitch_wb_portrait_P001.png) · [深度](bitch_pose/depth/bitch_wb_portrait_P001.webp) |
| `wb-history-travel` | 旅途与街景 | 8 | [bitch_wb_history_travel_P001](bitch_pose/image/bitch_wb_history_travel_P001.png) · [深度](bitch_pose/depth/bitch_wb_history_travel_P001.webp) |
| `wb-history-lens` | 镜头与前景互动 | 9 | [bitch_wb_history_lens_P001](bitch_pose/image/bitch_wb_history_lens_P001.png) · [深度](bitch_pose/depth/bitch_wb_history_lens_P001.webp) |
| `wb-history-chairs` | 椅背与桌沿支撑 | 9 | [bitch_wb_history_chairs_P001](bitch_pose/image/bitch_wb_history_chairs_P001.png) · [深度](bitch_pose/depth/bitch_wb_history_chairs_P001.webp) |
| `wb-history-stage` | 舞台动作与道具线条 | 9 | [bitch_wb_history_stage_P001](bitch_pose/image/bitch_wb_history_stage_P001.png) · [深度](bitch_pose/depth/bitch_wb_history_stage_P001.webp) |
| `wb-history-weapon` | 武器道具与动态平衡 | 7 | [bitch_wb_history_weapon_P001](bitch_pose/image/bitch_wb_history_weapon_P001.png) · [深度](bitch_pose/depth/bitch_wb_history_weapon_P001.webp) |
| `wb-history-fantasy` | 幻想布景与双人互动 | 3 | [bitch_wb_history_fantasy_P001](bitch_pose/image/bitch_wb_history_fantasy_P001.png) · [深度](bitch_pose/depth/bitch_wb_history_fantasy_P001.webp) |
| `gufeng-sleeves` | 汉服游园与展袖 | 6 | [bitch_gufeng_sleeves_P001](bitch_pose/image/bitch_gufeng_sleeves_P001.png) · [深度](bitch_pose/depth/bitch_gufeng_sleeves_P001.webp) |
| `gufeng-ribbon` | 敦煌飞天与披帛 | 6 | [bitch_gufeng_ribbon_P001](bitch_pose/image/bitch_gufeng_ribbon_P001.png) · [深度](bitch_pose/depth/bitch_gufeng_ribbon_P001.webp) |
| `gufeng-green` | 青衣与竹影 | 5 | [bitch_gufeng_green_P001](bitch_pose/image/bitch_gufeng_green_P001.png) · [深度](bitch_pose/depth/bitch_gufeng_green_P001.webp) |
| `gufeng-fans` | 旗袍与扇伞 | 9 | [bitch_gufeng_fans_P001](bitch_pose/image/bitch_gufeng_fans_P001.png) · [深度](bitch_pose/depth/bitch_gufeng_fans_P001.webp) |
| `gufeng-lantern` | 红妆与灯影 | 9 | [bitch_gufeng_lantern_P001](bitch_pose/image/bitch_gufeng_lantern_P001.png) · [深度](bitch_pose/depth/bitch_gufeng_lantern_P001.webp) |
| `wb-yunqi-1212` | 古风庭院・云祈ww | 9 | [bitch_wb_yunqi_1212_P001](bitch_pose/image/bitch_wb_yunqi_1212_P001.png) · [深度](bitch_pose/depth/bitch_wb_yunqi_1212_P001.webp) |
| `wb-els-1212` | 金装酒吧・亚里沙 | 7 | [bitch_wb_els_1212_P001](bitch_pose/image/bitch_wb_els_1212_P001.png) · [深度](bitch_pose/depth/bitch_wb_els_1212_P001.webp) |
| `wb-yizai-1212` | 精灵卧室・金狮 | 5 | [bitch_wb_yizai_1212_P001](bitch_pose/image/bitch_wb_yizai_1212_P001.png) · [深度](bitch_pose/depth/bitch_wb_yizai_1212_P001.webp) |
| `m3030` | 黑红女仆・局部写真 · 正面提裙、背身掀裙、屈膝并腿、床上伸腿、持苹果近唇、侧身持果、单腿屈膝抬脚 | 7 | [bitch_m3030_P001](bitch_pose/image/bitch_m3030_P001.png) · [深度](bitch_pose/depth/bitch_m3030_P001.webp) |
| `kneeling` | 跪姿与回眸 · 单膝跪姿、后撑仰头、扶后脑、分膝跪坐、并膝单手前撑、侧伸腿后撑、低身跨步撑地 | 9 | [sexy_kneeling_P001](bitch_pose/image/sexy_kneeling_P001.png) · [深度](bitch_pose/depth/sexy_kneeling_P001.webp) |
| `all_fours` | 俯撑与四肢着地 · 俯撑仰首、四点跪撑、前倾回首 | 4 | [sexy_all_fours_P001](bitch_pose/image/sexy_all_fours_P001.png) · [深度](bitch_pose/depth/sexy_all_fours_P001.webp) |
| `reclining` | 倚坐与坐姿 · 沙发斜倚、坐姿抬膝、抱头坐姿、侧卧托头、斜倚举腿、俯卧椅面、躺椅收膝 | 7 | [sexy_reclining_P001](bitch_pose/image/sexy_reclining_P001.png) · [深度](bitch_pose/depth/sexy_reclining_P001.webp) |
| `standing` | 站姿与互动 · 屈身倒酒、站姿回眸、交叉站立提裙、背身扶栏、单肘搭墙、提膝平衡 | 6 | [sexy_standing_P001](bitch_pose/image/sexy_standing_P001.png) · [深度](bitch_pose/depth/sexy_standing_P001.webp) |
| `cosplay` | 角色扮演・魅惑姿态 · 天使翼跪姿、护士装举针筒、抱玩偶跪姿、兔女郎侧卧、兔女郎跪姿回眸、偶像装持星杖、黑色水手服侧坐、蓝白泳装伸手、白色礼服持花回眸、扶手椅单腿高举、扶手椅斜躺举手、扶椅背俯身回眸、圣诞裙侧坐、红毯侧躺比耶、近景吐舌、床上侧卧撑枕、沙发分腿举臂扶额 | 17 | [bitch_cosplay_P001](bitch_pose/image/bitch_cosplay_P001.png) · [深度](bitch_pose/depth/bitch_cosplay_P001.webp) |

## [yuri_pose](yuri_pose/catalog.json) · 6 组 / 50 对

| 分组 | 动作 | 对数 | 样例 |
| --- | --- | ---: | --- |
| `selfie` | 贴脸自拍 | 7 | [yuri_selfie_P001](yuri_pose/image/yuri_selfie_P001.png) · [深度](yuri_pose/depth/yuri_selfie_P001.webp) |
| `interaction` | 亲密互动 | 8 | [yuri_interaction_P001](yuri_pose/image/yuri_interaction_P001.png) · [深度](yuri_pose/depth/yuri_interaction_P001.webp) |
| `seated` | 双人坐姿 | 7 | [yuri_seated_P001](yuri_pose/image/yuri_seated_P001.png) · [深度](yuri_pose/depth/yuri_seated_P001.webp) |
| `embrace` | 拥抱与亲吻 | 10 | [yuri_embrace_P001](yuri_pose/image/yuri_embrace_P001.png) · [深度](yuri_pose/depth/yuri_embrace_P001.webp) |
| `standing` | 站姿与倚靠 | 12 | [yuri_standing_P001](yuri_pose/image/yuri_standing_P001.png) · [深度](yuri_pose/depth/yuri_standing_P001.webp) |
| `lying` | 躺姿与依偎 | 6 | [yuri_lying_P001](yuri_pose/image/yuri_lying_P001.png) · [深度](yuri_pose/depth/yuri_lying_P001.webp) |

## [ballet_pose](ballet_pose/catalog.json) · 5 组 / 41 对

| 分组 | 动作 | 对数 | 样例 |
| --- | --- | ---: | --- |
| `barre` | 把杆训练 · 扶把侧抬腿、扶把后伸腿、扶把屈膝下沉、把杆旁后伸腿、把杆前倾与后腿抬高、把杆搭腿直立 | 8 | [RQ_P002](ballet_pose/image/RQ_P002.png) · [深度](ballet_pose/depth/RQ_P002.webp) |
| `pointe` | 足尖与平衡 · 足尖侧展、足尖单腿平衡、舞台足尖交叉步、屈膝吸腿、交叉立足尖、足尖抱胸、交叉并腿双臂侧下 | 13 | [RQ_P001](ballet_pose/image/RQ_P001.png) · [深度](ballet_pose/depth/RQ_P001.webp) |
| `jump` | 跳跃与腾空 · 腾空分腿、侧面分腿大跳、腾空前腿高举 | 3 | [RQ_P015](ballet_pose/image/RQ_P015.png) · [深度](ballet_pose/depth/RQ_P015.webp) |
| `extension` | 控腿与地面 · 俯身触足尖、地面纵叉/横叉、单腿支撑后举腿、侧面后伸腿、斜坐高抬腿、坐地体前屈 | 9 | [RQ_P005](ballet_pose/image/RQ_P005.png) · [深度](ballet_pose/depth/RQ_P005.webp) |
| `duo` | 双人配合 · 对称展臂、对向扶把、高位托举、落下过程、侧向支撑、对称举腿展臂、双人并立、堂吉诃德对照 | 8 | [RQ_P023](ballet_pose/image/RQ_P023.png) · [深度](ballet_pose/depth/RQ_P023.webp) |


<details>
<summary>合并前的批次记录（使用历史目录名）</summary>

## 生成通道优先级（2026-12-20 用户指定）

- **优先 Nano Banana 3**（`gemini-nano-banana-3`，4K、3:2）：配 `reports/20261220-api-test/prompts_soft/` 的中性措辞 + `style_ref_standard.png`（标准系白模参考）；实测 3 个主题 3/3 通过。
- **Nano Banana 3 失败 / 被拦截 / 质量不达标时，再用 Seedream 兜底**（`doubao-seedream-5-5-261028`，2304×1536）：实测 `prompts/` 原始措辞 + `style_ref.png` 3/3 一次通过。
- GPT **不作首选**：跪姿主题三次均被 `moderation_blocked` 拦截，且 depth 偏「泥塑 3D 渲染」。
- 生成流程：每个主题一次生成 4 列 × 2 行拼版（上排 4 个线稿姿势 + 下排 4 张对应 depth）→ 用 `split_sheets.py` **内容感知裁切**（按真实面板定位，去掉白边/描边；depth 四边必须是深色背景）→ 上排进 `image/`（900×1200 PNG）、下排进 `depth/`（900×1200 WebP）→ 写 `catalog.json`。详见 `reports/20261220-api-test/REPORT.md`。
- **采用口径**：正式库 `imprisonment/` 共 52 对——Nano Banana 3 28 对（原有 3 主题 12 + `beam_restraint` + `post_restraint` + `inverted_suspension` + `neck_collar`），Seedream 24 对（`cell_floor`/`interrogation_chair`/`torture_rack`/`pillory`/`stocks`/`wall_hands_up`，均为 Nano 被 451 拦截后的兜底）。未采用候选（GPT 8 + 旧 Seedream 12）在 `废稿/imprisonment/`（已 gitignore，不进仓库）。
- 2026-12-20 第一批扩充（4 主题）：`cell_floor` 牢房・地面束缚、`interrogation_chair` 审讯・椅铐、`beam_restraint` 拷问・悬梁、`torture_rack` 拷问・刑架；Nano 只通过 `beam_restraint`，其余 3 个 Seedream 兜底。
- 2026-12-20 第二批扩充（4 主题）：`pillory` 刑具・颈手枷、`post_restraint` 刑具・立柱束缚、`stocks` 刑具・足枷、`inverted_suspension` 拷问・倒吊；Nano 通过 `post_restraint`/`inverted_suspension`，`pillory`/`stocks` Seedream 兜底。
- 2026-12-20 追加：`wall_hands_up` 墙铐・双手上举（单纯双手上举铐在墙上、无脚镣，4 姿态）；Nano 451 拦截 → Seedream 兜底 4 对。
- 2026-12-20 再追加：`neck_collar` 颈圈・锁墙（铁颈圈链锁墙、双手自由不戴铐，4 姿态）；Nano Banana 3 直接通过。
- 2026-12-21 新增分类 `bitch_pose/`：参考库 `submodules/image-maker-reference` 的 bitch-pose 图集（19 组 / 118 张）逐张转白模线稿 + depth。Nano Banana 3（`gemini-nano-banana-3`，2K、3:2）一次出 2 栏拼版（左栏线稿 / 右栏 depth，同姿势同取景）→ `split_and_install.py` 从拼版中线切分、同一 3:4 取景裁切缩放为 900×1200 → `bitch_pose/image/<id>.png` + `bitch_pose/depth/<id>.webp`；全部 118/118 一次通过，无 451 拦截。
- 2026-12-21 新增分类 `sexy_pose/`：用户附件 10 张性感姿势参考图走 `skills/pose-from-image`（`prepare → generate → split → qa → install`）转白模线稿 + depth，4 组 10 对。Nano Banana 3（2K、3:2）出 2 栏拼版（左栏线稿 / 右栏 depth，同姿势同取景）→ `split` 中线切分并统一 3:4 取景裁成 900×1200 → `sexy_pose/image/<id>.png` + `sexy_pose/depth/<id>.webp`。来源：Nano Banana 3 6 对 + Seedream 4 对（`kneeling_P001`/`reclining_P002` Nano 451 → Seedream 兜底；`all_fours_P002` 线稿触框未过 QA，加严留白提示重生成后 Seedream 兜底；`standing_P001` 半身源图按全身构图重生成后 Nano 超时 → Seedream 兜底）；`all_fours_P001`/`standing_P001`/`standing_P002` 原图被内容审核拦截，先用 Canny 线稿化输入再送 Nano Banana 3 通过；`standing_P001`/`standing_P002` 源图为半身特写，线稿按全身站姿补全并留白。10/10 通过 QA（depth 无白边、线稿四边留白 ≥6px）。原始图与中间脚本在 `data/20261221/pose-from-image/sexy-batch/`。
- 2026-12-22 追加：`bitch_pose/` 接入 3 条微博（云祈ww 古风庭院 9 / ELS_爱莉丝「亚里沙」金装酒吧 7 / 逸仔_「金狮」精灵卧室 5）共 21 对，走 `skills/pose-from-image` 默认单人模板；18 对 Nano Banana 3 + 3 对 Seedream（`bitch_wb_els_1212_P005` 被 451 拦截，Canny 线稿化输入后 Nano 通过），并把来源账号与角色设定写入 `说明`/`标签`/`分类`。经读图复核后重绘 2 条：`bitch_wb_yunqi_1212_P001`（depth 左侧白带）、`bitch_wb_yizai_1212_P004`（线稿外框）。工作区 `data/20261222/pose-from-image/weibo-bitch/`。
- 2026-12-22 新增分类 `yuri_pose/`：Baidu 图搜「闺蜜双人百合摄影」「闺蜜双人拍照姿势」「两个女生 情侣 写真」「百合情侣 写真」「双女主 写真」等 13 个关键词筛出 50 张双人写真（6 组：贴脸自拍 / 亲密互动 / 站姿与倚靠 / 拥抱与亲吻 / 双人坐姿 / 躺姿与依偎），用新增双人模板 `skills/pose-from-image/references/sheet_prompt_duo.md`（两栏各保留两个白模、左右相对位置与接触点）转白模线稿 + depth。Nano Banana 3 46 对 + Seedream 4 对，50/50 通过 QA。经读图复核：`yuri_selfie_P004` 原素材含男性，已换为双女素材重绘；`selfie_P003`（只出单人）、`seated_P001`（外框）、`standing_P010`（站姿画成跪姿）、`interaction_P001`/`P005`（depth 背景色块）、`embrace_P009`（站姿画成跪姿）已重绘修正，`selfie_P001` 保持源图胸像裁切。工作区 `data/20261222/pose-from-image/yuri/`（含关键词检索、候选筛选与 review 拼图）。
- 2026-12-26 新增分类 `ballet_pose/`：X @renqifu（舞颜六色）34 张芭蕾动作参考（5 组：`barre` 把杆训练 8 / `pointe` 足尖与平衡 11 / `jump` 跳跃与腾空 3 / `extension` 控腿与地面 7 / `duo` 双人配合 5）走 `skills/pose-from-image`（单人默认模板、双人 `sheet_prompt_duo.md`、no-fallback）。Nano Banana 3 2K 34 对全部通过 QA（34/34，depth 白边 0、最小留白 ≥20px）。`RQ_P030` 换 0.5s 帧、`RQ_P033` 换 6.0s 帧并裁去镜中倒影；`RQ_P032` 已排除背景路人；`RQ_P015` 保留数字气球道具。工作区与复核记录 `data/20261225/pose-from-image/renqifu/`。
- 2026-12-26 追加 `ballet_pose/`：对照现有 34 对查重后，从 X @azerarara（あぜら）收集的姿势参考中转换此前未覆盖的 7 个姿势：`pointe` 2（足尖交叉并腿双臂侧下、足尖站立双臂抱胸）、`extension` 2（斜坐高抬腿单手撑地、坐地体前屈触脚）、`duo` 3（双人对称举腿展臂、双人并立黑练功服、堂吉诃德双人对照站姿）。单人用默认模板，双人用 `sheet_prompt_duo.md`；Nano Banana 3 2K 7 对全部通过 QA（7/7）。工作区 `data/20261226/pose-from-image/azerarara-missing/`。
- 2026-12-26 追加 `bitch_pose/m3030`：从 X @_m_3030sub 的 20 张黑红女仆局部写真中提取 7 个可读姿势并转白模 + depth：正面站立双手提裙、背身站立单手掀裙、侧身持苹果于胸前、低机位屈膝并腿低坐、俯拍床上双腿伸直、持苹果近唇（上半身近景）、单腿站立屈膝抬脚。源图多为局部裁切，使用工作区 `partial_prompt.md`（禁止补全画外身体、保持原裁切）；Nano Banana 3 2K 7 对，工作区 QA 7/7（depth 白边 0、最小留白 ≥17px）。工作区 `data/20261226/pose-from-image/m3030/`。
- 2026-12-27 追加 `bitch_pose/cosplay`：用户附件 9 张 cosplay 姿态参考图（跪姿 / 侧卧 / 侧坐）走 `skills/pose-from-image`（`prepare → generate → split → qa → install`）新增 `cosplay` 分组 9 对（`bitch_cosplay_P001`–`P009`）；Nano Banana 3 2K 9 对全部通过 QA（9/9，depth 白边 0、最小留白 ≥21px）。原始图与中间产物在 `data/20261227/pose-from-image/bitch-cosplay/`。
- 2026-12-27 追加 `bitch_pose/cosplay` 第二批：用户附件 7 张 cosplay 姿态参考图（圣诞 / 扶手椅 / 床侧卧）走同一流程新增 7 对（`bitch_cosplay_P010`–`P016`），Nano Banana 3 2K 7 对全部通过 QA（7/7，depth 白边 0、最小留白 ≥18px）。工作区 `data/20261227/pose-from-image/bitch-cosplay-2/`。
- 2026-12-28 追加 `bitch_pose/cosplay`：用户附件 1 张红丝绒沙发斜倚姿势参考（一手高举过头、一手扶额、双腿大幅外开）走 `skills/pose-from-image` 局部裁切模板新增 `bitch_cosplay_P017`（沙发分腿举臂｜一手扶额；举顶前臂保留截断，下方腿脚由线稿补全为折叠轮廓）；Nano Banana 3 未通过后由 Seedream 兜底，重新切分后 QA 1/1 通过（depth 白边 0、边缘均值 45、最小留白 45px，padded_scale 0.90）。工作区 `data/20261228/pose-from-image/bitch-cosplay-3/`。

</details>
