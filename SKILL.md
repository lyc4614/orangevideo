---
name: orangevideo
description: |
  橙子老师视频成片流水线（口播音频 / 文稿 / 图卡 → 横屏成片）。本 skill 是「做视频」类任务的
  唯一入口：做视频、出成片、剪一条片子、改这条片子、根据文稿或 SRT 做口播视频、写分镜、
  配字幕、给图卡做动画、渲染、压片、交付。只有原稿需要自动配音、按口播对齐并制作成片时也用本技能。
  口播可沿用已确认的定制知识讲解男声及轻播客音色。
  承载四条不能破的视觉红线（字幕单行不换行、结尾不带标点、图片是主体解释动画是标点、
  画面不留非必要小字）、字幕引擎、解释层组件（修饰卡片 / 动态数据图表）、渲染编码、响度与交付规矩。
license: MIT
agent_created: true
---

# Orangevideo · 橙子老师视频流水线

这套东西是踩出来的，不是想出来的。**不要相信记忆，开工先读这份文件；
不要相信眼睛，交付前跑脚本。** 每条规矩下面都写着哪条片子在哪一步栽过。

## 〇、四条红线（破了必须重做，不许「下一版再说」）

| # | 红线 | 怎么判违规 | 正确做法 |
|---|---|---|---|
| 1 | **字幕单行，绝不换行** | 一条字幕出现 `\n`，或渲染成两行 | 拆成多条（每条 ≤26 字宽），见 [references/subtitle-engine.md](references/subtitle-engine.md) |
| 2 | **字幕结尾不带标点** | 末尾是 `，。、；：！？` 或 `.` `,` | 去掉。句中的逗号顿号照常保留，否则「编程、机器人、科创」会被读断 |
| 3 | **图片是主体，解释动画是标点** | `full` > 65%（图片轮播）或 < 30%（把用户给的图全糊掉了）；`blur` < 25%（没有解释层）；解释层镜没有 `type`（组件） | `full` 30–65% / `blur` 25–45% / `plain` ≤15%。见 [references/visual-rules.md](references/visual-rules.md) |
| 4 | **画面不留非必要小字** | 出现「注：」「来源：」「以上数据…」这类解释性小字 | 删。只留主信息 + 关键数字 |

> **红线 3 是双边约束，两个方向都算错。**
> 2026-11-11 第一次把方向做反：把用户上传的图卡全糊成深色底，`full` 只剩 8%。用户原话：
> 「大部分还是用我给你上传的图片，适合用解释动画，或者强调句子的时候再给图片背景上模糊……
> 这是为了丰富画面内容，不是让你只这么做。」
> 反方向是 `full` 100%（纯图卡轮播），同样被点名。
> 而且**解释层必须有实体** —— 一块会动的图表或一张结构化卡片，不能只有「深色底 + 三行字」，那等于没讲。
> 实体的形态见 [references/explain-components.md](references/explain-components.md)。
>
> **2026-11-17 起 3D 素材停用**：原来的 73 项素材「都不是很好，不能起到对文本很好的解释作用」，
> 素材库已归档、`assets-3d.md` 已删。解释层一律用修饰卡片 + 动态数据图表，不要再往回报 3D 素材。

红线 4 的两个补充（同属「保持画面纯净」）：
- 章号 `01` 已在大字里，**不要再写 `01 / 05`** —— 重复信息就是脏。
- 标题和卡片内容**不要互相复述**（标题「总分变了 610→630」+ 卡里又是 610/630 = 白占地方）。

**字幕条底默认 `rgba(2,5,9,.40)`**，即黑底 40% 不透明度。用户指定时按该片要求设置。
用底部最亮的镜头复查白字可读性和烤字遮挡。见 [references/subtitle-engine.md](references/subtitle-engine.md)。

## 〇·五、标准配方：新片默认照这个做

下面这套是「稳保公办」「学区择校」两支片子跑出来的，画面和声音用户都认可。
**新片默认套用，不需要重新发明。** 要偏离先说明理由，别默默换一套。

### 画面：图卡是主体，组件是解释

1. **镜底先看用户给的图。** 用户上传了图卡、海报、PPT 导出，就用它们铺满当主体，
   `full` 控制在 30–65%。挑图标准只有一条：**把这一镜的字幕原文抄出来，逐句问「这张图能回答吗」**，
   对不上就换图，别用「颜色差不多」凑。
