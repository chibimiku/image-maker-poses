# ballet_pose · 芭蕾训练与表演

- 素材来源：X @renqifu（舞颜六色），34 张动作参考图（原帖见各条目 `原帖`）
- 工作区与复核记录：`data/20261225/pose-from-image/renqifu/`（`pose-reviewed.json`、`summary.md`）
- 生成通道：Nano Banana 3（`gemini-nano-banana-3`，2K、3:2、no-fallback）
- 输出：`image/<id>.png`（白模线稿）+ `depth/<id>.webp`（灰度深度图），均 900×1200
- 通过 QA：34/34（depth 白边 0、边缘均值 ≤67、最小留白 ≥20px）

## 分组

| 分组 | 内容 | 对数 |
| --- | --- | ---: |
| `barre` | 把杆训练：扶把侧抬腿、后伸腿、屈膝下沉、屈膝立足尖、前倾后腿抬高、搭腿直立 | 8 |
| `pointe` | 足尖与平衡：足尖侧展、单腿平衡、交叉步、吸腿、侧倾、交叉足尖、点地 | 11 |
| `jump` | 跳跃与腾空：腾空分腿、大跳、前腿高举 | 3 |
| `extension` | 控腿与地面：俯身触足尖、纵叉/横叉、后举腿、后伸腿、台阶旁高举腿 | 7 |
| `duo` | 双人配合：对称展臂、对向扶把、高位托举、落下过程、侧向支撑 | 5 |

## 复核与换帧

- `RQ_P030`（双人高位托举）原 1.0s 帧下方舞者头手被遮挡，改用同视频 0.5s 帧（双手托腰、头部可见）。新帧 `data/20261225/pose-from-image/renqifu/replacements/RQ_P030_t0.5_v2.png`。
- `RQ_P033`（把杆前倾与后腿抬高）原 4.0s 为过渡帧，改用 6.0s 帧并裁去左侧镜中倒影。新帧 `data/20261225/pose-from-image/renqifu/replacements/RQ_P033_t6.0_v2.png`。
- 双人项 `RQ_P023 / RQ_P025 / RQ_P030 / RQ_P031 / RQ_P032` 均用双人模板生成；`RQ_P032` 已排除原图左侧 4 名背景路人。
- 说明：`RQ_P015` 保留了参考图中的数字气球“30”作为道具；`RQ_P014` 把杆在身后且不接触；`RQ_P029` 保留透明伞；`RQ_P005` 为俯视压缩构图。

## 检索

```powershell
python -X utf8 tools/ref_query.py poses "芭蕾 扶把" --category ballet_pose --json
python -X utf8 tools/ref_query.py poses --category ballet_pose --group duo
```
