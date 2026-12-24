# BDSM 姿势参考与选图笔记

[总索引](../INDEX.md) · [本类 87 对](catalog.json)

## 读图时分开判断动作、道具和关系

BDSM 一词涵盖束缚与纪律、支配与臣服、施虐与受虐等不同概念。这里按**画面能看见的动作**编排，限于成年、自愿的角色扮演与美术研究。旧 `imprisonment` 中的虚构囚禁道具只按造型归档，不能据其推断参与者的关系或意愿。概念可参考 [The Biology of BDSM 系统综述](https://pubmed.ncbi.nlm.nih.gov/34876387/)。

- **角色与沟通**。D/s 描述约定的角色关系。跪姿、举手或沉默本身都不能说明同意。构思连续画面时可分别描绘事先商定界限、活动中确认状态或暂停、事后按双方意愿照顾与交流。参见 [NCSF 同意原则](https://ncsfreedom.org/wp-content/uploads/2022/01/Best-Practices-for-Consent-to-Kink.pdf)和[沟通与事后照顾](https://ncsfreedom.org/wp-content/uploads/2015/10/Guidelines_for_community_members_attending_partiesevents.pdf)。
- **手臂与轮廓**。后手是宽泛描述。箱缚看背后两前臂的横向关系，铁炮缚看一肘高一肘低。两肘都向上则查 `Overhead`。画正面时避免从几条横纹臆测后背细节。术语的拼写和指代随流派变化，参见 [Andrea Ropes 词汇表](https://www.andrearopes.com/en/glossary/)。
- **重心与机位**。海老缚的坐姿前屈和逆海老缚的俯卧反弧需要不同骨架。蟹缚的两手分别接近两脚，球缚的手腕交叠在身前。用肩、肘、膝和足的投影区分相似构图。
- **绳纹与道具**。绳纹与肢体姿态可分开检索。观察绳线对人体弧线的分割、交叠和留白，可参考 [Monica Canilao 的作品说明](https://www.monicacanilao.com/shibari?itemId=20la0l6owkjja0ifagd398fhn3207i)。手铐、墙环、立柱等道具优先查 `prison_*`，无器械的站跪动作查 `protocol`。图片仅供构图，不能用于判断绳结、承重和人体安全。

主仓参考库已有三个互补词表。查器具与英文别名用 `datasets/bondage/bdsm_reference.json`，查绳纹与姿态用 `datasets/bondage/rope_props.json`，查礼仪和沟通用 `datasets/themes/bdsm_scenes.json`。均相对 `submodules/image-maker-reference`。

## 新增 15 对的图源和差异

以下白模和深度图由公开图像转绘，沿用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 署名与相同方式共享许可。此说明只适用于本页列出的 15 对及其汇总预览。各条目的 `源ID`、`原帖`、`署名`、`许可` 与 `转绘方式` 可单独查阅。源站含成人内容。

### 绳缚 · 7 对

原图作者 **ClemRutter**，来自 [Wikimedia Commons 矢量图集](https://commons.wikimedia.org/wiki/Category:Rope_bondage_vector_diagrams)。矢量图栅格化后，用 Seedream 转为无脸关节人偶和灰度深度图，统一取景。图中绳线有所简化。

| ID | 原图 | 选图提示 |
| --- | --- | --- |
| `bdsm_arms_P001` | [basic box tie](https://commons.wikimedia.org/wiki/File:Basic_box_tie.svg) | 箱缚背面，原图为上身，转绘补全站姿 |
| `bdsm_arms_P002` | [overhead tie](https://commons.wikimedia.org/wiki/File:Overhead_tie.svg) | 双肘上举，保留腰部以上近景 |
| `bdsm_arms_P003` | [shouldering the rifle tie](https://commons.wikimedia.org/wiki/File:Shouldering_the_rifle_tie.svg) | 铁炮缚，保留背部近景 |
| `bdsm_floor_P001` | [ebi tie](https://commons.wikimedia.org/wiki/File:Ebi_tie.svg) | 坐姿前屈，深度图有地面阴影 |
| `bdsm_floor_P002` | [gyaku ebi tie](https://commons.wikimedia.org/wiki/File:Gyaku_ebi_tie.svg) | 俯卧反弧，两栏脚部轮廓略有偏移 |
| `bdsm_floor_P003` | [crab tie](https://commons.wikimedia.org/wiki/File:Crab_tie.svg) | 蟹缚，双臂沿腿前伸 |
| `bdsm_curl_P002` | [ball tie display](https://commons.wikimedia.org/wiki/File:Ball_tie_display.svg) | 球缚，正面抱膝交腕 |

### 礼仪 · 8 对

[Submissive BDSM poses](https://commons.wikimedia.org/wiki/File:Submissive_BDSM_poses.jpg) 由 **Entrancement.co.uk** 发布，摄影 **Lex Lucas**，模特 **Lauren Louise**。从图表标注关节生成骨架示意图，经 Nano Banana 3 转成白模和深度图。英文名沿用原表，便于溯源。手部与角度有简化，Nadu 版本双手覆膝。

| ID | 原表名称 | 白模动作 |
| --- | --- | --- |
| `bdsm_standing_protocol_P001` | Inspection | 站姿受检｜双手枕后 |
| `bdsm_standing_protocol_P002` | Waitress | 侍立｜交腿托掌 |
| `bdsm_standing_protocol_P003` | Falcon | 鹰式侍立｜双臂高抬折腕 |
| `bdsm_standing_protocol_P004` | Wall | 面墙站姿｜高举交腕 |
| `bdsm_kneeling_protocol_P001` | Egyptian | 跪坐｜交臂抱肩 |
| `bdsm_kneeling_protocol_P002` | Nadu | 跪坐待命｜双手扶膝 |
| `bdsm_kneeling_protocol_P003` | Collar Me | 授圈礼｜双膝跪地手枕脑后 |
| `bdsm_kneeling_protocol_P004` | Table | 桌式｜四点跪撑 |

## 用图

两栏来自同一张拼版。深度由模型估计，适合表现前后关系，不能当作实测距离。主仓用 `python -X utf8 tools/ref_query.py poses "跪姿" --category bdsm_pose --json` 查看同 ID 的两条文件路径。使用旧分类时加 `--category imprisonment` 可只查原始 52 对。


## 第三批参考图转绘

按源图编号检索，例如 `R03-019`。白模与相对深度图均为模型转绘，保留姿态和主要支撑物。原图作者、出处和许可见下表，改编沿用对应许可。

编号 | 动作 | 原图作者与来源 | 许可
---|---|---|---
R03-019 | 侧悬屈膝横伸单腿 | [HaPPa x3](<https://commons.wikimedia.org/wiki/File:Kinbaku_-_Kata_Ashi_Variation.jpg>) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)
R03-021 | 踮脚并足向前折身 | [HaPPa x3](<https://commons.wikimedia.org/wiki/File:Kinbaku_-_Red_head_in_kimono.jpg>) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)
R03-046 | 单膝跪地双臂斜伸 | [JIP](<https://commons.wikimedia.org/wiki/File:BoundCon_2013_custom_photoshoot_2_picture_3.jpg>) | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0)
R03-180 | 悬空折髋双臂上举 | [Hojdalina at English Wikipedia](<https://commons.wikimedia.org/wiki/File:Model-in-suspension.jpg>) | [CC BY-SA 3.0](http://creativecommons.org/licenses/by-sa/3.0/)
R03-425 | 窄笼并足侧立 | [Françoise Maîtresse , photo editing by Alchemica](<https://commons.wikimedia.org/wiki/File:Subject_wearing_a_latex_outfit_and_held_captive_in_a_suspension_cage.jpg>) | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0)
R03-029 | 分足站立双臂斜展 | [Credit to Lukeisback.com (permission statement at en:User:Tabercil/Luke Ford permission )](<https://commons.wikimedia.org/wiki/File:Annie_Cruz,_2007.JPG>) | [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5)
R03-048 | 侧卧屈膝双手后收 | [JIP](<https://commons.wikimedia.org/wiki/File:BoundCon_2013_bondage_challenge_2.jpg>) | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0)
R03-050 | 椅上后仰双膝前伸 | [JIP](<https://commons.wikimedia.org/wiki/File:Bondage_endurance_challenge_at_BoundCon_2013.jpg>) | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0)
R03-059 | 高跪背手回望 | [JIP](<https://commons.wikimedia.org/wiki/File:Bound_and_ball-gagged_woman_at_BoundCon_2015.jpg>) | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0)
R03-066 | 仰卧并膝抬腿 | [JIP](<https://commons.wikimedia.org/wiki/File:BoundCon_2015_escape_challenge_4.jpg>) | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0)
R03-072 | 并足低位交腕 | [Michael Albov](<https://commons.wikimedia.org/wiki/File:JulieAtlasMuzBondage.jpg>) | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0)
R03-162 | 台上分膝跪坐 | [JIP](<https://commons.wikimedia.org/wiki/File:BoundCon_2013_custom_photoshoot_2_picture_1.jpg>) | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0)
R03-223 | 分足斜展双臂 | [Raimond Spekking](<https://commons.wikimedia.org/wiki/File:ColognePride_2010,_Parade-3216.jpg>) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)
R03-233 | 分膝正坐双手扶椅 | [Raimond Spekking](<https://commons.wikimedia.org/wiki/File:Bondage_chair_(3016).jpg>) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)
R03-249 | 叉架屈肘双手扶顶杆 | [Raimond Spekking](<https://commons.wikimedia.org/wiki/File:Andreaskreuz_mit_Model_Monique.jpg>) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)
R03-269 | 并足束膝背手站立 | [JIP](<https://commons.wikimedia.org/wiki/File:Woman_bound_to_a_post_at_BoundCon_2013.jpg>) | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0)
R03-286 | 直腿俯身双臂后伸 | [Raimond Spekking](<https://commons.wikimedia.org/wiki/File:Strappado_bondage_(3711).jpg>) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)
R03-374 | 仰卧并足伸直 | [ConnectAsia](<https://commons.wikimedia.org/wiki/File:Duct_Tape_Mummification.jpg>) | [CC0](http://creativecommons.org/publicdomain/zero/1.0/deed.en)
R03-411 | 分腿偏髋高举横杆 | [Raimond Spekking](<https://commons.wikimedia.org/wiki/File:Spreader_bars_and_tackle_(3063).jpg>) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)
R03-414 | 站者俯身向坐者伸手 | [Michel van de Wiel from Arnhem, Netherlands](<https://commons.wikimedia.org/wiki/File:Redhead_as_dominant_in_BDSM.jpg>) | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0)