2. **要解释的时候，同一张图卡模糊成底。** `blur(30px) saturate(1.15) brightness(.58)` + `scale(1.12)`，
   上面压一块会动的组件 —— 深色模糊底让图卡退到背景，主体让给数据。
3. **组件只有八种**，一镜只用一种，按句意选：
   有数量/比例/位次 → `band` `track` `ring` `hbars` `ladder`；
   在对比或拆概念 → `split` `versus` `subj`。
   一块图表的说服力 > 一段解释文字。
4. **颜色跟着信息走**：青蓝突出关键词和标签，暖金突出当前主数字，粉色只标明确的误区或例外。
   百分比条形图共用 0–100% 刻度，`58%` 填 58% 的轨道；人数等数量用同一组基准。
5. **字幕**：单行、句尾不带标点，底部黑底默认 40% 不透明度；启用**双色重点高亮** —— 数字自动染暖金 `#FFD88A`（亦可由 `cues[].num` 显式补充），核心重点词通过 `cues[].hl` 染主题青 `#7FE3F5`（每条 0–1 处短词，克制点睛，不涂满整句）。
6. **什么都不用画的时候用 `plain`** 纯大字，一句话砸出来（居中，不是左对齐）。
7. 手边没有能对上这句话的图卡时，**用组件把这句话讲清楚** —— 组件是 HTML 元素，
   和字幕天然对齐，也不用额外找图。配比按内容走，不必为了凑满 `full` 去硬找一张图。

有参考片时先按时间点记录数据层级、对比关系和镜头交接，再按原稿选图形。
反馈发生在一张卡片上时，同时检查全片同类组件。可复用的样式改动同步维护模板和
[references/style-spec.md](references/style-spec.md)。

**样板工程**：`视频制作/稳保公办/`、`视频制作/学区择校/` —— 新片直接拷它们的 `index.html` 改内容。

### 声音：音色以「像真人」为准

用户偏好云端的配音，听感比本地合成更接近真人。本地 F5-TTS / Qwen3 作为离线或临时出稿的备选。

- 不管哪套引擎，后期都走轻播客那一链：A 版柔化 → C 版 EQ/压缩 → 常数增益响度
- 交付前 `mkloudnorm.py --check` 过一遍「开头不小声」
- 停顿、复读、数字读法这三条与引擎无关，照
  [references/audio-tts.md](references/audio-tts.md) 第四章查

> 选定哪一套，就在 `audio-tts.md` 里记下服务商、音色 ID 和参数 —— 只写在对话里等于没记。

### 通路：三件套 + 两个脚本

`index.html`（样式和组件）+ `shots.js`（分镜）+ `data/cues.json`（字幕时间轴），
由 `scripts/render.cjs` 逐帧渲出。

`check_spec.py` 从 `shots.js` 读配比，`check_cap_render.cjs` 从 `index.html` 的 DOM 量字幕宽 ——
两个检查都挂在这套结构上，沿用它就能直接体检。

交付前三件套必跑：

```bash
python scripts/check_spec.py data/cues.json --shots shots.js     # 配比 / 红线
node   scripts/check_cap_render.cjs index.html                   # 字幕单行 + 条宽
TIMES=… node scripts/still.cjs                                   # 8–10 张静帧人眼过
```

缺一件不算交付。**「我算过了」不算，贴出脚本输出才算。**
静帧那关专门抓机器查不出来的事：卡片悬在半空、文字溢出卡边、组件和字幕打架。

## 一、起片 SOP（按顺序做，别跳）

**只有原稿就起片。** 输入是 `.docx` 时先用 `scripts/docx_to_script.py` 提正文
（按句分段，一段一句给 TTS 换气），再照着
[纯文稿到成片](references/text-to-video.md) 的第一节把书面稿改成朗读稿 ——
数字、百分比、箭头、英文缩写、括号都要换成念得出来的写法。然后依次完成配音、实际语音对齐、
语义分镜、渲染、混流和验收。升学与知识讲解默认使用本机已确认的轻播客知识讲解男声，显式指定的音色或录音优先。
分镜和动画以成品口播的时间标记为准。没有图卡时用解释层组件（卡片 / 图表 / 纯大字）
把这句话讲清楚 —— 组件和字幕天然对齐，比另找一张图更稳。见「〇·五 画面配方」。

