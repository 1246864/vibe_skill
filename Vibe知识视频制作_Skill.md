---
name: vibe-knowledge-video
description: 把任意知识主题做成"Vibe 知识分享"风格的解说动画短片。用户只给一个主题关键词（如"熵增""幸存者偏差""反向传播""傅里叶变换"），即自动完成知识拆解、脚本分镜、真实可视化计算、逐帧动画，并同时输出 1080p 与 4K 两个质量的 MP4 成片。触发词：Vibe 视频、Vibe 知识、知识动画、知识分享视频、做成动画、讲一下XX并做成视频、科普短片。
allowed-tools: Read, Write, Edit, Bash, WebFetch, WebSearch, present_files
---

# Vibe 知识分享视频生成器

## 0. 契约：输入什么、交付什么

| 项 | 内容 |
|---|---|
| **输入** | 一个知识主题关键词（可选补充：时长、画风、必讲要点）。用户不需要提供脚本、分镜或数据。 |
| **交付** | ① `<主题>_1080p.mp4`（1920×1080）② `<主题>_4K.mp4`（3840×2160）③ `<主题>_制作脚本.md` |
| **核心理念** | 片子不是"拍"出来的，也不是视频生成模型"生成"出来的，而是**编排内容 + 用代码逐帧画**出来的。以代码的精确可控，换取"符号正确、逻辑清晰、可精准修改"。 |

> 本 skill 是自包含的：方法论、美术规范、视觉规范、可复用代码骨架都在下面。接手的 AI 只需按第 2 章 SOP 逐步执行，无需请教用户。

---

## 1. 心法（贯穿全程，不可违背）

1. **画面 = f(t) 纯函数**。整部片子是一个 `seek(t)`：给定任意时刻 t，从头完整画出这一帧。没有时间线对象、没有补间库、没有跨帧状态；随机数按种子取，动画按 t 重算。好处：可乱序跳帧、多进程并行、同一时刻两次渲染逐像素一致。
2. **颜色即语法**。颜色不是装饰，是信息编码——观众看到画面变红就知道"进入回推段"。所有颜色由 t 唯一决定（主色调时间轴 T(t)），镜间插值过渡。
3. **动词必须真的发生**。说"放大"数字就变大，说"往回传"流就逆流，说"拧"旋钮就转动。只画个发光背景 = 配图，不合格。
4. **真实优先**。凡涉及数值 / 曲线 / 演化的画面，数值必须来自一次真实计算，不许编动画数字。见第 5 章。

---

## 2. 完整工作流（SOP，严格按序）

### Step 1 — 知识拆解
- **一句话定位**："看完这条片子，外行能说出：⟨一句话讲清这个主题⟩。"
- **贯穿类比**：选一个外行天然懂、且能承载主题核心机制的生活场景（如"接力报数""厨房做菜""快递分拣"）。它是全片的骨架。
- **概念映射表**：把每个抽象概念列成三列——`抽象概念 | 屏上形象（画得像它本身）| 为什么用它`。
- **避坑**：区分易混概念（如"算梯度"和"改参数"必须分两镜演）；专业术语弱化成白话（导数→"敏感度/变化率"），但概念不能错；**清楚 ≠ 正确**，数字要经得起推敲。

### Step 2 — 主题与配色定调
- 定片名、钩子（提问式）、金句（结论式）、情绪曲线（悬念→好奇→顿悟→释然）。
- 选画风：**夜曲 C**（科学机制类：深色空间 + 连续缩放 + 图形演关系）或 **寓言 B**（心理/行为类：三层视差插画舞台 + 色块角色）。
- 定六色语义编码与主色调时间轴 T(t)（见 3.1、3.2）。

### Step 3 — 术语系统（分级处理，不要每个术语都做镜头）
> 关键：**不是每个术语都配全屏镜**。全屏镜过多会把叙事节奏切碎。先把术语列全，再按重要度分两级，只有少数核心术语升级为全屏镜。

- **术语盘点**：把主题涉及的术语列全（8–15 个），但**只挑 3–5 个升为 A 级核心术语**，其余为 B 级。
- **A 级·核心术语判据**（满足其二即可升级）：① 不懂它全片逻辑就断链；② 观众最容易误解/混淆；③ 有独立视觉隐喻可演。**只有 A 级配全屏术语镜**（见 3.4 形态 A）。
- **B 级·一般术语**：**不占独立镜头**。两种轻处理——(a) **角落角标**：右下角小卡（图标 + 中文 + 英文 + 一行白话），叠在叙事镜里 1.5–2s 后淡出，不切镜；(b) **字幕白话化**：字幕里出现术语时就近用半句白话解释，完全不亮卡。能用一句白话说清的就用 B 级。
- **通用字段**：编号 + 专属图标 + 专属色 + 详解（A 级写 6–8 行，B 级只写一行 `brief`）。A/B 级共用同一套图标和颜色身份，保持"颜色=身份"一致。
- **亮出规则**：无论 A/B，都在其所属那句话**讲完后**才亮出（不打断叙事）；A 级若一段话含多个核心术语 → **组合镜左右并排**。

