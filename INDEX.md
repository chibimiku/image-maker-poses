# image-maker-poses — 姿势参考库（总索引）

> **AGENT 读取顺序（必须遵守）**：先读本文件 `INDEX.md` → 选择分类目录 → 读该目录的索引 `catalog.json` → 按条目里的 `原图` / `深度图` 相对路径打开图片。不要先遍历 `image/` 目录再反查。

本库收录用于生图/姿势控制的白模姿势参考图（形式仿 `qwen21-nsfw-pose` 的 `pose_library/gallery_poses`）：每个姿势给出「原图（白模线稿）+ 深度图」以及一条可检索的索引记录。

## 生成通道优先级（2026-12-20 用户指定）

- **优先 Nano Banana 3**（`gemini-nano-banana-3`，4K、3:2）：配 `reports/20261220-api-test/prompts_soft/` 的中性措辞 + `style_ref_standard.png`（标准系白模参考）；实测 3 个主题 3/3 通过。
- **Nano Banana 3 失败 / 被拦截 / 质量不达标时，再用 Seedream 兜底**（`doubao-seedream-5-5-261028`，2304×1536）：实测 `prompts/` 原始措辞 + `style_ref.png` 3/3 一次通过。
- GPT **不作首选**：跪姿主题三次均被 `moderation_blocked` 拦截，且 depth 偏「泥塑 3D 渲染」。
- 生成流程：每个主题一次生成 4 列 × 2 行拼版（上排 4 个线稿姿势 + 下排 4 张对应 depth）→ 用 `split_sheets.py` **内容感知裁切**（按真实面板定位，去掉白边/描边；depth 四边必须是深色背景）→ 上排进 `image/`（900×1200 PNG）、下排进 `depth/`（900×1200 WebP）→ 写 `catalog.json`。详见 `reports/20261220-api-test/REPORT.md`。
- **采用口径**：正式库 `imprisonment/` 只保留 Nano Banana 3 的 12 对；GPT / Seedream 的测试候选在 `废稿/imprisonment/`（已 gitignore，不进仓库）。

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `INDEX.md` | 本索引（所有 agent 必读的入口） |
| `imprisonment/` | 囚禁 / 镣铐束缚姿势参考（英文目录名） |
| `imprisonment/catalog.json` | 该分类的姿势索引（字段仿 `qwen21-nsfw-pose` 的 gallery catalog） |
| `imprisonment/image/` | 白模线稿原图（900×1200 PNG，纯白底黑线） |
| `imprisonment/depth/` | 对应灰度深度图（900×1200 WebP，深灰底白=近） |
| `废稿/` | 未采用候选（GPT 8 对 + Seedream 12 对），本地保留、不进 git |
| `reports/` | 生成实验记录、测试脚本、日志与三接口对比报告（非参考图库本体；已 gitignore） |
| `.gitignore` | 忽略 `reports/`、`废稿/` 与 Python 缓存 |

## 分类索引

| 分类目录 | 分类索引文件 | 内容 | 条目数 |
| --- | --- | --- | --- |
| `imprisonment/` | [`imprisonment/catalog.json`](imprisonment/catalog.json) | 被囚禁、戴镣铐的白模姿势参考（3 个主题 × 4 个姿态，采用 Nano Banana 3） | 12 |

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
| `来源` | 生成接口（正式库当前均为 `Nano Banana 3`；`废稿/` 里为 `GPT` / `Seedream`） |
| `生成日期` | `2026-12-20` |

## 快速用法（示例）

```powershell
python -X utf8 -c "import json;d=json.load(open(r'submodules/image-maker-poses/imprisonment/catalog.json',encoding='utf-8'));print([x['id'] for x in d if '跪' in x['检索']])"
```

- 预览/检索：读 `imprisonment/catalog.json`，按 `检索` / `姿势名称` / `角度` 过滤，再用 `原图` 打开。
- depth 规范：`depth/` 的四边必须是深色背景（不能有白色留白/描边）；`image/` 与 `depth/` 用同一 3:4 取景。
- 三接口（GPT / Nano Banana 3 / Seedream）生成能力测试与 depth 白边修复记录见 [`reports/20261220-api-test/REPORT.md`](reports/20261220-api-test/REPORT.md)（该目录已 gitignore）。