已有录音和 SRT 时，从下方现有工程入口开始。只有录音时，先用
`align_narration.py` 对齐原稿。纯文稿入口生成的字幕已按实际音频对齐，可直接进入分镜。

```bash
# ① 字幕：SRT 时间轴 + 原稿标点 双源合并 → 单行、无句尾标点
python scripts/build_cues.py --srt audio/source.srt --docx 原稿.docx \
    --out-json data/cues.json --out-srt 字幕.srt --maxline 18
python scripts/check_spec.py data/cues.json --fix data/cues.json   # 兜底再洗一遍

# ② 判断这一镜要不要解释层：有数量/比例/位次 → 图表；在对比或拆概念 → 卡片
#    图卡底部有烤字 → 该镜加 fit:true（见 explain-components.md 末章）

# ③ 分镜表：先数模式配比，再写内容
#    full 30–65% / blur 25–45% / plain ≤15%，单镜 ≤ 11s
#    一镜一图的写法在这一步就会变成图片轮播

# ④ 引擎：复用成熟工程；新工程可用 prepare_video.py 载入随包模板

# ⑤ 静帧验收：先出 8–10 张静帧人眼过一遍，再开全片
TIMES=48.5,80.5,119 node scripts/still.cjs

# ⑥ 全片渲染 + 编码
PUPPETEER_NM="<含 puppeteer-core 的 node_modules>" \
  FRAME_DIR=frames_v3 OUT=out_v3.mp4 node scripts/render.cjs

# ⑦ 常数增益混流（不要 dynamic loudnorm）+ 体检
python scripts/mkloudnorm.py --in audio/pp.wav --video out_v3.mp4 --out 成片.mp4
python scripts/mkloudnorm.py --check 成片.mp4    # 开头 0–3s vs 全片中位，低 1dB 就报警
```

## 二、解释层的取用（红线 3 的落地）

**3D 素材库已停用**（见上文）。解释层只剩两条路：

1. **用户已有的图卡** —— 当 `full` 用，但只能占少数。烤字图卡推镜**不超过 1.12**，否则切字；
   图卡底部自带文字就上 `fit:true`（缩到 940 高 + 左右 mask + `.fitfade` 溶底边），别让字幕条切在字腰上。
2. **修饰过的卡片 / 动态数据图表** —— 所有需要强调、解释、对比、拆数的镜头，全部走这里。
   成熟工程的 `build{}` 里已备好 8 种，直接填字段：

   | `type` | 用在什么句子 | 长什么样 |
   |---|---|---|
   | `band` | 「占前 25%–50%」这类**占比区段** | 横向分档条，目标档高亮 |
   | `track` | 「从 X 到 Y 之间」这类**区间** | 轨道 + 起止刻度 + 区间填充 |
   | `ring` | 「只有 20%」「不到三成」这类**单值占比** | 环形进度 + 右侧条目 |
   | `hbars` | 「甲 90%、乙 70%」这类**多项对比** | 横向条形，逐条生长 |
   | `ladder` | 「依次 +10% / +20% / +30%」这类**递进台阶** | 阶梯柱，从矮到高 |
   | `split` | 「头部够不到、尾部跌出去」这类**两头分流** | 上下夹击，中间一个节点 |
   | `versus` | 「A 校 vs B 校差 6 分」这类**两方对峙** | 左右卡 + 中间差值 |
   | `subj` | 「语数英物化」这类**科目/并列项** | 胶囊行，弱项压暗 |

   全部字段、坐标、踩坑见 [references/explain-components.md](references/explain-components.md)。

判断标准只有一条：**这个画面有没有真的把这句话讲清楚。**
讲不清楚的解释层，再花哨也不要用。**能被任何一段文稿复用的组件，就是没解释力。**

一镜只用一种主组件。文字组在内容区留足上下边距，数据条和标尺要能在缩小后读清。
8 个解释镜至少用到 5 种形态，别全片 `hbars`；组件里的数字必须来自原稿。
**纯字镜头（无组件、无 `type`）≤ 20%。**

## 三、脚本速查