### Step 4 — 视觉系统
按 3.3 的五层实现：平铺纹理背景、角落巨型空心图标、四边纹理线条 + HUD、全屏术语镜、颜色叙事。全屏术语镜只用于 A 级核心术语；B 级术语用 3.5 的角标形态，不切镜。

### Step 5 — 导演编排 + 分镜表
- 按 5 幕递进：钩子 → 立世界 → 出问题 → 解谜（核心，占近一半时长）→ 收束。
- 输出分镜表，每行字段：`镜号 | 类型 | 时间 | 时长 | 字幕/内容 | 画面/运镜 | 术语处理(A全屏/B角标/无) | 声音提示`。类型用 N（叙事镜）、**TA（核心术语全屏镜，全片仅 3–5 个）**、组合镜；B 级术语不单列镜号，只在所属叙事镜内标角标。
- **以 N 叙事镜为主，只在 A 级核心术语处切 TA 全屏镜**；B 级术语在叙事镜内轻提示，不打断节奏。收束幕金句不再插任何术语镜，让情绪干净落地。
- 总时长：概念段建议 2.5–3.5 分钟；真实可视化计算片尾 25–35 秒。

### Step 6 — 声音设计
- 三轨：**踩点电子乐 BGM**（一个动机贯穿，随 5 幕起伏）+ **精准音效**（卡在转折点）+ **无旁白**（字幕驱动）。
- 关键音效：只在 **A 级核心术语全屏镜**切入那一刻给一声清脆"叮"（组合镜双音，左低右高）——形成"讲完→叮→注解"的强听觉标点；B 级角标用更轻的"嘀"或不配，避免音效过密。
- 混音：BGM −18dB / 音效 −6dB / 术语叮 −9dB。

### Step 7 — 真实可视化计算（本 skill 的灵魂，不可跳过）
- **真跑一次**与主题相关的计算：纯 numpy 手写核心算法（前向/递推/迭代/物理步进等），**不调用任何框架**。
- 固定随机种子，结果可完全复现；导出 `window.DATA = {...}` 到 `data.js` 供逐帧读取。
- 设计 3–4 个连续镜头把计算"演"出来：微观带数值特写 → 中观曲线/趋势 → 宏观高密度演化 → 快镜头收束。
- 自检：数值确实符合预期（如损失下降、能量守恒、概率归一），并在控制台打印。详见第 5 章。

### Step 8 — 动画实现
- 按第 6 章架构写 `film.html`：公共视觉层 + 图标库 + 术语数据 + 通用术语镜 + **角标绘制函数** + N 个叙事镜 + 计算片尾镜 + 时间轴分派。
- 叙事镜里**只在 A 级核心术语处**切全屏术语镜；B 级术语在叙事镜内叠加角标/白话带过。计算片尾镜读取 `data.js` 的真实数值。
- 所有动画由 t 的三角函数或数据插值算出，禁止增量累加。写完后做语法检查。

### Step 9 — 双质量渲染 + 交付
- 用同一套 `film.html`，通过注入缩放因子渲染两个分辨率：1080p（1920×1080）与 4K（3840×2160）。见第 7 章。
- ffmpeg 合成两路视频（含音轨），抽帧终检，写脚本文档，用 present_files 交付三个成品。

---

## 3. 美术规范（Art Direction）

### 3.1 六色语义编码（配色即语法）

| 语义 | 建议 HEX | 用途 |
|---|---|---|
| 深空背景 | `#060912` | 主背景 |
| 前向/正向 | `#4FD1C5` 青 | 正向信号、主流程、神经元 |
| 回推/责任 | `#FB7185` 红 | 反向流、误差、警示 |
| 高亮/损失 | `#FCD34D` 金 | 关键数值、差距条、公式高亮 |
| 主文字 | `#E8EEF7` 雾白 | 字幕、标题 |
| 次级信息 | `#94A3B8` 灰 | 角标、英文、编号 |

> 这套是默认语义，按主题可调整色相，但**"颜色承载语义"这条不变**：同一颜色在全片只表达同一类含义。

