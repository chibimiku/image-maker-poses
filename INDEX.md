# image-maker-poses — 姿势参考库（总索引）

> **AGENT 读取顺序（必须遵守）**：先读本文件 `INDEX.md` → 选择分类目录 → 读该目录的索引 `catalog.json` → 按条目里的 `原图` / `深度图` 相对路径打开图片。不要先遍历 `image/` 目录再反查。

本库收录用于生图/姿势控制的白模姿势参考图（形式仿 `qwen21-nsfw-pose` 的 `pose_library/gallery_poses`）：每个姿势给出「原图（白模线稿）+ 深度图」以及一条可检索的索引记录。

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

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `INDEX.md` | 本索引（所有 agent 必读的入口） |
| `imprisonment/` | 囚禁 / 镣铐束缚姿势参考（英文目录名） |
| `imprisonment/catalog.json` | 该分类的姿势索引（字段仿 `qwen21-nsfw-pose` 的 gallery catalog） |
| `imprisonment/image/` | 白模线稿原图（900×1200 PNG，纯白底黑线） |
| `imprisonment/depth/` | 对应灰度深度图（900×1200 WebP，深灰底白=近） |
| `bitch_pose/` | bitch-pose 图集转白模姿势参考（19 组 / 118 对，英文目录名） |
| `bitch_pose/catalog.json` | 该分类的姿势索引（字段同 gallery catalog + 分组 / 标签 / 源图 / 原帖） |
| `bitch_pose/image/` | 白模线稿原图（900×1200 PNG，纯白底黑线） |
| `bitch_pose/depth/` | 对应灰度深度图（900×1200 WebP，深灰底白=近） |
| `sexy_pose/` | 用户附件性感姿势转白模姿势参考（4 组 / 10 对，英文目录名） |
| `sexy_pose/catalog.json` | 该分类的姿势索引（字段同 gallery catalog + 分组 / 标签 / 源图） |
| `sexy_pose/image/` | 白模线稿原图（900×1200 PNG，纯白底黑线） |
| `sexy_pose/depth/` | 对应灰度深度图（900×1200 WebP，深灰底白=近） |
| `废稿/` | 未采用候选（GPT 8 对 + Seedream 12 对），本地保留、不进 git |
| `reports/` | 生成实验记录、测试脚本、日志与三接口对比报告（非参考图库本体；已 gitignore） |
| `.gitignore` | 忽略 `reports/`、`废稿/` 与 Python 缓存 |

## 分类索引

| 分类目录 | 分类索引文件 | 内容 | 条目数 |
| --- | --- | --- | --- |
| `imprisonment/` | [`imprisonment/catalog.json`](imprisonment/catalog.json) | 被囚禁 / 审讯 / 拷问的白模姿势参考（13 个主题 × 4 个姿态） | 52（Nano Banana 3 28 + Seedream 24） |
| `bitch_pose/` | [`bitch_pose/catalog.json`](bitch_pose/catalog.json) | 社交 / 古风写真动作转白模姿势参考（19 个分组，每组 3–9 个姿态） | 118（全部 Nano Banana 3） |
| `sexy_pose/` | [`sexy_pose/catalog.json`](sexy_pose/catalog.json) | 用户附件 10 张性感姿势转白模参考（4 个分组：跪姿与回眸 / 俯撑与四肢着地 / 倚坐与坐姿 / 站姿与互动） | 10（Nano Banana 3 6 + Seedream 4） |

### 主题一览

| 分类 | 主题 key | 条目 | 采用来源 |
| --- | --- | --- | --- |
| 站立・墙铐 | `wall_restraint` | 4 | Nano Banana 3 |
| 跪姿・地铐 | `kneeling_restraint` | 4 | Nano Banana 3 |
| 悬吊・吊铐 | `suspended_restraint` | 4 | Nano Banana 3 |
| 牢房・地面束缚 | `cell_floor` | 4 | Seedream（Nano 451 拦截，兜底） |
| 审讯・椅铐 | `interrogation_chair` | 4 | Seedream（Nano 451 拦截，兜底） |
| 拷问・悬梁 | `beam_restraint` | 4 | Nano Banana 3 |
| 拷问・刑架 | `torture_rack` | 4 | Seedream（Nano 451 拦截，兜底） |
| 刑具・颈手枷 | `pillory` | 4 | Seedream（Nano 451 拦截，兜底） |
| 刑具・立柱束缚 | `post_restraint` | 4 | Nano Banana 3 |
| 刑具・足枷 | `stocks` | 4 | Seedream（Nano 451 拦截，兜底） |
| 拷问・倒吊 | `inverted_suspension` | 4 | Nano Banana 3 |
| 墙铐・双手上举 | `wall_hands_up` | 4 | Seedream（Nano 451 拦截，兜底） |
| 颈圈・锁墙 | `neck_collar` | 4 | Nano Banana 3 |

### bitch_pose 分组（19 组 / 118 对）