| 脚本 | 用途 | 关键参数 |
|---|---|---|
| `scripts/docx_to_script.py` | **Word / Markdown → 朗读稿 txt**（按句分段） | `原稿.docx --out 原稿.txt` |
| `scripts/build_cues.py` | SRT + 原稿 → 单行字幕 | `--srt --docx/--txt --out-json --maxline` |
| `scripts/check_spec.py` | **字幕数据层 + 分镜配比**体检 | `--shots shots.js`；`--fix out.json` 可改写；`--viz` 无图卡工程 |
| `scripts/check_cap_render.cjs` | **字幕渲染层**体检（抓浏览器折行） | `<index.html>` |
| `scripts/still.cjs` | 按时间点出静帧验收 | `TIMES=48.5,80.5` |
| `scripts/render.cjs` | 逐帧渲染 + 编码 | `FRAME_DIR` `OUT` `START` `END` `NOENC` |
| `scripts/mkloudnorm.py` | **常数增益 + 限幅**混流/体检（默认 flat，不用 dynamic） | `--in --out --video --measure --check` |
| `scripts/qwen3_podcast.py` | 本地定制男声与轻播客后期 | `--text` 或 `--input-wav`，`--out` |
| `scripts/align_narration.py` | 最终口播和原稿对齐，导出 SRT 和词级 JSON | `--audio --text --model --out-json --out-srt` |
| `scripts/prepare_video.py` | 根据真实字幕起点编排镜头并创建渲染工程 | `--timeline --plan --project` |
| `scripts/mkcut4.cjs` | 品红底泛洪抠图 | `<源图> <名字> [裁底部px] [pad] [容差]` |

`check_spec.py` 判定口径：`full` 30–65%、`blur` 25–45%、`plain` ≤15%、
解释层没有 `type`（组件）直接报错、单镜 > 11s 提示、字幕超 26 字宽 / 含换行 / 句尾带标点报错。

**没有用户图卡、全是数据图形的工程加 `--viz`**：镜头用 `type` 而不是 `mode`，判据换成
「纯字镜头（`quote`/`none`）≤ 20%」，同时校验 `seg` 标记数与 `type` 数是否对得上。

```bash
python scripts/check_spec.py data/cues.json --shots shots.js --viz
```

不加 `--viz` 时这类工程解析不到 `mode`，只会给一条提示、然后照样打印「通过」——
等于分镜部分根本没体检。**只查了字幕就交付，红线 3 是漏的。**

拆段时数字不会被切开：`78.22 万` 不会断成 `78.` / `22万`，空格处也不会把数字和单位拆开。

## 四、交付前 checklist（缺一项都不算完成）

- [ ] `check_spec.py --shots shots.js` 零红线违规
- [ ] `check_cap_render.cjs` 全部单行，且字幕条宽度 > 1500px（< 1500 说明可用宽被砍半）
- [ ] **每一镜**都抽帧看过（不是抽查）
- [ ] 播放含声音的关键切镜短样，核对句末尾音、字幕退出和新画面入场；延续同一画面时确认没有运镜重置
- [ ] 百分比图表的长度和标注一致，易读的标签和数值放在同一组；改过的同类卡片逐镜复查
- [ ] 字幕没盖住画面里烤死的文字
- [ ] 每个解释层镜的组件对得上这句话（把该镜字幕抄出来，逐句问「这块图能回答吗」）
- [ ] 8 个以上解释镜至少用到 5 种组件形态，没有全片一个样
- [ ] 响度 `-16.7±0.6 LUFS` / `≤ -1.0 dBTP`（`mkloudnorm.py` 常数增益，不是 dynamic loudnorm）
- [ ] `mkloudnorm.py --check` 通过：开头 0–3 秒不比全片中位低 1 dB 以上
- [ ] 音频是**双声道**，不是单声道
- [ ] 0 黑帧 / 0 长静音
- [ ] 编码显式转 TV range（`in_range=full:out_range=tv`）
- [ ] 口播跑过复读检测（用户对这条最敏感）
- [ ] 成片只在 `~/Desktop/视频成品/<片名>/` 一处，桌面根目录无 mp4
- [ ] 旧版进 `_归档_旧版本/`，没删

## 五、参考文件