### 3.2 主色调时间轴 T(t)
纹理色 = 角落图标色 = 术语镜泛光色，全部由 t 唯一决定，镜间 0.4s 插值。
按叙事阶段铺一条颜色序列（如：青→青绿→金→红→橙→紫→绿），观众看到颜色即知叙事阶段。实现仍是 `seek(t)` 纯函数，不破坏跳帧/并行。

### 3.3 视觉系统五层（缺一不可）

| 层 | 规范 |
|---|---|
| ① 平铺纹理背景 | 底色 `#060912` + 加号/点阵纹理（GAP≈34，疏密适中），单根 alpha≈0.28、lineWidth 1、shadowBlur 3；**纹理色 = 当前主色 T(t)**，带极弱呼吸自发光（`alpha=0.30+0.07·sin(t·1.4)`）。用离屏 canvas 缓存纹理，避免每帧重画。 |
| ② 角落巨型空心图标 | 每镜角落挂一个超大号当前术语图标，只描边不填充、低透明（~0.12）；用 t 驱动缓慢自转 + 上下漂浮（`rotate=-0.05+0.03·sin(t·0.4)`、`dy=8·sin(t·0.5)`）。 |
| ③ 四边纹理线条 + HUD | 内缩 18px 细边框 + 左右侧边刻度线 + 四角直角勾；顶部角标「SCENE xx/NN」与主色标签；底部进度条随 t 推进。**用来填实版面、消除空旷感。** |
| ④ 全屏术语镜 | 见 3.4。**只给 A 级核心术语用**（全片 3–5 个），四周套四边线条；B 级术语用 3.5 角标形态，不切镜。 |
| ⑤ 颜色叙事 | 见 3.2。 |

**排版饱满三要素**（防"太空旷"）：场景 HUD 编号 + 画面内/data 标注（**加粗加亮**）+ 底部进度条；主体图形占比放大到画面 84% 宽；四边线条框定视觉边界。

### 3.4 术语呈现的两种形态（定稿）

**形态 A · 全屏术语镜（只给 A 级核心术语，全片 3–5 个）**
- **升级门槛**：不懂就断链 / 最易误解 / 有独立视觉隐喻，满足其二才用全屏镜；其余一律走形态 B。宁少勿多——全屏镜是"重音"，用多了就没有重音。
- **时机**：叙事镜把整句话讲完 → 切整屏 → 停 2s（组合镜 3s）→ 切回叙事；切入瞬间配"叮"。
- **左侧（视觉焦点）**：半透明空心**大图标做背景**（缓慢自转、不发光）+ 中心叠一个**不透明小图标当主角**（加粗发光 + 呼吸缩放）；两层主次分明。
- **右侧（信息区）**：编号 `NN / 核心数 · TERM CARD` + 大号中文标题（~58px）+ 英文（字间距拉开）+ 一道色条 + **多行详解**。
- **详解**：本页专门阐述该术语，字数给足（6–8 行），定义→机制→在类比里对应什么，讲透为止，不吝啬。
- **组合镜**：一段话含多个核心术语 → 左右并排，各占半屏、各一图标，中间一道分隔线。
- 术语镜内**不出现底部字幕与叙事元素**，画面完全服务于这个概念。

### 3.5 角标形态（B 级术语，不占独立镜头）
- **位置/时机**：话讲完后，在叙事镜画面**右下角**叠一张小卡（专属图标 + 中文 + 英文 + 一行白话 `brief`），停 1.5–2s 淡出，**画面仍是当前叙事镜，不切屏、不留长**。
- **尺寸**：图标约 40–56px、文字约 13–16px，明显小于全屏镜；沿用该术语专属色描边与图标，保持"颜色=身份"。
- **更轻的处理**：只出现一次、非关键的术语，直接在字幕里白话带过（如"每过一层乘一次，叫链式法则"），**连角标都不亮**。
- **判定顺序**：能用一句白话说清 → 字幕带过；需要一眼记住但不需展开 → 角标；必须讲透 → 才升级全屏镜。

### 3.6 图标规范
- 每个图标是简单 Canvas 路径（局部坐标约 −12..12），只描边、可逐帧渲染、不依赖外部素材。
- 放大到 230px 级仍要干净——路径要简洁，避免细碎。
- 一套通用图标库见 6.3，可按主题增补，风格保持一致（圆头描边、几何化）。

---

## 4. 讲解设计三硬规矩