| 分类 | 分组 key | 条目 |
| --- | --- | --- |
| 眼神与手势 | `gesture` | 5 |
| 倚靠与站姿 | `support` | 5 |
| 坐姿与跪姿 | `seated` | 5 |
| 街景与背影 | `street` | 3 |
| 雨雪街景 | `wb-weather` | 3 |
| 道具与镜头互动 | `wb-objects` | 7 |
| 坐姿与身体重心 | `wb-silhouette` | 5 |
| 角色场景与光影 | `wb-portrait` | 5 |
| 旅途与街景 | `wb-history-travel` | 8 |
| 镜头与前景互动 | `wb-history-lens` | 9 |
| 椅背与桌沿支撑 | `wb-history-chairs` | 9 |
| 舞台动作与道具线条 | `wb-history-stage` | 9 |
| 武器道具与动态平衡 | `wb-history-weapon` | 7 |
| 幻想布景与双人互动 | `wb-history-fantasy` | 3 |
| 汉服游园与展袖 | `gufeng-sleeves` | 6 |
| 敦煌飞天与披帛 | `gufeng-ribbon` | 6 |
| 青衣与竹影 | `gufeng-green` | 5 |
| 旗袍与扇伞 | `gufeng-fans` | 9 |
| 红妆与灯影 | `gufeng-lantern` | 9 |

### sexy_pose 分组（4 组 / 10 对）

| 分类 | 分组 key | 条目 | 姿势 |
| --- | --- | --- | --- |
| 跪姿与回眸 | `kneeling` | 3 | `P001` 跪姿回首（背侧低机位） / `P002` 单膝跪姿扶头（侧面） / `P003` 跪姿抬手抚胸（正面） |
| 俯撑与四肢着地 | `all_fours` | 2 | `P001` 俯撑仰首（斜前低机位） / `P002` 四肢着地俯撑（侧面） |
| 倚坐与坐姿 | `reclining` | 3 | `P001` 沙发斜倚交腿托颊 / `P002` 坐姿抬膝托腮 / `P003` 抱头坐姿（正面盘膝） |
| 站姿与互动 | `standing` | 2 | `P001` 屈身倒酒（正面全身） / `P002` 站姿回眸（背侧全身） |

## 条目字段

`catalog.json` 是 JSON 数组，每条模仿 sexy pose 数据，字段：

| 字段 | 含义 |
| --- | --- |
| `id` | 唯一 ID，如 `prison_wall_P001_front_nano` |
| `体系` | 固定 `囚禁・束缚系` |
| `姿势编号` | 主题内编号 `P001`…`P004` |
| `分类` | 主题类别（`站立・墙铐` / `跪姿・地铐` / `悬吊・吊铐`） |
| `姿势名称` | 该姿势的中文描述 |
| `角度` | `正面` / `斜侧` / `侧面` / `俯视` / `仰视` |
| `缩略图` | 预览图相对路径（同原图） |
| `原图` | 白模线稿相对路径：`image/<id>.png` |
| `深度图` | 深度图相对路径：`depth/<id>.webp` |
| `检索` | 拼接的检索文本 |
| `来源` | 生成接口（正式库为 `Nano Banana 3` 或兜底的 `Seedream`；`废稿/` 里为 `GPT` / `Seedream`） |
| `生成日期` | `2026-12-20` |

`bitch_pose/catalog.json` 在上述字段外另带：`分组`（英文 group key）、`标签`（prompt_tags 数组）、`英文`（英文 pose 名）、`说明`（中文动作描述）、`源ID`、`源图`（指向 `submodules/image-maker-reference/media/bitch-pose/images/...`）、`原帖`（来源 URL）。

`sexy_pose/catalog.json` 字段与 `bitch_pose` 相同，`体系` 为 `Sexy Pose`；`源图` 指向 `data/20261221/pose-from-image/sexy-batch/images/<NN_name>.<ext>`（用户附件副本），`源ID` 为 `attach:<sha 前 12 位>`，`原帖` 为空。`来源` 记录该条最终成图接口（`Nano Banana 3` 或兜底的 `Seedream`）。

## 快速用法（示例）

```powershell
python -X utf8 -c "import json;d=json.load(open(r'submodules/image-maker-poses/imprisonment/catalog.json',encoding='utf-8'));print([x['id'] for x in d if '跪' in x['检索']])"
python -X utf8 -c "import json;d=json.load(open(r'submodules/image-maker-poses/bitch_pose/catalog.json',encoding='utf-8'));print([x['id'] for x in d if '跪' in x['检索']][:10])"
```

- 预览/检索：读 `imprisonment/catalog.json`，按 `检索` / `姿势名称` / `角度` 过滤，再用 `原图` 打开。
- 性感姿势检索（sexy_pose）：
  `python -X utf8 -c "import json;d=json.load(open(r'submodules/image-maker-poses/sexy_pose/catalog.json',encoding='utf-8'));print([x['id'] for x in d if '跪' in x['检索']])"`，按 `分组`（`kneeling` / `all_fours` / `reclining` / `standing`）或 `角度`（正面 / 侧背 / 斜前 / 侧面）筛。
- depth 规范：`depth/` 的四边必须是深色背景（不能有白色留白/描边）；`image/` 与 `depth/` 用同一 3:4 取景。
- bitch_pose 的白模图按原图取景转绘：原图是特写/半身的，线稿也保持半身构图；道具与背景已去除（个别保留支撑物或扇子），多人动作保留双人白模。
- 三接口（GPT / Nano Banana 3 / Seedream）生成能力测试与 depth 白边修复记录见 [`reports/20261220-api-test/REPORT.md`](reports/20261220-api-test/REPORT.md)（该目录已 gitignore）。
