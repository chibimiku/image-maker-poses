# ballet_pose · 芭蕾训练与表演

- 素材来源：X @renqifu（舞颜六色），34 张动作参考图；X @azerarara（あぜら），7 张补充参考图；公开授权芭蕾参考包（Openverse/Wikimedia Commons，CC）79 张转换候选，采用 73 对（BP_P...，原帖见各条目 `原帖`）
- 工作区与复核记录：`data/20261225/pose-from-image/renqifu/`（`pose-reviewed.json`、`summary.md`）；`data/20261226/pose-from-image/azerarara-missing/`（`jobs.json`、`split/`、`review-source-split-depth.jpg`）；`data/20261226/pose-from-image/ballet-pack/`（`jobs.json`、`meta.json`、`review/`、`rejected.json`、`skipped.json`）
- 生成通道：Nano Banana 3（`gemini-nano-banana-3`，2K、3:2）为主；BP 批 73 对中 72 对 Nano Banana 3、1 对（`BP_P014`）Seedream 兜底；其余 41 对为 Nano Banana 3
- 输出：`image/<id>.png`（白模线稿）+ `depth/<id>.webp`（灰度深度图），均 900×1200
- 通过 QA：114/114（含 BP 73/73：depth 外圈近白占比 ≤0.18%、边缘均值 ≤113.7、最小留白 ≥7px）

## 分组

| 分组 | 内容 | 对数 |
| --- | --- | ---: |
| `barre` | 把杆训练：扶把侧抬腿、后伸腿、屈膝下沉、屈膝立足尖、前倾后腿抬高、搭腿直立 | 8 |
| `pointe` | 足尖与平衡：足尖侧展、单腿平衡、交叉步、吸腿、侧倾、交叉足尖、点地、足尖抱胸、交叉并腿双臂侧下 | 13 |
| `jump` | 跳跃与腾空：腾空分腿、大跳、前腿高举 | 3 |
| `extension` | 控腿与地面：俯身触足尖、纵叉/横叉、后举腿、后伸腿、台阶旁高举腿、斜坐高抬腿、坐地体前屈 | 9 |
| `pack` | 公开授权芭蕾参考包·单人（BP，含 1 张由 duo 改判单人） | 57 |
| `duo` | 双人配合：对称展臂、对向扶把、高位托举、落下过程、侧向支撑、对称举腿展臂、双人并立、堂吉诃德对照；含 BP 双人 16 对 | 24 |

## 2026-12-26 azerarara 补充

对照原 34 对按动作类型查重后，仅转换此前未覆盖的 7 个姿势（单人均用单主体模板，双人均用双人模板）：

| ID | 分组 | 姿势 | 源图 |
| --- | --- | --- | --- |
| `AZ_P001` | pointe | 足尖交叉并腿双臂侧下 | `azerarara/pose/2123381507196956769_0.jpg` |
| `AZ_P002` | pointe | 足尖站立双臂抱胸 | `azerarara/pose/2051277949836624174_0.jpg` |
| `AZ_P003` | extension | 斜坐高抬腿单手撑地 | `azerarara/pose/2121564347789090989_0.jpg` |
| `AZ_P004` | extension | 坐地体前屈触脚 | `azerarara/pose/1757737114291306993_0.jpg` |
| `AZ_P005` | duo | 双人对称举腿展臂 | `azerarara/pose/1789268467700670570_1.jpg` |
| `AZ_P006` | duo | 双人并立黑练功服 | `azerarara/pose/1760286146402439360_0.jpg` |
| `AZ_P007` | duo | 堂吉诃德双人对照站姿 | `azerarara/pose/1758823465216540907_0.jpg` |

## 2026-12-26 公开授权芭蕾参考包补充（BP）

- 来源包：`C:\Users\1\.dsh\skills\qwen21-nsfw-pose\pose_library\ballet_reference\pose_pack`（131 张；Openverse 102 + Wikimedia Commons 29；CC BY/BY-SA/CC0/PD）。每条 `说明` 保留作者、许可与原题，`原帖` 为落地页；完整元数据见原包 `catalog.json`。
- 查重：与既有 `ballet_pose` 41 对的源图（RQ/AZ）及 `clothes/datasets/ballet` 全部媒体做 SHA-256 + dHash + 来源 URL 比对：0 完全重复；最近 dHash 6（`ballet_pose_068` 对 `RQ_P019`）目检为不同动作。
- 取舍：131 张中 52 张未采用（多人/课堂/特写/未成年人/非舞蹈，名单 `data/20261226/pose-from-image/ballet-pack/skipped.json`）；79 张单/双人进入转换（62 单人 + 17 双人），其中 6 张复核不通过（`BP_P025` 局部特写、`BP_P048` 双人误按单人、`BP_P064` 两人签到、`BP_P096` 原图为水母、`BP_P103` 谢幕花束遮挡、`BP_P107` 原图为狗，理由见 `rejected.json`），**实际入库 73 对**（单人 57、双人 16）。
- 编号：沿用原包 `pack_index`（`BP_P001`–`BP_P124`，跳过未采用编号，不重排）；源图本地路径 `submodules/image-maker-reference/media/ballet/ballet-pack/images/`（明文，gitignore）。
- 转换参数：Nano Banana 3 2K 3:2 双栏拼版；单人用 `sheet_prompt.md`，双人用 `sheet_prompt_duo.md`；`BP_P014` 被 Nano 拦截后按优先级走 Seedream 兜底。73/73 通过 QA。

## 复核与换帧

- `RQ_P030`（双人高位托举）原 1.0s 帧下方舞者头手被遮挡，改用同视频 0.5s 帧（双手托腰、头部可见）。新帧 `data/20261225/pose-from-image/renqifu/replacements/RQ_P030_t0.5_v2.png`。
- `RQ_P033`（把杆前倾与后腿抬高）原 4.0s 为过渡帧，改用 6.0s 帧并裁去左侧镜中倒影。新帧 `data/20261225/pose-from-image/renqifu/replacements/RQ_P033_t6.0_v2.png`。
- 双人项 `RQ_P023 / RQ_P025 / RQ_P030 / RQ_P031 / RQ_P032` 均用双人模板生成；`RQ_P032` 已排除原图左侧 4 名背景路人。
- 说明：`RQ_P015` 保留了参考图中的数字气球“30”作为道具；`RQ_P014` 把杆在身后且不接触；`RQ_P029` 保留透明伞；`RQ_P005` 为俯视压缩构图。

## 检索

```powershell
python -X utf8 tools/ref_query.py poses "芭蕾 扶把" --category ballet_pose --json
python -X utf8 tools/ref_query.py poses --category ballet_pose --group duo
python -X utf8 tools/ref_query.py poses --category ballet_pose --group pack
```