1. **动词必须真的发生**：说放大就变大、说回传就逆流、说拧就转动。
2. **能换词也成立的就是配图**：画面必须只对当前这句字幕成立；把字幕换成任何主题都行的画面 → 删掉。
3. **提问 / 命名 / 结论不硬配图**：钩子、片名、金句用字卡 + 留白；**核心术语**的命名与详解交给全屏术语镜，一般术语用角标/白话带过，不为每个术语都切镜。

---

## 5. 真实可视化计算规范

> 这是本 skill 与"普通动画生成器"的分水岭：**片尾必须真跑一次计算**，所有画面数值来自真实计算，绝不编数字。

### 5.1 计算脚本要求
- 纯 numpy 手写核心算法（递推 / 迭代 / 前向-反向 / 物理步进等），**不调用任何深度学习或仿真框架**。
- 固定 seed，可完全复现；运行后在控制台打印自检（趋势确实符合预期）。
- 导出 `window.DATA = {...}` 到 `data.js`（JSON，`ensure_ascii=False`），`film.html` 用 `<script src="data.js">` 引入。
- 导出的数据要覆盖多个镜头：微观单步（带数值）、趋势曲线、高密度多帧快照、快镜头序列。

### 5.2 数值 → 视觉映射规则（画面 = 真实数据的函数）
- **节点亮度** = 激活值 / 数值幅度（clamp 后映射到 alpha 与 shadowBlur）。
- **连线亮度/粗细** = 权重 / 关联强度绝对值。
- **颜色语义**：正向青、回推红、关键值金；高潮段可做青↔红周期切换表现双向流动。
- **传播波闪动**：波前位置 `wp` 由 t 推出，第 li 层的闪 = `exp(-((li-wp)/w)²)`，到达即短暂增亮，纯 t 函数。
- **快镜头**：迭代数由 t 推出，频率随进度升高，末段整屏轻微过曝。
- **线宽下限**：设全局 `MIN_EDGE_W`（如 1.6），无论权重多弱，连线都有可见宽度——既保留亮度映射语义，又不会细到消失。

### 5.3 片尾四镜模板（按主题裁剪）
| 镜 | 内容 | 数据来源 |
|---|---|---|
| A 微观 | 小规模结构，带真实数值，逐步演算 | 真实单步计算 |
| B 趋势 | 真实曲线，末端标注实测值 | 真实迭代记录 |
| C 宏观 | 高密度节点，去数字，亮度映射 + 传播波闪动 | 多帧真实快照插值 |
| D 快闪 | 快镜头计数飞滚 + 高频跳变 + 收尾过曝 | 长序列真实快照 |

---

## 6. 技术实现规范

### 6.1 seek(t) 纯函数架构
```js
// SHOTS 只列镜头：N 叙事镜 + TA 核心术语全屏镜（仅 3–5 个）+ R 计算片尾。B 级术语不单列镜头。
const SHOTS=[ {a:0,b:4,fn:'n01',c:CYAN}, {a:4,b:6,fn:'ta1',c:CORE[0].color}, /* ... */ ];
const TOTAL=/*总秒数*/;
function seek(u){
  const T=Math.min(1,Math.max(0,u))*TOTAL;
  let s=SHOTS[SHOTS.length-1];
  for(const sh of SHOTS){ if(T>=sh.a && T<sh.b){ s=sh; break; } }
  const lt=Math.max(0,T-s.a), dur=s.b-s.a, code=s.fn;
  if(code[0]==='t') drawTermCard(lt,CORE[parseInt(code.slice(2))-1],dur); // CORE=A级核心术语数组
  else if(code==='combo') drawTermCombo(lt,dur);                          // 核心术语组合镜
  else if(code[0]==='r') drawRealScene(code,lt,dur);                      // 计算片尾
  else NARR[code](lt,dur,s.c);                                            // 叙事镜（B级角标在此镜内画）
  // 镜首 0.12s 淡入
  const fin=Math.min(1,lt/0.12);
  if(fin<1){ctx.save();ctx.globalAlpha=1-fin;ctx.fillStyle=BG;ctx.fillRect(0,0,W,H);ctx.restore();}
}
window.seek=seek; window.TOTAL=TOTAL;
```
> 说明：SHOTS 里只为 A 级核心术语排全屏镜；B 级术语在对应叙事镜函数内部用角标绘制函数（见 6.4）叠加，不进 SHOTS、不占独立镜头。编号直接用术语自带的 `no` 字段，避免组合镜/分级导致的索引错位。