| 文件 | 什么时候读 |
|---|---|
| [references/subtitle-engine.md](references/subtitle-engine.md) | 改字幕、字幕折行、SRT 断句、字宽度量、960 陷阱 |
| [references/style-spec.md](references/style-spec.md) | **卡片形状/高度、字号阶梯、入场时序、八种组件的动效差异 —— 改样式先读这一页** |
| [references/visual-rules.md](references/visual-rules.md) | 定分镜、调配比、`full`/`blur`/`plain` 参数、版面固定值、`fit` 烤字保护 |
| [references/explain-components.md](references/explain-components.md) | **选哪种组件、字段怎么填、卡片怎么修饰、组件版式踩坑** |
| [references/audio-tts.md](references/audio-tts.md) | 口播、音色、数字读法、复读检测、响度 |
| [references/text-to-video.md](references/text-to-video.md) | 只给原稿，自动配音、词级对齐、分镜、渲染与交付 |
| [references/render-pipeline.md](references/render-pipeline.md) | 渲染、编码、体检、交付归档、工程目录 |

## 六、反例存档（2026-11-10 `keji2027`，用户点名批评）

| 违规 | 表现 |
|---|---|
| 红线 1 | 63 条里 6 条渲染成两行。数据层其实全是单行 —— CSS 把字幕条砍到 960 宽（`left:50%` 没配 `right`） |
| 红线 2 | 每条字幕都以 `，` `。` 结尾（63 条里 61 条） |
| 红线 3 | 15 张图卡一路推镜轮播，`full` 100%，全片没有一条解释层 |
| 红线 4 | 图卡上的次要标签、小字全部保留 |

一条命令体检出 66 条红线违规 / 6 条渲染层折行。**素材是对的，做法是错的。**

返工时又错到另一头：25 镜里 20 镜做成「模糊底 + 几行字」，`full` 只剩 8%，
用户上传的图卡全被糊掉，当天就被拍回来。
最终版 `keji2027b/` 落在 full 56% / 解释 32% / plain 12%，两个方向都不碰边。

**一句话：图片是主体，解释动画是标点。**
全程只有逗号（全是解释层）和全程没有标点（全是图片）一样糟。

## 七、参考工程

| 抄什么 | 看哪里 |
|---|---|
| **配比范本**（可直接当模板起新片） | `examples/keji2027b/`（25 镜，142s，full 56 / 解释 32 / plain 12） |
| 镜头结构（配比、模糊底、多镜长片） | `examples/xingaozhong/`（87 镜） |
| 分镜骨架（`build_shots.py` + 双图层） | `examples/qiangfen2027/` |
| 技术方法论（渲染提速、几何体检、踩坑清单） | 技能 `html-timeline-video`（3323 行，先读「何时用 / 不用」） |

> ⚠ `xingaozhong` 的字幕是旧版做法：保证单行，但**保留了句尾标点**（`splitSegs` 只清段首）。
> 抄它的镜头，别抄它的标点。
>
> ⚠ `keji2027b` 的 `hero` 版式（3D 素材 + 舞台光）和 `xingaozhong` 的 `stage`/`shelf`
> **2026-11-17 起停用**，别再当模板抄。它们现在只剩「配比」这一个参考价值，
> 解释层一律按 [references/explain-components.md](references/explain-components.md) 重做。

### 本地资产（不在本仓库内）

下面这些是本项目配套的私有资产，**没有随仓库发布**，仓库里的路径只是命名示意：

| 路径 | 内容 | 拿不到怎么办 |
|---|---|---|
| `examples/<工程名>/` | 完整工程（`index.html` + `shots.js` + 素材），含真实片子的图卡 | 照 `references/visual-rules.md` 自己搭；解释层组件的 DOM 和 CSS 在 `references/explain-components.md` 里写全了 |
| `tools/tts/` | 音色标准 `voice_standard.json`、数字读法 `zh_num.py`、复读检测 `detect_repeat.py` | 接你自己的 TTS；复读检测的判据在 `references/audio-tts.md` 里写全了，照着重写不到 100 行 |

脚本本身**不依赖**这些资产：`check_spec.py` / `check_cap_render.cjs` / `still.cjs` / `render.cjs` /
`build_cues.py` / `mkloudnorm.py` 都只吃你给的文件和参数。