### 6.2 分辨率无关绘制（双质量的关键）
**所有绘制代码只用一套逻辑坐标 W×H（如 1280×720），渲染不同质量时只改缩放因子 `SCALE`**：
```html
<canvas id="c"></canvas>
<script src="data.js"></script>
<script>
const W=1280,H=720;                       // 逻辑坐标，全片绘制都用它
const SCALE=window.SCALE||1;              // 由渲染脚本注入：1080p=1.5, 4K=3
const canvas=document.getElementById('c');
canvas.width=W*SCALE; canvas.height=H*SCALE;
const ctx=canvas.getContext('2d');
ctx.scale(SCALE,SCALE);                   // 一次缩放，之后所有绘制用逻辑坐标
// ...公共视觉层 + 图标库 + 术语数据 + 镜头函数 + seek...
</script>
```
这样同一份 `film.html` 渲染两档质量时，画面构图完全一致，只是像素密度不同。

### 6.3 公共视觉层代码骨架（直接复用或按需改写）
```js
const CYAN='#4FD1C5',RED='#FB7185',GOLD='#FCD34D',MIST='#E8EEF7',GREY='#94A3B8',BG='#060912';
const FONT='"Noto Sans CJK SC",sans-serif';
function smooth(a,b,t){t=Math.max(0,Math.min(1,(t-a)/(b-a)));return t*t*(3-2*t);}
function lerp(a,b,t){return a+(b-a)*t;}
function clamp01(x){return Math.max(0,Math.min(1,x));}
function hexA(hex,a){const h=hex.replace('#',''),n=parseInt(h,16);return `rgba(${(n>>16)&255},${(n>>8)&255},${n&255},${a})`;}
function cycCol(a,b,k){ // 两色插值，返回 #RRGGBB（务必返回 hex，hexA 只认 hex）
  const A=[1,3,5].map(i=>parseInt(a.slice(i,i+2),16)),B=[1,3,5].map(i=>parseInt(b.slice(i,i+2),16));
  return '#'+[0,1,2].map(i=>Math.round(lerp(A[i],B[i],k)).toString(16).padStart(2,'0')).join('');
}
// 纹理缓存（按色缓存离屏 canvas）
const GAP=34, texCache={};
function getTex(color){
  if(texCache[color])return texCache[color];
  const c=document.createElement('canvas');c.width=W;c.height=H;const x=c.getContext('2d');
  x.strokeStyle=hexA(color,0.28);x.lineWidth=1;x.shadowColor=hexA(color,0.65);x.shadowBlur=3;
  for(let gx=GAP/2;gx<W;gx+=GAP)for(let gy=GAP/2;gy<H;gy+=GAP){
    x.beginPath();x.moveTo(gx-4,gy);x.lineTo(gx+4,gy);x.moveTo(gx,gy-4);x.lineTo(gx,gy+4);x.stroke();}
  texCache[color]=c;return c;
}
function drawBG(tint,t,color){
  color=color||CYAN;t=t||0;
  ctx.fillStyle=BG;ctx.fillRect(0,0,W,H);
  ctx.save();ctx.globalAlpha=0.30+0.07*Math.sin(t*1.4);ctx.drawImage(getTex(color),0,0);ctx.restore();
  const g=ctx.createRadialGradient(W/2,H*0.46,40,W/2,H*0.46,W*0.72);
  g.addColorStop(0,tint||'rgba(18,34,52,0.5)');g.addColorStop(1,'rgba(6,9,18,0)');
  ctx.fillStyle=g;ctx.fillRect(0,0,W,H);
}
function drawFrame(color,left,right,prog){ // 四边线条 + 角标 + 进度条
  prog=(prog==null?1:prog);const m=18;ctx.save();
  ctx.strokeStyle=hexA(color,0.20);ctx.lineWidth=1;ctx.strokeRect(m,m,W-2*m,H-2*m);
  ctx.strokeStyle=hexA(color,0.85);ctx.lineWidth=2.4;const L=26;
  [[m,m,1,1],[W-m,m,-1,1],[m,H-m,1,-1],[W-m,H-m,-1,-1]].forEach(([x,y,sx,sy])=>{
    ctx.beginPath();ctx.moveTo(x+sx*L,y);ctx.lineTo(x,y);ctx.lineTo(x,y+sy*L);ctx.stroke();});
  ctx.strokeStyle=hexA(color,0.38);ctx.lineWidth=1;
  for(let y=H*0.32;y<H*0.68;y+=12){ctx.beginPath();ctx.moveTo(m,y);ctx.lineTo(m+7,y);ctx.stroke();ctx.beginPath();ctx.moveTo(W-m,y);ctx.lineTo(W-m-7,y);ctx.stroke();}
  ctx.font=`600 13px ${FONT}`;ctx.textBaseline='middle';
  ctx.fillStyle=color;ctx.textAlign='left';ctx.fillText(left,40,42);
  ctx.fillStyle='rgba(148,163,184,0.8)';ctx.textAlign='right';ctx.fillText(right,W-40,42);
  ctx.fillStyle=hexA(color,0.14);ctx.fillRect(m,H-14,W-2*m,3);
  ctx.fillStyle=color;ctx.shadowColor=hexA(color,0.9);ctx.shadowBlur=10;
  ctx.fillRect(m,H-14,(W-2*m)*clamp01(prog),3);ctx.restore();
}
function subtitle(text,alpha){
  if(alpha<=0)return;ctx.save();ctx.globalAlpha=alpha;
  ctx.font=`500 30px ${FONT}`;ctx.textAlign='center';ctx.textBaseline='middle';
  ctx.fillStyle='rgba(238,243,252,0.95)';ctx.shadowColor='rgba(0,0,0,0.9)';ctx.shadowBlur=8;
  ctx.fillText(text,W/2,H-64);ctx.restore();
}
```

### 6.4 术语数据（A/B 分级）+ 通用术语镜骨架
```js
// CORE = A级核心术语（3–5 个）：全屏镜用，详解给足 6–8 行
// BRIEF = B级一般术语：不切镜，只配图标/颜色 + 一行 brief，用角标或字幕白话带过
const CORE=[
  {no:'01',cn:'核心术语',en:'CORE TERM',color:'#38BDF8',g:G.term1,
   detail:['第一行定义……','第二行机制……','……在类比里对应什么……']},
  // … 共 3–5 个
];
const BRIEF=[
  {no:'B1',cn:'一般术语',en:'TERM',color:'#94A3B8',g:G.term2,
   brief:'一句话白话解释'},
  // …
];

// ---- 形态A：A级核心术语全屏镜（左侧双层图标 + 右侧标题详解）----
function drawTermCard(lt,T,dur){
  const bgA=smooth(0,0.28,lt);
  ctx.save();ctx.globalAlpha=bgA;ctx.fillStyle='#050810';ctx.fillRect(0,0,W,H);
  ctx.globalAlpha=bgA*0.5;ctx.drawImage(getTex(T.color),0,0);ctx.restore();
  const cx=W*0.27,cy=H*0.5,breath=1+0.03*Math.sin(lt*2.2);
  // 背景空心大图标（自转、不发光）
  ctx.save();ctx.globalAlpha=bgA;ctx.translate(cx,cy);ctx.rotate(0.10*lt);
  ctx.scale(10,10);ctx.strokeStyle=hexA(T.color,0.22);ctx.lineWidth=0.11;T.g(T.color,0.11);ctx.restore();
  // 主角小图标（发光、呼吸）
  ctx.save();ctx.globalAlpha=bgA;ctx.translate(cx,cy);ctx.scale(breath,breath);
  ctx.scale(5.4,5.4);ctx.shadowColor=hexA(T.color,0.95);ctx.shadowBlur=24/5.4;
  ctx.strokeStyle=T.color;ctx.lineWidth=3.2/5.4;T.g(T.color,3.2/5.4);ctx.restore();
  // 右侧文字
  ctx.save();ctx.globalAlpha=bgA;const tx=W*0.52;ctx.textAlign='left';ctx.textBaseline='middle';
  ctx.fillStyle=T.color;ctx.font=`600 14px ${FONT}`;ctx.fillText(T.no+' / '+CORE.length+'  ·  TERM CARD',tx,cy-140);
  ctx.fillStyle='#E8EEF7';ctx.font=`700 58px ${FONT}`;ctx.fillText(T.cn,tx,cy-70);
  ctx.fillStyle='rgba(148,163,184,0.9)';ctx.font=`500 17px ${FONT}`;ctx.fillText(T.en.split('').join(' '),tx,cy-20);
  ctx.fillStyle=T.color;ctx.shadowColor=hexA(T.color,0.9);ctx.shadowBlur=12;ctx.fillRect(tx,cy+8,54,3);ctx.shadowBlur=0;
  ctx.fillStyle='rgba(206,216,230,0.96)';ctx.font=`400 19px ${FONT}`;
  T.detail.forEach((ln,i)=>ctx.fillText(ln,tx,cy+50+i*30));ctx.restore();
  drawFrame(T.color,'TERM '+T.no+' / '+CORE.length,T.en+' · '+T.cn,1);
}

// ---- 形态B：B级术语角落角标（不切镜，叠在叙事镜右下，停 1.5–2s 淡出）----
function drawTermTag(lt,T){                    // lt = 该术语在本叙事镜内的局部时间(秒)
  const a=Math.min(1,Math.max(0,lt/0.15))*(1-Math.min(1,Math.max(0,(lt-1.7)/0.3))); // 淡入0.15s→停留→1.7s起淡出
  if(a<=0)return; ctx.save(); ctx.globalAlpha=a;
  const w=300,h=84,x=W-340,y=H-132;
  ctx.fillStyle='rgba(5,8,16,0.92)'; ctx.fillRect(x,y,w,h);
  ctx.strokeStyle=hexA(T.color,0.75); ctx.lineWidth=1.2; ctx.strokeRect(x,y,w,h);
  ctx.save(); ctx.translate(x+34,y+42); ctx.scale(1.8,1.8);
  ctx.strokeStyle=T.color; ctx.lineWidth=1.4; ctx.lineCap='round'; T.g(T.color,1.4); ctx.restore();
  ctx.textAlign='left'; ctx.textBaseline='middle';
  ctx.fillStyle=T.color; ctx.font=`700 18px ${FONT}`; ctx.fillText(T.cn,x+62,y+24);
  ctx.fillStyle='rgba(148,163,184,0.9)'; ctx.font=`500 11px ${FONT}`; ctx.fillText(T.en,x+62,y+44);
  ctx.fillStyle='rgba(206,216,230,0.95)'; ctx.font=`400 13px ${FONT}`; ctx.fillText(T.brief,x+62,y+64);
  ctx.restore();
}
```

### 6.5 计算脚本骨架（按主题替换核心算法）
```python
#!/usr/bin/env python3
"""真实数值生成器 —— 纯 numpy 手写核心算法，不调用框架。导出 window.DATA 供逐帧读取。"""
import numpy as np, json, os
HERE=os.path.dirname(os.path.abspath(__file__))
SEED=20241218
rng=np.random.default_rng(SEED)

# --- 按主题手写：前向 / 递推 / 步进 / 损失 ... ---
def step(state, params, inputs, target):
    ...   # 真实计算，返回新 state 与中间量
    return new_state, mid

# --- 采集：微观单步 + 趋势曲线 + 高密度多帧快照 + 快闪序列 ---
micro, trend, snapshots, flash = {}, [], [], []
state = init_state()
for k in range(N_STEPS):
    state, mid = step(state, params, inputs, target)
    if k % SNAP_EVERY == 0:
        snapshots.append(snapshot(state))     # 节点值 / 连线权重 / 误差
    trend.append(float(metric(state)))        # 真实趋势值

DATA = {"micro":micro, "trend":trend, "snapshots":snapshots, "flash":flash,
        "meta":{"seed":SEED,"note":"pure numpy, no framework"}}

# --- 自检：趋势确实符合预期，否则算错了 ---
assert trend[-1] < trend[0], "趋势未朝预期方向变化，请检查算法"
print(f"自检: {trend[0]:.4f} -> {trend[-1]:.4f}  ✓")

with open(os.path.join(HERE,"data.js"),"w",encoding="utf-8") as f:
    f.write("window.DATA = "); json.dump(DATA,f,ensure_ascii=False,separators=(",",":"))
```

### 6.6 音效骨架（numpy 合成，无需素材）
```python
import numpy as np, wave
SR=44100; DUR=/*总秒数*/; mix=np.zeros(int(SR*DUR))
def tone_at(t0,freq,dur,amp,wave='sine'):
    n=int(SR*dur); i=int(t0*SR); e=min(i+n,len(mix))
    w={'sine':lambda x:np.sin(2*np.pi*x),'tri':lambda x:2/np.pi*np.arcsin(np.sin(2*np.pi*x)),
       'saw':lambda x:2*((x)%1)-1}[wave](np.arange(n)*freq/SR)
    env=np.exp(-np.linspace(0,6,n)); mix[i:e]+=amp*env[:e-i]*w[:e-i]   # 注意 env 也要截取
# BGM：一个动机按幕重复 + 卡点音效 + 术语镜"叮"
for bar in np.arange(0,DUR,2.0):
    for f in [110,165,220]: tone_at(bar,f,1.8,0.03,'tri')
for t0 in TERM_CUE_TIMES: tone_at(t0,880,0.25,0.09)      # 仅A级核心术语全屏镜切入"叮"（3–5个）
out=np.tanh(mix*1.3)
with wave.open('audio.wav','w') as w:
    w.setnchannels(1); w.setsampwidth(2); w.setframerate(SR)
    w.writeframes((out*32767).astype(np.int16).tobytes())
```

---

## 7. 双质量渲染与交付（1080p + 4K）

### 7.1 渲染脚本骨架
```python
import os, subprocess
from playwright.sync_api import sync_playwright
HERE=os.path.dirname(os.path.abspath(__file__))
FPS=24; DURATION=/*总秒数*/; TOTAL=int(DURATION*FPS)
# 名字 -> (缩放, 实际宽, 实际高)
QUALITIES={"1080p":(1.5,1920,1080), "4K":(3.0,3840,2160)}

def render(scale,vw,vh,outdir):
    os.makedirs(outdir,exist_ok=True)
    with sync_playwright() as p:
        b=p.chromium.launch(headless=True,args=["--no-sandbox","--disable-gpu","--allow-file-access-from-files"])
        pg=b.new_page(viewport={"width":vw,"height":vh},device_scale_factor=1)
        pg.add_init_script(f"window.SCALE={scale};")   # 关键：注入缩放，驱动 canvas 像素尺寸
        errs=[]; pg.on("pageerror",lambda e:errs.append(str(e)))
        pg.goto("file://"+os.path.join(HERE,"film.html"))
        pg.evaluate("document.fonts.ready"); pg.wait_for_timeout(500)
        assert pg.evaluate("()=>!!window.seek"),"film.html 必须暴露 window.seek"
        for i in range(TOTAL):
            pg.evaluate("(u)=>window.seek(u)", i/(TOTAL-1))
            pg.screenshot(path=os.path.join(outdir,f"f_{i:05d}.png"))
            if i%400==0: print(f"{outdir}: {i}/{TOTAL}",flush=True)
        b.close()
        if errs: print("页面错误:",errs[:5])

for name,(s,w,h) in QUALITIES.items():
    render(s,w,h,os.path.join(HERE,"frames_"+name))
```

### 7.2 合成脚本骨架
```bash
# 两路分别合成（本环境 H.264 用 libopenh264）
for Q in 1080p 4K; do
  ffmpeg -y -framerate "$FPS" -i "frames_$Q/f_%05d.png" -i audio.wav \
    -c:v libopenh264 -b:v 8M -pix_fmt yuv420p -c:a aac -b:a 160k \
    -shortest -movflags +faststart "/workspace/${TITLE}_${Q}.mp4"
done
```
> 4K 帧量大、耗时长，建议先渲染 1080p 抽帧确认画面无误，再渲染 4K。两档用**同一份 film.html 与同一个 seek(t)**，确保构图一致、只有清晰度不同。

### 7.3 交付清单
1. `<主题>_1080p.mp4`、`<主题>_4K.mp4`（均带音轨）
2. `<主题>_制作脚本.md`（知识拆解 + 分镜表 + 术语表 + 数值自检 + 代码检查记录）
3. 用 present_files 一次性呈现以上成品。

---

## 8. 质量检查清单（交付前必做）

| 项 | 要求 |
|---|---|
| 内嵌 JS 语法 | 抽取 `<script>` 内容跑 `node --check`，通过 |
| 逐镜抽帧 | Playwright 对每个镜头中间时刻截图拼图，肉眼检查：无运行时错误、每镜都有画面 |
| 中文渲染 | Noto CJK 字体，抽帧确认无乱码/方块 |
| 元素裁切/重叠 | 右侧文字用右对齐贴边、曲线末端标注放点左上方，避免溢出 |
| 术语分级 | A 级核心术语 3–5 个配全屏镜，其余 B 级用角标/白话带过——**没有"每个术语都切一镜"的堆砌** |
| 术语镜索引 | 编号用术语自带 `no`；组合镜/分级导致索引错位时不要写死数组下标 |
| 角标可读性 | B 级角标（图标+中文+英文+一句 brief）不遮挡主体、不溢出、1.5–2s 内能读完 |
| seek(t) 纯函数 | 所有动效由 t 三角函数或数据插值算出，无跨帧状态、无增量累加 |
| 数值真实性 | 计算脚本自检输出符合预期，画面数值全部来自 data.js |
| 双质量一致 | 1080p 与 4K 抽同帧对比，构图一致、仅清晰度不同 |

---

## 9. 环境依赖
- **Chromium/Chrome + Playwright**（逐帧截图）
- **ffmpeg**（合成；本环境 H.264 编码器为 `libopenh264`，非 libx264）
- **Python 3 + numpy**（真实计算 + 音效合成）
- **Noto Sans CJK SC** 中文字体（无乱码）

常见坑：`hexA()` 只接受 `#RRGGBB`，颜色插值函数务必返回 hex 而非 `rgb()`，否则解析成 NaN、画面全透明；音效循环里 env 与波形数组要同步截取长度。
