# 技术架构 · Gojo Satoru · Cursed Techniques（SAT0RU）

单文件 Three.js 应用（`index.html`，约 6200 行）+ MediaPipe Hands 手部识别。
本文覆盖：数据流、识别管线、苍/赫状态机、茈投射模式（双语音）、無量空処（含长时间版）、本地语音与音频库、摄像头切换与拍摄、环境尘埃、渲染性能、中英双语、加载与缓存、参数速查、已知限制。
改代码前先看 §去哪改，别凭感觉动阈值。

## 1. 数据流总览

```
摄像头 640×480 (自有 getUserMedia + 串行 rAF 拉流, onFrame ~30fps)
 └→ MediaPipe Hands (legacy Solutions, maxNumHands=2, complexity=1, minDet=0.7)
     └→ multiHandLandmarks（每手 21 点，归一化坐标）
         ├→ handShape(lm)          21 点 → 几何特征（伸指/张开/捏合/拇指外张…）
         ├→ computeHandScores()    每手 → 各技法 0/1 分
         ├→ computeFrameScores()   双手 → 组合技法 + 五条悟模式互斥/桥接/冷却
         ├→ smoothScores()         每技法 EMA α=0.20
         ├→ pickGestureFromScores() 进入 0.75 / 保持 0.50 / 切换领先 0.12 或持续 300ms
         └→ updateState(tech)      设定目标形状/配色/顶部状态名/bloom 强度
              └→ animate() 每帧：主粒子场 20k lerp、光球 4k、尘埃 1.2k、爆炸、震动
                   └→ EffectComposer(RenderPass → UnrealBloomPass) → #three-canvas
```

`#three-canvas` 用 `mix-blend-mode: screen` 叠在镜像摄像头画面（`.input_video`，CSS `scaleX(-1)`）上，
所以粒子像直接长在房间里。MediaPipe 骨架 `#output_canvas` 同样镜像，只在 D 调试模式可见。

## 2. 模式与 URL 参数

| 参数 | 作用 |
|---|---|
| 无 | `MODE` 固定 `'gojo'`：只保留本作的苍 / 赫 / 無量空処（+ 茈按钮模式、flick 尾巴） |
| `?tech=<id>` | 锁定单技法演出、跳过识别（录制素材用）。可用 id：`neutral void purple red blue flick` |
| `?logictest=1` | 加载无摄像头回归驱动（仅 `logic-test.html` 有） |
| `?logictest=1&end=charge\|blue\|red\|redcast\|redburn\|purplecharge\|purpleburst\|void\|voidform\|voidring\|voidclear\|voidlong` | 视觉演示：构筑态 / 释放蓝场 / 赫红场 / 赫激发射出（可加 `&age=<ms>` 冻结相位，默认 170）/ 赫释放缩没（同 `&age=`，默认 200）/ 茈蓄势 / 茈爆炸 / 無量空処 / 开场成型中 / 换环中 / 黑幕淡出后（只剩环）/ 长版换环中（`&noui=1` 隐藏侧栏） |

按键：`D` 调试面板、`H` 指南分区、`V` 语音、`L` 长时间无量空处、`N` 回识别模式（音乐 / 按键表 / 纯净模式 / 技法轮换 / 独立开场页已删）。
`N` 手动预览不触发冷却；冷却只在真实手势触发的 `commitTransition()` 里起算。

## 3. 识别管线

### 3.1 坐标映射 `handPointToWorld(nx, ny)`

MediaPipe 归一化坐标 → three.js 世界坐标（z=0 平面）。舞台几何由拍摄栏「画面比例」决定，
`cameraStageBox()` 算元素盒、`cameraContentRect()` 算屏幕上真正的画面矩形，映射与拍照共用：

- 三种模式：`auto`（默认）整窗 `contain`（完整、留黑边）；`fill` 整窗 `cover`（放大填满、裁掉溢出）；
  固定比例（`4:3/3:2/16:9/1:1/9:16`）在窗口里居中取最大的该比例框，框内 `cover` 裁切填满（相机 App 的取景比例语义）；粒子层用 `clip-path` 裁到取景框，领域全屏动画期间例外。
- 元素盒经 CSS 变量 `--cam-box-x/y/w/h`、`--cam-fit` 交给 `.input_video` 与 `#output_canvas`；
  骨架 canvas 的缓冲尺寸始终等于视频原始尺寸，两层缩放因此完全一致。
- 画面矩形：`scale = cover ? max(盒宽/视频宽, 盒高/视频高) : min(...)`，矩形在盒内居中
  （cover 时可溢出视口，画面外的点映射到屏幕外）；归一化点经
  `u = (rect.x + nx*rect.w)/窗口宽`、`v = (rect.y + ny*rect.h)/窗口高` 再换算，
  手在画面里出现在哪、骨架/锚点/粒子就在哪。
- 画面镜像：world 的 x 用 `(1 - 2*u)`，让粒子和用户看到的镜像手一致。
- `halfH = tan(fov/2) * camera.z`（fov 75°，z=55）≈ **42.2 世界单位**；`halfW = halfH * aspect`。
- 拍照 `composeCaptureCanvas()` 用同一个 `cameraContentRect()`（按输出画布比例缩放），粒子层按
  取景框裁切；照片与屏幕所见一致：比例模式下照片保留居中取景框与外侧底色，`fill` 下就是裁切后的满屏画面。
- 尺度经验值：约 **1 世界单位 ≈ 1.1cm**（以手掌尺寸标定，非精确）。

### 3.2 `handShape(lm)` 几何特征

| 字段 | 定义 | 用途 |
|---|---|---|
| `indexUp/middleUp/ringUp/pinkyUp/thumbUp` | 指尖 y < PIP y | 单指/枪形/组合判定 |
| `fourUp/fourDown` | 四指全伸/全收 | 张开/握拳类技法 |
| `pinchScore` | 拇指-食指距离 < 0.04 | 虚式「茈」 |
| `fingerGap` | 食指-中指指尖距离 | 四指并拢 vs 张开；枪形 < 0.065；無量空処 < 0.075 |
| `thumbOut` | 拇指尖离手腕 > 0.25 | 平掌+拇指技法 |
| `thumbGapRatio` | 拇指尖→食指 MCP 距离 ÷ 掌长（腕→中指 MCP） | **枪形/赫** > 0.75（拇指外张）；**無量空処** < 0.75（拇指内扣）；茈的拇指外弹也看这个值的跳变 |
| `handAngle` | 腕→中指 MCP 的倾角 | 备用 |
| `isOpen` / `isFist` | 四指指尖-腕距离 > PIP×1.12 / < ×0.92 | 仓的持掌判定（不依赖手掌朝向；握拳/收手会打断计时） |
| `straightFinger(tip)` | 四指链条伸展比 ≥0.90 且 PIP/DIP 关节 cos < -0.75（≈ 弯曲 <41°） | `isOpen` 现在要求四指**真的伸直**：弯着手指（哪怕指尖离腕很远）不算张开，不会再误武装苍 |

### 3.3 `computeHandScores()` → `computeFrameScores()`

- 每手 0/1 分表；捏合（pinch）会 0.45× 抑制相关姿态（保「茈」可靠）。
- 五条悟模式（`MODE==='gojo'`，`computeFrameScores` 内）：
  - **赫**：`indexUp=1 且中/无名/小指全收`，**或枪形** `indexUp+middleUp=1、ring/pinky=0、fingerGap<0.065、thumbGapRatio>0.75`。
    任一手满足即 `frameScores.red=1`，并记 `redFormSeen=true`。
  - **無量空処**：`indexUp+middleUp=1、ring/pinky=0、fingerGap<0.075、thumbGapRatio<0.75`。
    与赫枪形是同一对伸出的手指，靠拇指外张/内扣区分（见 §7）；任一手满足即 `frameScores.void=1`。
  - **苍**：`updateBlueSequences()` 持掌状态机（见 §4.1），完成后 `armBlueCharge()`。手别 key 用 handedness，
    标签翻转按 0.30 邻域重捕获（清速度历史与腕旋基准）。
  - **互斥**：`gojoLocked`（释放锁）或 `techCoolingDown` 或 `redFormSeen` 或已处于 red → 清零苍时序。
    `currentTech==='red'` 时若本帧无赫形态且距 `lastRedSeenMs` < 350ms
    仍补 1 分（丢手桥接）；无手帧早退前也有同样桥接。`blueCharge` 存在时 `resetBlueHandStates()`。
  - 反向：非 red 状态下 `blueCharge || gojoLocked || techCoolingDown` 时赫分强制 0；非 void 状态下同样的
    条件把 void 分强制 0（蓄势/释放锁/2s 冷却期间不能新开领域，但已展开的领域可继续持有）。

### 3.4 平滑与裁决（`TUNING`）

- EMA：`smoothed = smoothed + (raw - smoothed) * 0.20`，每帧每技法。
- 进入需要 smoothed ≥ **0.75**；当前技法保持只要 ≥ **0.50**。
- 切换挑战者需领先 **0.12**（立即）或持续领先 ≥0.03 达 **300ms**（定时路径）。
- 裁决结果进入 `updateState()`；`purple` 有额外的 flick 退出窗口逻辑（茈发射尾巴用）。
- 裁决之前先过**术式持有锁**（§3.5）：`pickGestureFromScores()` 在算完挑战者后，若当前技法属于 `red`/`void`，
  只看 `holdPresenceRed/holdPresenceVoid`（原始 `handShape` 布尔，不走平滑、不吃捏合压制）——还在做本术式手型就直接返回当前技法，
  其它手型既不抢断也不释放。

### 3.5 冷却与锁定

- `commitTransition(next, now)`：进入任何非 `neutral`/`flick` 的技法 → `techCooldownUntilMs = now + 2000`。
- 苍释放后还有自己的锁定：演出 2.5s（`BLUE_SEQ.animMs`）+ 触发锁 2s（`cooldownMs`），期间手势全忽略。
- 赫激活期间不受冷却影响（持续），但冷却期内不能再触发苍/赫。
- **术式持有锁（`HOLD`）**：`red`/`void` 一旦上场就持有交互，直到手真正松开——换成另一术式的手型（無量空処手印里竖食指、
  赫手势里并起中指）**不切换也不打断**；只有无术式姿态（张开/握拳/半弯）保持 `poseReleaseMs=200ms` 或丢手 `lostReleaseMs=650ms`
  才释放。释放后进入 `releaseDwellMs=180ms` 的中性停留（让 220ms 赫缩没播完），期间只允许**同一术式**凭 `enterThreshold`
  立即回场（它自己的 2s 重触发冷却仍生效）。無量空処的定格计时也按这个口径：`maybeTriggerVoidCinematic()` 在
  `holdPresenceVoid` 为假的帧把 `voidCinemaPauseAtMs` 记下、回来时把 `voidEnteredAtMs` 往后挪同样的时长，
  所以换成赫手势/放下时 3 秒（长版 8 秒）倒计时暂停，不会被动画吞掉。

## 4. 「蒼」引力 · 构筑态

### 4.1 持掌手势（`updateBlueSequences`）

单手或双手各自独立：**四指完全伸直的张开手掌对着镜头，连续保持 `BLUE_SEQ.holdMs = 2000ms`**（前 3 帧
`isOpen` 才开始计时，中途握拳或收手即清零）。手短暂丢失有 `handGraceMs 500` 宽限。先完成的手成为锚（返回 hand key）。
任一帧出现赫形态（`redFormSeen`）立即清零——做枪形时手型过渡不会被误读。
握拳会打断持掌计时，所以「张开→快速握拳」不会误武装苍。

`isOpen` 现在要求**四指伸直**：`handShape()` 里除了「指尖离腕 > PIP×1.12」，还要每根手指满足
`straightFinger(tip)` —— MCP→TIP 弦长 ≥ 三段指节链长的 0.90，且 PIP、DIP 两处关节夹角余弦 < -0.75
（弯曲 <41°）。以前只看指尖到腕的距离，手指半弯、指尖仍离腕远时也会算张开；现在弯着手指保持再久
也不会武装苍（回归 `bent fingers do not arm blue/stay neutral` 锁死）。

### 4.2 `blueCharge` 数据

`{ key, x, y, size, prevSize, growSamples, growStartMs, growStartSize, startedMs, lastSeenMs, ... }`，
`armBlueCharge()` 建立，`releaseBlueCharge()` 销毁。
构筑中顶部状态显示 `術式順転「蒼」 · 構築中`；`CHARGE.maxChargeMs = 30000` 安全阀。
苍语音绑定 `blueCharge.startedMs`：构筑成型后再等 `BLUE_SEQ.voiceDelayMs = 2000ms` 才播一次，
提前释放/取消则不播（见 §11.1）。

### 4.3 构筑视觉（`chargeOrb`，4000 点）

独立 `THREE.Points`（不是主粒子场），材质 `PointsMaterial`（size 全局、additive、opacity 0.95）。
`ORB_RINGS` 三条不同倾角环带（scale 1.0 / 0.82 / 1.22，spin +2.6 / +1.7 / −2.1，一条反向），
弧段留空隙（`ORB_ARC_BASE`）；另有亮核 12%、体积雾 33%。

半径每帧：

```js
grow    = min(1, ageMs / CHARGE.growMs)                    // 2000ms：手心小球 → 大状态
breathe = 1 + 0.16*sin(0.0016t) + 0.07*sin(0.0037t + 1.3)  // 双频呼吸
radius  = (2.4 + 6.6*grow) * breathe + 0.22*sin(0.005t)     // 直径约 15~25cm
```

`fillOrbPositions(nowSec, radius, path, cx, cy)` 每帧重算全部 4000 点：
环带整环刚性旋转（`theta = theta0 + nowSec*spin + orbSpinPhase`，同环同相位不剪切）；
核/雾按 phi/theta 球面分布 + wobble。外层粒子按 `orbPathHistory`（最近 320ms 路径，`pathMs`）采样拖尾，
越外层拖得越旧（offset clamp ≤10 个样本）→ 真正的运动拖尾。

### 4.4 跟手

- `chargeVisual`：对 `handPointToWorld(blueCharge.x,y)` 做阻尼跟随，时间常数 `CHARGE.followTauMs = 90ms`
  （拖动时球拖在手掌后，停下追上）。
- `orbSpinPhase`：用腕部朝向（lm0→lm9 角度）差分累加，乘 1.6；因为画面镜像，取负号。
  球整体绕自身轴加减旋转，环带相位全体共享。
- 尘埃（§9）围绕 `chargeVisual` 旋转并随它移动。

### 4.5 释放触发（`releaseBlueCharge`）

**只认持续前推**（手掌朝镜头方向靠近 = 掌尺寸增长），不再把横向手速当释放信号：

| 途径 | 条件 |
|---|---|
| 前推 | 掌尺寸连续增长 ≥ `pushMinSamples 3` 个采样且持续 ≥ `pushMinMs 110`，累计增幅 ≥ `pushMinGrowth 0.24`，平均增速 ≥ `pushMinRate 1.7`/s；某采样增幅 < `growTolerance 0.002` 立即断链 |
| 握拳 | 连续 `fistFrames 2` 帧 `handShape().isFist`（单帧关键点抖动不算） |
| 甩出 | 逐帧位移速度 ≥ `flingMinSpeed 1.4` 屏宽/秒、连成 `flingRunFrames 2` 步、累计 ≥ `flingMinDisplacement 0.08`；两次采样间隔 > `flingMaxSampleGapMs 120` 即视为断点清零 |
| 合掌 | 两掌心距 < `palmGap 0.13`，持续 `palmGapFrames 2` |
| 出手 | 掌心越出画面边距 `outMargin 0.10`，持续 `outFrames 2` |
| 丢追踪 | `lostMs 1000` |
| 安全阀 | `maxChargeMs 30000` |

连续增长链是关键：单帧关键点跳变（手指/手型变化）会在下一样本因不再增长而断链，绝不可能凑满
3 个采样 + 110ms。慢速平移、横向快挥、转腕、指赫都只让球跟手，不释放。参数全在 `CHARGE.*`。

**甩出为什么按「逐帧步长」而不是「窗口平均」**：早期实现取 `path` 里最老的样本（最多 200ms 前）
做平均速度，长按静止的那段历史会把一次真实甩出的均速摊薄到 0.6/s 左右，永远到不了 1.4 —— 表现为
「甩了不放」。现在比较**最新一步**（与上一个采样点），连续快帧计数 + 累计位移；静止帧会把连击清零，
所以「慢慢横移 + 突然甩一下」能稳定触发，而手在画面里缓慢漂移不会。

释放即：`chargeOrb` 消失、主粒子场在**屏幕中央**绽放（`BLUE_SEQ.animMs = 2500ms`，见 §8 爆炸），
尘埃层同步炸开（§9），随后 2.5s 演出 + 2s 触发锁/全局冷却。

## 5. 虚式「茈」· 投射模式（右上角按钮）

### 5.1 交互模型

右上角 `#purple-mode-btn`（「茈」）是**模式开关，不是施法按钮**。点击开启后：

- 苍/赫全部暂停：`computeFrameScores` 在 `purpleMode` 时把 blue/red 分归零，枪形不再触发赫；
- 枪形（`fingerGap<0.065`、`thumbGapRatio>0.75`）、捏合（`pinchScore=1`）或拇指内扣的待发姿势**连续 8 帧且持续 ≥220ms**
  （`poseHoldFrames/poseHoldMs`；旧的 3 帧太容易误触）→ 构筑紫色小球；
- 小球跟随手部（阻尼 90ms）；拇指内扣后进入「待发」，宽限升到 500ms（`PURPLE_CAST.readyGraceMs`），
  因为快速弹指常会丢 1~3 帧追踪；
- **释放跟赫一样好触发**（这是本作的关键 UX）：球成形后
  - **快速甩手**（任意方向，2 帧 ≥1.4 屏宽/秒、合计 ≥0.08 屏宽，复用苍的 `CHARGE.fling*` 判定）立刻发射；
  - **收手 / 松手 / 握拳**（`!holding`、手在画面里找不到、整只手离开画面）宽限 280ms（拇指刚内扣时 500ms）
    后**发射**，不再默默 `cancelPurpleCharge`；球还没成形（<`armMs` 260ms）就松手只作废、不会误射；
  - 握拳不算「持有」（`holding` 排除 `shape.isFist`）：`pinchScore` 只是「拇指尖到食指尖 <0.04」的原始距离，
    握拳/近景放松手也会命中，不排除的话球会永远粘在手上；
- 小球出现后 **260ms**（`PURPLE_CAST.armMs`）内，任何推力/弹指/上挑/甩手都不算发射——抬手、内扣拇指这些
  「摆姿势」的动作本身不会走火；
- 前推用**紫色自己的更严阈值**（`PURPLE_CAST.pushMinSamples 4 / pushMinMs 130 / pushMinGrowth 0.28 /
  pushMinRate 2.0`，经 `updatePushTracker(t, size, nowMs, cfg)` 传入；苍仍用 `CHARGE.*`）或**拇指外弹** → 发射。
  拇指外弹不依赖食指指尖位移：从拇指内扣帧记录 `thumbUnderAtMs/thumbUnderRatio`，500ms 内
  `thumbGapRatio` 跳升 ≥0.15（`snapJump`）且回到外张枪形就发射，丢帧后重现也算；
  旧的指尖上挑 FLICK（`FLICK.triggerScore`）仍保留为第二条路径；
- 发射即播语音：`PURPLE_VOICE_KEYS = ['purple', 'purple-long']` 每次随机一条（`pickTechniqueVoice`，
  **不会死板 A-B-A-B 交替**，允许连续同一条）；两条录音的「茈」喊声起点不同——
  `PURPLE_VOICES.purple.shoutMs = 1400` / `purple-long.shoutMs = 2220`，文件时长 1.985s / 3.251s；
- 小球飞行 380ms 到世界 `(0,0,0)`（屏幕正中心）后**悬停脉动蓄势**，等到录音喊出「茈」的瞬间
  （`purpleShot.impactAtMs = fireMs + shoutMs`）才从中心点爆开——爆点始终对齐人声；
- **冷却从爆点起算 2 秒**（长语音不会把冷却吃掉）；按钮外圈 conic-gradient 显示剩余冷却
  （`updatePurpleButton`）；开/关切换会取消当前蓄势与飞行。

### 5.2 状态与关键代码

- `purpleMode`、`setPurpleMode()`：模式开关、`aria-pressed`、按钮 `active/cooling`。
- `purpleCharge`：`{ key, x, y, size, startedMs, lastSeenMs, poseSeenMs, prevSize, growSamples,
  thumbUnderAtMs, thumbUnderRatio, path, flingRun, flingTravel, ... }`；`createPurpleCharge` / `cancelPurpleCharge` /
  `updatePurpleMode`。`path` 存手掌中心最近 4 个 `{x,y,t}`，甩手判定与苍完全同一套 `CHARGE.fling*` 链，
  换手重锚时清空（避免把换手的跳变当甩手）。
- `purpleShot`：`{ startX, startY, startMs, flightMs, impactAtMs, voiceKey }`；`firePurpleCharge` 记录起点、
  选语音并开播，`impactPurpleShot` 在 `(0,0,0)` 触发 `forceTechnique('purple', 1600ms)` 与点爆炸，
  并在此刻写 2s 冷却。爆点判定同时挂在 `updatePurpleMode` 与 `animate()`（渲染时钟不依赖手势帧）。
- 蓄势锚点 `purpleWorldAnchor()`：捏合点或双指尖中点，沿腕→指尖方向外推 2.0 / 3.5 世界单位。
- 视觉：独立 `THREE.Points` `purpleOrb`（`PURPLE_ORB_COUNT = 700`，8% 核 / 58% 环 / 34% 雾）。
  蓄势半径 `(0.5 + 0.7*grow)*breathe`（700ms 展开 + 双频呼吸）；飞行时从起点加速到中心并缩到 60%；
  到场后悬停脉动：`radius = (0.60 + 0.22*charge) * (1 + 0.10*sin(hoverMs*0.012))`；
  只有雾层沿 `purplePath`（260ms）拖尾。紫色爆炸复用主粒子场，源位置写 `0.0001` 以避免目标形状回退，
  从中心点向四周炸开；尘埃层在爆炸期间同步径向炸开。
- 茈模式待机时 `baseBloomStrength = 0.35`；命中后 `updateState('purple')` 把 base 提到 4.0，爆炸结束回 neutral。

### 5.3 与既有技法的边界

- 茈模式开启时：`bluePulse`、苍蓄势、赫枪形/红场/评分全部旁路；关闭后恢复普通管线。
- 爆点的 2s 冷却同时写 `purpleCooldownUntilMs` 与 `techCooldownUntilMs`，所以茈之后也不能立刻苍/赫。
- 拇指外弹只在**已有蓄势**且最近一次姿势是拇指内扣时算发射；拇指一直外张的枪形不会被当成弹指。
- 無量空処的手势同样是「两指 + 拇指内扣」，但领域始终是**单手**、且不要求茈的枪形外张拇指，两者靠拇指内扣/外张区分。

## 6. 「赫」排斥 · 小红球场

### 6.1 手势与锚点

| 形态 | 判定 | 锚点 |
|---|---|---|
| 食指向上指 | `indexUp=1` 且其余三指收拢 | 食指指尖（lm8）沿指方向外推 |
| 枪形 | `indexUp+middleUp=1`、无名/小指收拢、`fingerGap<0.065`、`thumbGapRatio>0.75` | lm8/lm12 中点沿两指方向外推 |

外推距离 `min(RED_HOLD.gapMax, max(RED_HOLD.gapMin, 指节长*RED_HOLD.gapScale))`
= `min(13, max(3, 指节长*0.9))` 世界单位 ≈ **5~13cm**（红球光晕约 8 单位宽，旧上限 9 让日冕贴住手指；
13 让整颗球清晰离开指尖，又不会飘远）。
两形态切换或短暂丢手（<350ms）由 `lastRedSeenMs` 桥接，不断档。
`redAnchor.aimX/aimY` 另存**手腕→指尖**的单位方向（`wrist→tip`，与锚点外推无关），
作为激发的射出方向；手几乎直指镜头时该向量会缩成噪声（`len<=1.5`），此时保留上一次稳定 aim，
不朝侧面乱射。

### 6.2 跟随与渲染

- `redAnchor` → `redFollow`（阻尼 110ms）；每帧把**独立小红球网格** `redBall` 平移到手上，
  `particles.position` 始终留在原点（共享 20k 场不参与赫）。
- **赫的持续场 = 独立小红球**（`RED_BALL` / `redBall` / `fillRedBallPositions`）：1500 颗、
  球体半径 4.6（0.5→1 径向分布 + 7% 呼吸）、约 17% 是球外稀疏火星（`sparkRadius 1.65` + 缓慢漂移），
  绕竖轴慢速自旋（`spin 0.85 rad/s`），色从核心暖红到边缘深红。
- **性能**：赫全程 `fieldIdle = true` —— 共享 20k 场不渲染、不做逐粒子 lerp、不上传 240KB 属性，
  每帧只填 1500 颗小红球（一次 18KB 上传）。进入赫的瞬间把 20k 的 live 数组清零并置 targets 为零，
  退出后下个技法从中心重新长出来，不会弹出上一个技法的残影。
- **不回中**：赫结束后 `redFollow` 原地保留（打到哪里就停在哪里），没有任何缓回屏幕中央的逻辑；
  下一次进入赫时 `redFollow.init` 重置，红球直接落在当前手上。
- 苍构筑/释放期间赫分被清零（§3.3），两者不互相打断。

### 6.3 射出（进入）与缩没（释放）· 两段完全不同的动画

问题背景：赫原本进入/退出共用同一个「目标形状 lerp 0.1/帧」，进入像慢慢浮出、退出像慢慢褪色，
看起来像「激发失败」。现在两条转场拆开，各有一套只依赖 age 的纯函数（回归可直接断言几何）：

- **进入 = 向前射出，不是炸开**（`startRedCast` → `redCastLayout` / `updateRedCastFx`）：
  - **枪口闪光** `redFlash`（520 点）：指尖锚点上 210ms 的白热小球，bloom 临时 +1.5；
  - **红色细长枪矛** `redLance`（700 点）：沿 aim 以 `lanceSpeed=170` 世界单位/秒**单向**飞出
    （420ms 内冲出 42 半径的红场），横向宽度只有 `0.6 + reach*0.05`（远窄于长度），前 20% 点聚成
    **高亮弹头**（u≥0.93、颜色更热），其余是拖尾；
  - **前向冲击锥** `redCone`（380 点）：锥尖在枪口、只朝 aim 张开的锥面，远端半宽 4.2 ≪ 长 18，
    强调方向性；
  - **球不动**：进入时红球已由 `redBall` 画满尺寸（伸手即出现），激活**只**动枪矛/闪光/冲击锥，
    外加沿 aim **反方向**后退 3.8（后坐力，`jolt` 为负）——枪响的后坐，不是径向爆开；原来的压到 0.56 再回弹
    与 30/160ms 的缩球都删掉了（主人要求：进场只冒球，不该有缩球动画）；
  - 所有特效严格限制在 aim 前方（锥/矛的最小前向分量 ≥0），没有任何 360° 径向爆发。
- **释放 = 缩成一点、瞬间消失**（`startRedBurn` → `redBurnLayout`，仅当退出到 neutral；手往上一甩也算）：
  220ms 内 `ballScale=(1-t)²`（t² 加速收缩）、`ballAlpha=(1-t)^0.7`（亮到最后再归零），红球在原位被吸成一点后消失；
  没有余烬、没有慢淡化（旧 `redEmber` 340 颗与 `burnGravity` 已删）。`redBallVisual` 保持半径/亮度不变，
  缩放只来自 `redBurnLayout`。切到别的技法（茈/领域等）不播缩没，红球直接隐藏、新目标形状从中心长出来。
- 时间常数全在 `RED_CAST`；演示态 `&end=redcast&age=<ms>` / `&end=redburn&age=<ms>` 冻结相位截图。

## 7. 領域展開「無量空処」 · 虚空

### 7.1 参考视频的扫描结论

用 MediaPipe Hands（与 app 同参数）扫了 `视频/领域展开，无量空处.mp4` 的 6 个清晰帧
（t=5/7/9/11/13/15s）。结论：

- 食指+中指举起、无名/小指收拢在所有帧稳定；`fingerGap` 0.016~0.048（<0.065）。
- **食中指的交叉在关键点里不可靠**：逐帧的 `tipSide/pipSide` 在 -1.87~+0.70 间跳，
  大部分帧（含视觉上明确交叉的 9/11/13/15s）被模型还原成平行两指。不能拿交叉与否当判据。
- **拇指内扣是稳定特征**：`thumbGapRatio` 0.375~0.65，全部 <0.75；而赫的枪形要求 >0.75。
  拇指尖到食指 PIP 的距离也在 0.28~0.74 之间，说明拇指压在掌心上。

所以无量空处用「两指举起 + 指尖靠近 + 拇指内扣」判定；与赫枪形（拇指外张）互斥，与食指指赫（中指不举）
也互斥。这个手势与茈的待发姿势同形，但茈模式开启时普通管线整体旁路，实际不会冲突。

### 7.2 触发与状态

- `computeHandScores().void`（单手，手掌朝向不限）：见 §3.3。
- `GOJO_GESTURES` 含 `void`，走常规 EMA → `pickGestureFromScores`；进入 0.75、保持 0.50。
- 展开期间可一直保持手势；松手退到 neutral。蓄势/释放锁/2s 冷却期间不能新开领域，
  已展开的领域不受影响（否则自己的入场冷却会把领域掐断）。
- `commitTransition('void')` 与其它技法一样起算 2s 冷却；`?tech=void` 仍可手动预览。

### 7.3 视觉

- 复用原项目的 `getVoid(i)`：15% 点在半径 26 的白环上，其余 85% 在半径 30~120 的蓝色球壳里。
- `updateState('void')`：顶部状态名 `領域展開「無量空処」`、`glowColor '#00ffff'`、`baseBloomStrength 2.0`、
  `shakeIntensity 0.4`；主粒子场以慢速 `rotation.y += 0.005` 旋转。
- 没有额外的界面/按钮；旧的独立开场页（`docs/archive/domain-expansion-pr7/`）已不接入 UI——
  同一个动画现在被移植进了主场景，由「保持领域 3 秒」触发（见 §7.4）。

### 7.4 定格 3 秒 · 無量空処开场动画（cinematic）

主人要求：保持無量空処手势超过 3 秒自动进入旧 PR #7 的开场动画（去掉标题与「进入」按钮），
动画最后把中心换成 app 自己的白环粒子场。

- **触发**：`updateState` 进入 void 的那一帧写 `voidEnteredAtMs`（取 `lastFrameNowMs`，回归可走合成时钟）；
  `onResults` 在 `updateState` 之后调 `maybeTriggerVoidCinematic(nowMs)`——当前技法 void、
  `now - voidEnteredAtMs ≥` 当前时间轴的 `holdMs + startDelayMs`（正常 3000+0 / 长版 1000+8000）、
  未在播放、本次保持没播过（`voidHoldAwarded`）、且不是 `?tech=` 预览（`forcedTech`）时启动。
  一次保持只播一次；松手后重新结印才会再播（长版的 8 秒等待也随之重计）。
- **播放期间管线冻结**：`onResults` 与驱动的 `runFrame` 在 `voidCinematic` 非空时直接返回，手势不会打断它、
  领域也不会被重置；时间轴走 `animate()` 的真实时钟（6.2s），中途丢手也照常播完。
- **舞台层**：`#void-cinema` 黑幕（z1，盖住摄像头与 stage-shade；WebGL canvas 是 z3，在其上）；
  `body.void-cinema` 隐藏 `#ui / #left-rail / #debug-panel / #output_canvas`。开场 600ms 黑幕淡入，
  同时旧领域场 `particleMaterial.opacity` 1→0，之后 `hideField` 直接停算 20k 场省帧。
- **流星宇宙**：移植 PR #7 的 1200 条 LineSegments（2400 顶点、8 色盘），中心改 0、整体 scale 0.8；
  四层目标（事件视界白环 / 内爆 / 中层 / 外层宇宙）在 400ms 后开始 2.2s 形成，
  随后持续「向心流动 + 近核重生 + 近核增白」。
- **结尾换环（`ringAtMs 4000`）**：星星转为向外溶解目标并整体淡出（1000ms），同时 20k 主场
  `particleMaterial.opacity` 0→1 淡入——中心就是 `getVoid()` 的白环 + 蓝色星云（「我们粒子效果的圆环」）。
  bloom 在星星阶段 2.4、换环时 2.7。
- **长黑幕 + 环收尾（现行时间轴）**：换环后黑幕**保持 10s**（`blackHoldMs 10000`，环一直亮在黑底上）；
  14000ms 起黑幕 1500ms 淡出 → **背景透明、环还在**；16300ms（`ringOutAtMs`）起环自身 1800ms 淡出，
  18100ms（`endMs`）`finishVoidCinematic()` 恢复 UI、尘埃与不透明度；
  若手还保持着领域，领域场继续显示（`voidHoldAwarded` 阻止循环重播）。
- 阈值全在 `VOID_CINEMA`（holdMs/fadeInMs/formDelayMs/formMs/ringAtMs/ringFadeMs/blackHoldMs/blackFadeMs/
  ringOutDelayMs/ringOutMs，`blackFadeAtMs/ringOutAtMs/endMs` 是 getter 派生的绝对时刻）；
  演示态 `&end=voidform|voidring|voidclear|voidlong` 把相位冻结在「成型中」/「换环中」/
  「黑幕已淡出、只剩环」/ 长版「换环后黑幕保持中」便于截图。

### 7.5 长时间无量空处（long mode）

左侧栏设置「长时间无量空处 · Long Void」开关（`setVoidLongMode`，L 键同效；`voidLongMode` 为全局标志）。
打开后同一套 cinematic 换用 `VOID_CINEMA_LONG`：手势**保持 1 秒先展开领域**（普通 void 场）
并**立即起长语音**，**原地继续保持 8 秒**（`startDelayMs 8000`）才进入黑幕/黑洞开场动画：

- 时间轴（相对 cinematic 启动）：黑幕淡入 **1500** / 成型 400+2200 / 换环 4000+1000 /
  **黑幕保持 24000** / 黑幕淡出 2000 / 环停留 800 / 环淡出 3000 / `endMs = 33800ms`（约 34 秒）。
  从手势触发算起总时长约 **1s + 8s + 33.8s ≈ 42.8s**；8 秒等待期间领域场正常跟手、松手则取消并重计。
- 语音：手势满 1 秒（领域展开）时 `updateTechniqueVoices` 就播 `audio/void-long.mp3`（31.164s），
  不是等 cinematic 启动；8 秒等待期间语音继续播，cinematic 启动时不会重播。
  语音在触发起约 32.2s 结束（动画此时才走了 ~23.2s），动画 33.8s，**语音先结束、动画后结束**；
  长版下不再播单人版 `void.mp3`。
- 与正常模式的关系：关闭开关即回到「1 秒单人语音 + 3 秒定格开场动画（黑幕 600ms 淡入）」；
  `?end=voidlong` 演示态直接把长版时间轴推到换环后、黑幕保持段冻结，方便截图。
- 黑幕保持段的 bloom 在 2.7 上下 ±0.28 慢速呼吸（约 7 秒一个周期），避免 24 秒静止画面显得死板。

## 8. 主粒子场与爆炸

- `COUNT = 20000`；`targetPositions/targetColors/targetSizes` 每帧由当前技法函数生成
  （现在只剩 `getRed/getVoid/getPurple/getBlue`），现场 `lerp 0.1` 追随 → 形状渐变过渡。
- `PointsMaterial`：size 全局（attribute 不生效），additive，`mix-blend-mode: screen` 合成。
- **爆炸**（紫/蓝共用）：`purpleExplosionUntilMs` 期间每点从形状位置向外飞 `purpleExplosionMaxDistance 82`
  × 个体差异 0.62~1.47（差距要够大才像一团深云；0.84~1.12 的窄差会读成一圈均匀的「点壳」）。
  方向取预生成的 `purpleExplosionDirections`（均匀随机球面）——早期按
  `i` / `i*13 mod COUNT` 的确定性公式生成方向，20k 点被排成相关螺旋，画面上就是成串的点状「线条」。
  粒子颜色为暗紫 + 爆初白热（`dim` / `heat` 两级差异，`heat = 0.42·life²`），size 紫爆时 0.30→0.46：它们只是光里的火星。
- **茈核爆光组** `PURPLE_BLAST`（投射命中时触发）：四张加法 sprite
  `purpleBlastFlash/Core/Wash/Shock`，由纯函数 `purpleBlastLayout(ageMs, cfg)` 输出尺寸/透明度 +
  bloom/震动冲量——110ms 白热闪光（铺满全屏）→ 620ms 紫火球（白→紫冷却）→ 覆盖全帧的紫色洗光
  （`cover=2·半高·max(1,aspect)`，0.85 次幂慢衰减）→ 780ms 宽软冲击光带（带宽约为半径的 10%，
  刻意不是细线）。bloom 峰值 `peakBloom 4.8` 叠在技法基础 bloom 上；震动取
  `max(shakeIntensity, blast.shake)`。
- 茈的投射命中是**点爆炸**：`impactPurpleShot` 把 `purpleExplosionSourcePositions` 全写 `0.0001`（避免爆炸代码回退到目标形状），从世界 `(0,0,0)` 向外炸开。
- 紫色系点云（主粒子场、茈蓄势球）统一贴 `redParticleTex`
  柔光圆点：方点 + additive + bloom 会读成硬方块/碎线。
- 爆炸结束后 `postExplosionNeutralMs 400` 强制 neutral；茈的爆炸时长 `purpleExplosionDurationMs = 1600ms`，1600 + 400 = 2s 冷却。

## 9. 环境尘埃（待机粒子 + 引/斥力）

独立 `THREE.Points`：`DUST_COUNT = 1200`，灰蓝暗点（亮度 0.10~0.28 冷色），size 0.34，additive。
**常驻可见**——这就是「待机粒子」；主粒子场待机仍隐藏，所以待机开销只有这 1200 点。

每颗粒子种子：`bx/by/bz`（基准位置，横向 ±56 / 纵向 ±39 / z ±13）、`driftPhase/Speed/Amp`、
`orbitR(9~17)`、`orbitSpeed(±0.5~1.4)`、`orbitPhase`、`tau(0.18~0.48s)`（个体跟随阻尼）。

每帧目标（`animate()` dust 块）：

| 状态 | 目标 |
|---|---|
| 待机 | 基准位置 + 正弦慢漂（两轴不同频率） |
| **苍构筑（引力）** | 绕 `chargeVisual` 的轨道：`半径 = orbitR × shrink`，`shrink = 0.75 + 0.25×min(1, ageSec/1.2)`；角度 `orbitPhase + t×orbitSpeed + orbSpinPhase×0.7` —— 尘埃被吸过来、螺旋收拢、随腕旋、跟手 |
| **赫展开（斥力）** | 以 `redFollow` 为心、半径 `30 ± 2.5`（按 orbitPhase 抖动出毛边）的斥力泡：泡内尘埃推到泡壁 → 红场周围一圈净空 |
| 苍释放 | 2.5s 内所有尘埃炸向径向远处（70 单位），随后自然漂回 |

位置更新逐粒子指数阻尼 `k = 1 - exp(-dt/tau)`（dt 封顶 0.1s），因此切换状态、跟手、回位都是平滑衔接。
透明度：待机 0.65 / 引力 0.85 / 爆炸 0.9。

## 10. 渲染与性能

- 渲染器：`setPixelRatio(min(devicePixelRatio, 1.5))`，`EffectComposer` + `RenderPass` +
  `UnrealBloomPass(res, strength=1.5 基础, radius=0.4, threshold=0.85)`；每技法有 `baseBloomStrength`
  （blue 3.0、red 2.5、purple 4.0、void 2.0、flick 1.4），爆炸期间临时加；茈模式待机时 base 降到 0.35，让蓄势小球保持小而紧的紫光。
- **`fieldIdle`**：`currentTech==='red' || （currentTech==='neutral' && now > neutralSettledAtMs && 无紫爆炸）`，
  或「無量空処 cinematic 的星星阶段（`hideField`）」→ 主粒子场 `particles.visible=false`，
  且跳过 20k 的 lerp/上传/旋转/爆炸计算。
  `neutralSettledAtMs = now + 700`（进入 neutral 后留 700ms 淡出时间）。**这是最大的性能闸门**。
- fps 表：每 500ms 统计，D 面板 `fps` 行；低于 ~30 说明 GPU 吃紧（核显或浏览器退软渲）。
- 软件渲染（llvmpipe）实测只有 1~3fps——验收时可以截图、可以看逻辑，但不能以帧率论成败。

## 11. 界面层

- Win11 石墨 Acrylic（规范见 navi `skills/web-design.md`）：毛玻璃顶栏/侧栏、青蓝 `#66CCFF` 强调、噪点纹理。
- 顶栏加高到 64px、三段式（`grid-template-columns: minmax(0,1fr) auto minmax(0,1fr)`）：左上 `#menu-btn` 开合左侧栏，
  **正中 `.ui-center` 组里是 `#start-btn`**（幽灵胶囊：`color: var(--accent)` 蓝字 + `rgba(102,204,255,.34)` 细描边、
  半透明深底、**无红/蓝实心填充**；状态只换文字与图标颜色：`starting/waiting` 青蓝、`tracking` 青绿 + 图标呼吸、
  `stalled/error` 浅红；见下方「启动门禁」）；`#technique-name` 同组居中，出现时才占位（`:not(.empty)` 留 12px 间距），
  所以闲置时胶囊严格在几何中心。技法名用 22px 纯白字显示**原版名**（`updateState` → `setTechniqueName()`）：
  術式順転「蒼」/ 術式反転「赫」/ 虚式「茈」/ 領域展開「無量空処」。`neutral` 时清空文字并加
  `.empty`（opacity 0），不再显示「通常状態」；蓄势中可带「· 構築中 / 射出 / 構え」后缀。
- 右上 `#camera-rail-btn`（相机图标，开合右侧拍摄栏）+ `#purple-hint` 一行提示（「点击开启虚式「茈」枪指模式」）
  + `#purple-mode-btn` 模式开关（§5）。开启时按钮外圈显示 2s 冷却进度、提示改为「已开启 · 点击关闭」；
  普通模式（含無量空処）时按钮静默。
- 左侧栏 `#left-rail` 是一整块亚克力面板（`collapsed` 类做 translateX/opacity 过渡），顶部是三枚
  **小菜单标签** `.rail-tab`（`data-tab = main | guide | about`），下面三个 `.rail-panel` 互斥显示
  （`[hidden]` + `display:none!important`）：
  - `#rail-panel-main`（模式与音频）：`#settings-list` 的 Win11 开关行（D 调试 / H 手势指南 /
    **V 术式语音（总闸）** / L 长时间无量空处 / **★ 自定义无量空处**，点击即切换）；
    打开「自定义无量空处」后下方 `#egg-panel` 展开版本 1/2/3、「说明」箭头与版本 3 的 B 站链接输入框；
    再往下是 **音频 · Audio**（`#audio-list`，见 §11.1）；
  - `#rail-panel-guide`（指南）：`#gesture-guide` 渲染 `GUIDE_GOJO`；
  - `#rail-panel-about`（关于）：`#about-body`（原作作者 + 改版作者/网站/仓库、原项目、素材鸣谢与侵权联系邮箱、
    两条彩蛋视频的 B 站链接、开源依赖、本地化说明、DeepSeek-V4.1 flash / Gemini 4 Neon 双模型鸣谢）。
  `setRailTab(name)` 校验名字后设 `railTab`、切 `.active`/`aria-selected`、隐藏其它面板；栏收起时点击标签
  会先展开。H 键走 `toggleGuideTab()`（指南 ⇄ 主菜单）。音乐、按键表、纯净模式、技法轮换、
  独立开场页入口、黒閃均已按主人要求删除。
- **右侧栏（拍摄）** `#right-rail`：桌面 210px 窄栏，从上到下是摄像头下拉框 `.cam-select`
  （`enumerateDevices`，权限拿到后才有设备名）、**切换摄像头**按钮 `.cam-switch`（`switchCameraDevice` 在
  多个 deviceId 间循环，手机前/后/多摄都走这里）、大圆快门 `.shutter`、定时拍摄 0/3/5/10 秒 `.cam-timer`
  （持久化 `sat0ru.captureTimer`）、提示 `.cam-note`。快门经 `requestCapture()`：倒计时 → 白色闪光
  `#capture-flash` → `composeCaptureCanvas()` 合成**整屏 PNG**（按画面比例几何绘制的镜像视频 + `output_canvas`
  骨架，左右/上下留页面底色边 + 同步 `composer.render()` 后的 `renderer.domElement` 以 `screen` 混合），自动下载
  `SAT0RU-<时间戳>.png`。摄像头未启动时点快门会抖动红色「启动」按钮提示。**点「启动」时左右两栏
  自动收起**（`setCameraEnabled`），顶栏菜单/相机图标随时展开；点相机图标也能在未启动时收起本栏。
- **启动门禁**：`cameraEnabled` 默认 `false`，`startCameraPipeline()` 只在顶部栏 `#start-btn` 按下时调用；
  关掉走 `stopCameraPipeline()`（停 MediaPipe/摄像头、清追踪、作废 `cameraSession`）。`updateStartButton()`
  按 `cameraStatus` 更新标签与 `data-state`：「启动 / 启动中 / 等待追踪 / 追踪中 / 追踪异常 / 启动失败」，
  红色胶囊底色 + 追踪中变绿 / 异常变暗红；按钮是 `#ui` 里少数 `pointer-events:auto` 的元素。
  窄屏隐藏标题、保留图标+短标签。
- **自有摄像头管线（取代 MediaPipe Camera util）**：`openCameraStream(deviceId)` 先用
  `deviceId:{exact}`、失败再 `facingMode:'user'` 兜底；`startCameraPump()` 以串行 rAF 从
  `<video>` 抽帧喂 `hands.send()`，`cameraSession` 令牌在换设备/停止时作废旧循环（MediaPipe Camera 的
  rAF 循环一旦 reject 一次就永久停，且只支持 facingMode，无法列设备）。`cameraDeviceId` /
  `sat0ru.cameraDevice` 记住上次摄像头；`refreshCameraDevices()` 在权限后与 `devicechange` 时刷新下拉框。
  `<video playsinline muted autoplay>`（iOS Safari 不静音内联就不自动播放），启动后显式 `play()`，
  `visibilitychange` 回前台恢复播放。`trackFrames/trackLastResultMs/trackLastError` 供启动行与
  D 面板显示；看门狗 `TRACK_STALL_MS 20s` 无结果就报「追踪无输出」。
- **首次进入教程**：`INTRO_PAGES = welcome, blue, red, purple, void`；`showIntroPage()` 切页、
  `finishIntro()` 关闭并令 `introDone=true`（渲染循环在 `introDone` 前直接 return）。
  **欢迎页是上下堆叠的单列排版**（标题/说明 → 推荐环境 → 性能提醒 → 启动提示卡 → 作者与隐私），
  四式教程页仍保持图左文右两栏。含原作作者、原项目、改版作者、隐私（本地推理、不上传）与素材来源/
  联系邮箱声明，以及「启动后请保持摄像头清晰、光线充足」提示卡；四页教程图在 `assets/tutorial/`（本地）。
- **自定义无量空处**：`voidEggEnabled`（默认关）+ `voidEggVersion`（1/2/3）；短版 `VOID_CINEMA` 播到
  `ringAtMs`（白环出现前）且 `hasVoidEggVideo()` 为真时 `openVoidEgg()`，全屏 `#void-egg` iframe
  自动播放所选 B 站视频。版本 1/2 的 URL 由 `buildVoidEggUrl()` 拼 bvid/cid；版本 3 用
  `parseBilibiliShareUrl()` 解析用户粘贴的 `bilibili.com/video/BV...`（可选 `?p=` 集数，也接受 av 号），
  `saveVoidEggCustom()` 存入 `localStorage['sat0ru.voidEggCustom']`，仍用 B 站官方 iframe 播放器。
  `b23.tv` 短链需要联网解析，直接拒绝并提示先展开链接；版本 3 没有链接时不切断动画。
  Esc/关闭按钮退出并清空 iframe；长版动画不受影响。这是页面唯一可能的外部请求，未开启时零外网。
- `D` 面板显示 raw/smoothed 分数、`fps`、`camera`（状态 + frames + last + err）、`charge`、`blueStages`、
  `bluePulse`、`gestureLock`、`cooldown`。
- 术式语音（V）：`voiceEnabled` 是**手势触发语音的总闸**（默认开）。关掉后 `playAudioClip(key)`
  对手势路径直接返回；左侧栏音频库的手动点击传 `manual=true`，不受影响（见 §11.1）。

### 11.1 本地语音与音频库（local audio）

全部术式语音都是本地 `<audio preload="auto">`，零外网请求；`AUDIO_TRACKS`（key/元素/标签/时长）
是唯一清单，`buildAudioLibrary()` 按它生成左侧栏 `#audio-list` 的 `.audio-row`（一行一条、点击播放/停止）。

| key | 文件 | 用途 |
|---|---|---|
| `blue` | `audio/blue.mp3` | 苍构筑成型后再满 `BLUE_SEQ.voiceDelayMs = 2000ms`（读 `blueCharge.startedMs`；提前释放/取消不播） |
| `he-1` / `he-2` | `audio/he-1.mp3` / `he-2.mp3` | 任一赫手势进入满 1 秒随机播一条（`redEnteredAtMs` 由 `updateState` 写入，每次保持一次） |
| `void` | `audio/void.mp3` | 普通無量空処保持满 1 秒播单人版；长版模式跳过 |
| `void-long` | `audio/void-long.mp3` | 长版手势满 1 秒（领域展开）时播放（31.164s）；8 秒等待期间继续播，cinematic 启动不重播 |
| `purple` | `audio/purple-short.mp3` | 茈按钮模式 `firePurpleCharge` 发射瞬间；1.985s，喊声起点 1.400s；与 `purple-long` 随机二选一 |
| `purple-long` | `audio/purple-long.mp3` | 茈按钮模式发射瞬间（与 `purple` 随机二选一，`pickTechniqueVoice` 防死板交替）；3.251s，喊声起点 2.220s |
| `fail` | `audio/fail.mp3` | **只在音频库手动点击**，不接任何手势（1.46s 源素材转 160k MP3） |
| `creed` | `audio/creed.mp3` | 同上（3.46s 源素材） |

- `updateTechniqueVoices(nowMs)` 在 `onResults` 每帧（以及回归驱动 `runFrame`）里检查语音门槛：
  赫/普通無量空処是「进入技法满 `VOICE_HOLD_MS = 1000ms`」，苍是「构筑成型后满
  `BLUE_SEQ.voiceDelayMs = 2000ms`」（`blueCharge` 消失即复位）。苍（`blueVoicePlayed`）、
  赫（`redVoicePlayed`，离开 red 即复位）、無量空処（`voidVoicePlayed`，长版模式下不播短语音）
  各自每次保持/每次构筑只播一次。
- `playAudioClip(key, manual=false)` 先暂停并归零其它所有轨道，再从头播目标轨道 → **同一时间只播一条**；
  手势路径受 `voiceEnabled` 门控（关掉即静默返回），`toggleAudioClip` 手动点击传 `manual=true` 永远可播。
  `audioPlayCounts` 供回归断言。`stopAudioClip` 服务侧栏按钮，`updateAudioRowState` 负责 `.playing` 高亮
  与「■ 停止」文案。
- **自动播放解锁**：浏览器要求用户手势后才能出声，`primeAudio()` 在首次 `pointerdown`/`keydown`
  （`{once:true}`）把每条轨道静音试播再暂停（正在播放的那条不复位），之后手势触发就能直接出声。
- **随机不交替**：赫与茈共用 `pickTechniqueVoice(keys, state, r)`——普通随机抽一条，但若这次会抽到
  上上次那条、而上上次与上次不同（即刚形成 A-B-A），就换成另一条；状态 `prev/prevPrev` 分开记
  （`heVoiceState` / `purpleVoiceState`）。结果是允许 A-A、A-B-B 这类连续重复，只禁止刻板的 A-B-A-B。
  回归用注入的 `r` 确定性地断言整段序列。
- 已知取舍：手机静音键/系统音量仍会压掉声音；`play()` 被策略拒绝时静默失败（catch 掉，不打断画面）。

**释放音效已删除**：早期版本用 WebAudio 合成过苍/茈的释放音效，主人明确那是误解——
「音效开关」本意是**术式语音（五条悟的声音）的总开关**。合成音效、`sfxEnabled` 与设置里的 SFX 行
全部移除；现在设置里只有「术式语音 · Voices」（`voiceEnabled`）。

### 11.1b 赫的保持稳定与「不抖」（red hold robustness）

两个真实反馈一起修的：赫在构筑/保持时**很容易自动失效**，以及**红球一直在抖**。

**为什么会自动失效**：赫的枪形（拇指外张，`thumbGapRatio > 0.75`）和無量空処
（拇指内扣，`< 0.75`）只差拇指位置。真手停在 0.75 附近时，这一帧算赫、下一帧算领域，
`pickGestureFromScores` 便把当前技法判成 neutral，赫场就闪断。修法：

- **家族保持 + 拇指迟滞**（`RED_HOLD.voidGuardRatio = 0.58`）：赫在场时，只要还是
  「食指朝上」或「食指+中指朝上」的姿势家族、且拇指没有**明确**内扣到 0.58 以下，就继续算赫。
  想切领域必须真的把拇指收进去（0.75 → 0.58 的那段就是迟滞带）。
- **掉帧桥接 350 → 650 ms**（`RED_HOLD.graceMs`）：短暂丢手不再立刻熄场。
- **单手握持锚点**（`redAnchor.owner`）：两只手（或同一只手被识别两次）不会让球在两手之间跳。

**为什么会抖**，两个独立来源：

1. **整块画布在抖**：`updateState()` 里原来写 `shakeIntensity = tech !== 'neutral' ? 0.4 : 0`，
   而 `animate()` 每帧 `translate((Math.random()-0.5) * shake * 40 px)` —— 只要任何技法在场，
   **每一帧整块 WebGL 画布随机平移 ±8 px**。赫一保持几秒，球看上去就是不停抖。
   现在改成**冲击式**：技法切换只 *加* 一次 0.4 的 kick，`animate()` 用
   `SHAKE_DECAY_TAU_MS = 150 ms` 指数衰减，约 0.3 秒归零。实测球心漂移从 4.5–14.6 px
   降到 0.05–0.6 px（Xvfb 连续抽帧测重心）。
2. **粒子在沸腾**：原来每颗粒子有独立呼吸相位（`breathe 0.08 @ 2.8 rad/s`）外加 0.14 的日冕波纹。
   现在**整个壳同相位**呼吸（`breathe 0.035 @ 1.05 Hz`），只有 `drift 0.012` 的极轻微 shimmer，
   自转也从 1.15 降到 0.55 rad/s。
3. **跟手太急**：球的位置阻尼原来是 110 ms 直跟。现在抽出纯函数 `redFollowStep()`
   （`followTauMs 200`，死区 `deadZone 0.8`，软过渡 `softZone 2.4`）：
   小于死区的手部抖动**完全不动**，真实移动平滑缓入（回归断言一帧只走 ~15% 差距）。

### 11.2 术式字幕（technique call-out subtitles）

术式发动时，画面下方三分之一处出现一行**字幕组风格**的繁中技名，和语音一起进一起出。

| 语音 key | 字幕 | 配色主题 |
|---|---|---|
| `blue` | 術式順轉『蒼』 | `theme-blue`（冰蓝字 + 蓝辉光） |
| `he-1` / `he-2` | 術式反轉『赫』 | `theme-red` |
| `void` / `void-long` | 領域展開『無量空處』 | `theme-void` |
| `purple` / `purple-long` | 虛式『茈』 | `theme-purple` |

- **只跟语音走，不跟手势走**：字幕在 `playAudioClip()` 里启动——
  `audio.play()` 成功后的 `.then()` 才调 `showTechniqueSubtitle()`。
  所以「术式语音」总闸关掉（`playAudioClip` 提前 return）、或被浏览器策略拒绝播放时，
  **字幕也不会单独冒出来**；换轨、手动点击音频库同样按规则处理。
- **时长与音频一致**：`subtitleTiming(duration)`（纯函数，回归可测）取
  `<audio>.duration`（未就绪时用 ffprobe 量出的 `SUBTITLE_FALLBACK_MS`），
  在最后 `fadeOutMs = min(480, max(160, dur*40%))` 处起淡出，
  于是「淡出结束时刻 == 音频结束时刻」。进场 320ms（CSS `opacity` 过渡），
  文字同时从下往上抬 18px、缩放到 1.03→1。
- **无量空処的提前收**：要求「进黑幕（环消失）之前字幕就结束」。`maybeTriggerVoidCinematic`
  每帧算出定点触发时刻 `voidEnteredAtMs + holdMs + startDelayMs`，一旦距它不足一次淡出时长，
  就调 `cueDomainSubtitleBlackCut()` 把淡出**卡在这段剩余时间里**（提前淡出、落在黑幕上）。
  `startVoidCinematic()` 再兜底 `finishTechniqueSubtitle()` 硬清一次；
  `body.void-cinema` 也会把 `#technique-subtitle` 一起隐藏。
- 清理路径：`stopAudioClip()`（手动停止 / 关语音总闸）→ 200ms 内淡出；
  换另一条语音 → 180ms 内淡出；`ended` → 立即收干净；
  `#technique-subtitle` 是 `position:fixed; z-index:60`，在粒子层之上、顶栏/侧栏/教程之下，
  `pointer-events:none`，`aria-hidden="true"`（纯装饰，读屏不念）。
- 字体：`Noto Serif CJK TC` 等系统**繁体**明/宋体（`lang="zh-Hant"`），
  字重 900、字距 0.05em，前缀小字 + 主名大字；
  描边用 8 向 `text-shadow`（不用 `-webkit-text-stroke`，实测会吃字形）+ 主题辉光。
- 调试：`window.__techniqueSubtitleState()` 返回当前 key / 是否领域 / 是否在淡出 / 是否可见 / 文案。

## 12. 参数速查（改之前先读注释）

| 位置（grep 锚点） | 参数 | 现值 | 说明 |
|---|---|---|---|
| `const COUNT` | 主粒子数 | 20000 | 全技法共用 |
| `const ORB_COUNT` | 构筑球粒子数 | 4000 | 12% 核 / 55% 环 / 33% 雾 |
| `const DUST_COUNT` | 尘埃数 | 1200 | 待机常驻 |
| `TUNING.smoothingAlpha` | EMA | 0.20 | 大=跟手快、抖 |
| `TUNING.enterThreshold` | 进入阈值 | 0.75 | |
| `TUNING.exitThreshold` | 保持阈值 | 0.50 | |
| `TUNING.switchMargin` | 立即切换领先 | 0.12 | |
| `TUNING.sustainedSwitchMs` | 定时切换 | 300ms | 领先只需 0.03 |
| `BLUE_SEQ.holdMs` | 苍持掌时长 | 2000ms | 张开手掌保持这么久即构筑 |
| `BLUE_SEQ.voiceDelayMs` | 苍语音延迟 | 2000ms | 构筑成型后再等这么久才播 `blue.mp3`；提前释放/取消不播 |
| `BLUE_SEQ.openFrames` | 苍起算帧数 | 3 | 先连续 3 帧 isOpen 才开始计时（帧 ≈ 33ms） |
| `BLUE_SEQ.animMs/cooldownMs` | 释放演出/锁 | 2500/2000ms | |
| `VOICE_HOLD_MS` | 术式语音门槛 | 1000ms | 苍/赫/普通無量空処保持满 1 秒播一次；见 §11.1 |
| `AUDIO_TRACKS` | 本地音频清单 | 9 条 | 苍/赫×2/無量空処×2/茈短/茈长 + 失败/校训（后两条只手动点）；左侧栏与语音触发共用 |
| `voiceEnabled` | 术式语音总闸 | 开 | 手势触发语音全静音；音频库手动点击传 `manual=true` 不受影响 |
| `SUBTITLE_CALL_OUTS` | 字幕文案表 | 4 组 | key → 前缀 + 『技名』 + 配色主题；见 §11.2 |
| `SUBTITLE_FADE_IN_MS` / `SUBTITLE_FADE_OUT_MS` | 字幕进场/淡出 | 320 / 480ms | 淡出被 `subtitleTiming()` 收到 clip 末尾 |
| `SUBTITLE_FALLBACK_MS` | 音频时长兜底 | 见 §11.2 | `<audio>.duration` 未就绪时使用（ffprobe 实测值） |
| `CHARGE.*` | 释放判定 | 见 §4.5 | 灵敏度都在这里 |
| `CHARGE.pushMinGrowth / pushMinRate` | 前推闸门 | 0.24 / 1.7/s | 累计掌尺寸增幅 / 平均增速 |
| `CHARGE.pushMinMs / pushMinSamples` | 前推持续 | 110ms / 3 采样 | 滤掉单帧/两帧关键点跳变 |
| `CHARGE.growMs` | 球展开时长 | 2000ms | 越快越大越快 |
| `CHARGE.followTauMs` | 跟手阻尼 | 90ms | 大=拖尾更重 |
| `CHARGE.pathMs` | 拖尾路径 | 320ms | |
| `CHARGE.fistFrames` | 握拳释放 | 2 帧 | 连续 2 帧 `handShape().isFist` 即释放（单帧抖动不算） |
| `CHARGE.flingMinSpeed` | 甩出速度 | 1.4 屏宽/秒 | 逐帧步长速度门槛；比较的是**最新一步**，不是窗口平均 |
| `CHARGE.flingMinDisplacement` | 甩出位移 | 0.08 | 连续快帧累计位移 |
| `CHARGE.flingRunFrames` | 甩出连帧 | 2 | 至少 2 个连续快帧（抬高误触门槛） |
| `CHARGE.flingMaxSampleGapMs` | 甩出采样间隔上限 | 120ms | 超过即视为追踪断点，清空连击 |
| `TECH_COOLDOWN_MS` | 全局冷却 | 2000ms | 任何术式触发后 |
| `HOLD` | 术式持有锁 | 见 §3.5 | poseRelease 200ms / lostRelease 650ms / releaseDwell 180ms；赫/無量空処在场时换手势不抢断，只有松开成无术式姿态或丢手才释放 |
| `PURPLE_CAST.*` | 茈模式 | 见 §5 | poseHold 8 帧 + 220ms / armMs 260ms / push 4 采样 + 130ms + 0.28 + 2.0/s / grace 280ms / readyGrace 500ms / snapWindow 500ms / snapJump 0.15 / 跟手 90ms / 飞行 380ms / 悬停至喊声 / 冷却从爆点 2000ms |
| `PURPLE_ORB_COUNT` | 茈小球粒子数 | 700 | 8% 核 / 58% 环 / 34% 雾 |
| `RED_BALL` | 赫小球 | 1500 颗 / 半径 4.6 | 17% 外圈火星；`spin 0.85`、呼吸 7%；尺寸/亮度全程不变，释放时由 `redBurnLayout` 缩放；赫全程 20k 主场熄灯 |
| `VOID_CINEMA` | 無量空処开场动画 | 见 §7.4 | hold 3000 / 黑幕 600 / 成型 400+2200 / 换环 4000+1000 / 黑幕保持 10000 / 黑幕淡出 1500 / 环停留 800 / 环淡出 1800 / 全 18100ms |
| `VOID_CINEMA_LONG` | 长时间无量空处 | 见 §7.5 | hold 1000（同帧起长语音）/ **等待 8000** / 黑幕淡入 1500 / 黑幕保持 24000 / 黑幕淡出 2000 / 环淡出 3000 / 动画全 33800ms（从黑幕算）；语音 `audioMs` 31164ms（先结束） |
| `VOID_STREAK_COUNT` | 开场流星数 | 1200 | 2400 顶点 LineSegments，中心 0、scale 0.8 |
| `TUNING.purpleExplosionDurationMs` | 紫爆时长 | 1600ms | 茈命中/紫场共用；1600+400=2s |
| `TUNING.purpleExplosionMaxDistance` | 火星外飞距离 | 82 | 光组才是主体，粒子只做火星 |
| `PURPLE_VOICES` | 茈双语音时间轴 | 见 §5.1 | `purple` 喊声 1400ms / 时长 1985ms；`purple-long` 2220 / 3251ms；发射即播，爆点 = `fireMs + shoutMs` |
| `PURPLE_BLAST` | 茈核爆光组 | 见 §8 | 1600ms / bloom 峰值 4.8；闪 110 / 火球 620 / 洗光入场 150 / 冲击带 780 |
| `TUNING.postExplosionNeutralMs` | 爆后 neutral 锁 | 400ms | 1600+400=2s |
| 枪形阈值（赫） | `fingerGap<0.065` `thumbGapRatio>0.75` | `computeFrameScores` 内 | |
| 红点外推 | `min(RED_HOLD.gapMax, max(gapMin, 指节长*gapScale))` = `min(13, max(3, ×0.9))` | | ≈5~13cm |
| `RED_CAST` | 赫射出/缩没 | 见 §6.3 | 矛 560ms / 锥 480ms / 闪光 260ms / 后坐回落 480ms / 矛速 175 / 锥长 26×半宽 5.2 / 枪口 1.8 / 后坐 3.8 / bloom +2.2 / 释放缩没 220ms |
| `RED_LANCE_COUNT` / `RED_FLASH_COUNT` / `RED_CONE_COUNT` | 赫特效粒子数 | 700 / 520 / 380 | 各自独立 Points，平时隐藏 |
| 斥力泡半径 | `30 ± 2.5` | dust 块内 | |
| 尘埃轨道半径 | `orbitR 9~17` × shrink 0.75~1 | 种子生成处 | |
| 尘埃阻尼 | `tau 0.18~0.48s` | 种子生成处 | |

## 13. 已知限制与升级路径

- **MediaPipe Hands (legacy)** 是 2D 关键点逐帧检测：极端光照、逆光、手太远仍会丢；丢手由桥接/冷却兜底。
  升级路径：MediaPipe Tasks `HandLandmarker`（新模型、世界坐标、时序更稳）——替换 `hands` 初始化与
  `onResults` 即可，`computeHandScores` 之后不动。
- 「前推」只能用 2D 掌尺寸增速做代理（无深度）。单帧/两帧关键点跳变已由连续增长链过滤；
  极低帧率或逆光导致关键点反复抖动时，增长链可能被频繁打断（表现为难释放，而不是误释放）→ 调 `CHARGE.*`。
  横向挥手永远不释放，这是刻意设计。
- screen 混合叠在摄像头上：画面极亮（对着窗户）粒子会偏淡，属预期；可降曝光或加 bloom。
- 无摄像头/拒绝授权时 MediaPipe 弹 "Failed to acquire camera"，**模态框会卡住页面 JS**——自动化验收必须
  覆写 `window.alert`（测试页已做）。
- Web Speech（"run away"）依赖浏览器在线识别；术式语音/音频库是本地 MP3，不受影响，但首次出声前需要
  一次点击或按键解锁自动播放（`primeAudio`）。
- **無量空処的食中指交叉不被 MediaPipe 解析**（扫描见 §7.1）：不要试图用「交叉」判定，用拇指内扣；
  如果用户拇指只内扣到一半（`thumbGapRatio` 0.75~0.85），会落在赫枪形里，表现为展开领域失败。
  单手帧只能保温连击、**永远不单独发动**——必须凑满 ≥4 帧真双手指纹，代价是掉手严重时要保持得更久一点。
  间距/形状阈值调大更敏感、调小更防误触。
  （每只手的掌心系收拢量 + 食指尖距/等高 + 中无名小指错位 + 腕相对布局差 + **交织接触**），
  再加 antiCross 反问「两食指是不是交叉成了 X」直接否决。双掌合十、上下叠手、各自蜷拳的「合掌」、
  一远一近、一只张开另一只转 30° 对齐指尖、同标签/带偏移的重复检测、单手张开手，回归里都有专项负例。
  通过率 98.4%、σ=.006 85.1%、**σ=.008 60.8%（放松 palm/contact 后 74.9%）**、σ=.012 23.7%；
  实测相邻帧抖动约 0.0024，设计点仍有 3 倍余量。注意旧文档「σ=.005 通过率 99%」是 v1 判据时代的数字，
  与现行交指纹判据不符。抖动变大时**2 帧关键点 EMA（α=0.5）已在方案评审中被否决**——它会把静态换帧
  拖成过渡帧并放大掉手重置的复杂度；救低帧率/丢手靠的是自适应证据窗（见 §5.4）。不同标签的偏移复制品
  在 σ≤0.008 被 `shapeDelta≥0.55` 清零（56,000 组 σ=.008/.016 负例保持 0 误触）；σ≥.016 时静态几何
  无法完全区分（复制品 shapeDelta p99 0.814 vs 真实姿态 p1 0.539），是接受了的残余风险。
  注意现有 3 帧实拍里只有一只手真正在动（另一只逐字节相同），抖动数据有限——要冻结阈值之前，
  最好重新拍一段 1–2 秒的双手保持序列再校准。
- **甩出释放有误判余量**：`flingMinSpeed 1.4` / `flingMinDisplacement 0.08` 是 2D 手速代理，
  逆光、快速转身或追踪抖动时可能提前放掉；收紧就调高速度/位移，放宽就调低（横向慢移仍只跟手）。
- `logic-test.html` 是生成物，不入库；改了 `index.html` 之后必须重新生成。回归共 **297 项断言**
  （含苍/赫/赫射出与缩没/苍赫無量空処语音/茈双语音与悬停爆点/语音随机不交替/無量空処开场动画/长时间无量空处/三菜单/音频库 9 条/
  术式语音总闸/**术式字幕**（繁体文案、只随播放中的 clip 出现、时长与音频一致、無量空処到黑幕前收）/
  小红球/弯指不武装/握拳与甩出释放/掉手不误触赫/顶部启动按钮/自定义无量空处版本与链接解析/关于鸣谢/
  **中英双语**（默认中文、静态与动态区域、语言持久化、英文下技法名仍繁中、切换中不打断术式）/
  **欢迎页环境卡片**/**教程图 WebP 懒加载与音频 `preload=none`、MediaPipe 首屏 0 脚本与幂等懒加载、
  长音频失败后下次手势重试仍走语音总闸与独占播放**）。

## 14. 关键函数索引（`index.html`）

| 函数 | 职责 |
|---|---|
| `handPointToWorld` | 归一化坐标 → 世界坐标（镜像 + 画面比例几何：auto/fill/固定比例） |
| `handShape` | 21 点 → 几何特征 |
| `computeHandScores` | 单手 → 技法分 |
| `computeFrameScores` | 双手 → 组合技法 + 五条悟互斥/桥接 |
| `smoothScores` / `pickGestureFromScores` | EMA + 进入/保持/切换裁决 |
| `setPurpleMode` | 「茈」模式开关（苍/赫旁路、按钮状态） |
| `updatePurpleMode` | 茈的枪形/捏合蓄势、前推/拇指外弹（拇指内扣→外张跳变）/指尖 flick 发射、冷却 |
| `firePurpleCharge` / `impactPurpleShot` | 发射（选双语音、写 `impactAtMs`）与喊声瞬间的中心点爆炸（写 2s 冷却） |
| `pickTechniqueVoice` | 赫/茈共用的随机选语音：禁止刻板 A-B-A-B，允许连续同一条 |
| `updatePurpleButton` | 按钮 2s 冷却环 |
| `commitTransition` | 切换时起算 2s 冷却 |
| `updateState` | 技法 → 顶部状态名/配色/bloom/目标状态；neutral 700ms 后触发 fieldIdle |
| `updateBlueSequences` / `armBlueCharge` / `releaseBlueCharge` | 苍：持掌 2s → 构筑 → 释放 |
| `startRedCast` / `redCastLayout` / `updateRedCastFx` | 赫激发：沿手腕→指尖方向射出细长枪矛 + 枪口闪光 + 前向冲击锥 + 场回弹/后坐（纯布局函数，回归断言） |
| `startRedBurn` / `redBurnLayout` | 赫释放：球在原位缩成一点、瞬间消失（只在中性退出时播） |
| `fillRedLancePositions` / `fillRedFlashPositions` / `fillRedConePositions` | 三组射出特效 Points 的每帧填充 |
| `maybeTriggerVoidCinematic` / `startVoidCinematic` / `updateVoidCinematic` / `finishVoidCinematic` | 無量空処开场动画（正常 3s 触发；长版 1s 展开领域并起长语音，8s 等待后启动画面） |
| `setVoidLongMode` | 「长时间无量空处」开关（L 键/侧栏），切换 `VOID_CINEMA_LONG` 时间轴 |
| `buildAudioLibrary` / `toggleAudioClip` / `stopAudioClip` / `updateAudioRowState` | 左侧栏音频库：9 条本地语音的按钮、高亮与停止 |
| `playAudioClip` / `primeAudio` | 单条播放（先停其它轨道）+ 首次点击/按键静音预热解锁自动播放 |
| `updateTechniqueVoices` | 每帧检查语音门槛：赫/無量空処 1 秒保持、苍构筑后 2 秒延迟 |
| `fillOrbPositions` | 每帧重算 4000 点构筑球 |
| `fillPurpleOrbPositions` | 每帧重算 700 点茈小球（只有雾层拖尾） |
| `startCameraPipeline` / `stopCameraPipeline` / `setCameraEnabled` / `updateStartButton` | 启动门禁：只有顶部栏按钮按下才建 MediaPipe/摄像头；标签/颜色反映追踪状态；启动时收起左右两栏 |
| `openCameraStream` / `startCameraPump` / `cameraSession` | 自有摄像头管线：按 deviceId 开流（facingMode 兜底）、串行 rAF 拉流、换设备时作废旧循环 |
| `refreshCameraDevices` / `switchCameraDevice` / `saveCameraDevice` | 权限后枚举设备名、在多摄像头间循环、记住上次设备（`sat0ru.cameraDevice`） |
| `requestCapture` / `composeCaptureCanvas` | 定时/即时拍摄：倒计时、白闪、镜像视频+骨架+当帧粒子合成 PNG 并自动下载 |
| `showIntroPage` / `finishIntro` / `initIntro` | 首次进入的五页教程弹窗与 `introDone` 闸门 |
| `buildVoidEggUrl` / `openVoidEgg` / `closeVoidEgg` / `setVoidEggEnabled` / `setVoidEggVersion` | 自定义无量空处：到点切 B 站 iframe、版本与清理 |
| `parseBilibiliShareUrl` / `hasVoidEggVideo` / `saveVoidEggCustom` / `updateEggPanel` | 版本 3：解析粘贴链接（BV/av/集数）、判断是否有片可播、localStorage 持久化与面板渲染 |
| `animate` | 每帧主循环：fps、主粒子场、构筑球、**尘埃**、爆炸、震动、合成器 |
| `getRed` 等 `get*` | 各技法的 20k 目标形状函数（现在只有 red/void/purple/blue 四个） |
| `getVoid` | 無量空処的白环 + 蓝色球壳目标形状 |
## 15. 本地化（i18n）

- **字典位置**：`index.html` 中 `<div id="debug-panel">` 之后的早期 classic `<script>`。它在 three.js 模块之前执行，读取 `localStorage['sat0ru.language']`（`zh` | `en`，默认 `zh`），设置 `<html lang>` 与 `document.title`，并扫描静态标记，避免英语用户先看到一帧中文。字典两份平铺在 `SAT0RU_I18N = { zh: {...}, en: {...} }`，键名语义化（`site.title`、`welcome.supportTitle`、`tut.blue.step1`、`audio.he1`…）。
- **静态标记**：`data-i18n`（textContent）、`data-i18n-html`（innerHTML，用于含 `<strong>`/`<code>` 的文案）、`data-i18n-attr="attr:key,attr:key"`（属性，如 `alt`、`title`、`aria-label`）。切换语言时 `sat0ruApplyStaticI18n()` 重新应用全部标记。
- **插值**：`sat0ruT(key, vars)` 替换 `{name}`；例如页脚 `intro.foot.mid` 用 `{page}`/`{tech}`，蛋面板已保存提示用 `{video}`，设置项用 `{version}`。
- **module 接缝**：`const t = (key, vars) => window.sat0ruT(key, vars)`；`setLanguage(next, persist)` 调 `window.sat0ruSetLang()` 后重渲染动态区（`buildGuide()`、`buildAudioLibrary()`、`updateKeybindMenu()`、`updateEggPanel()`、`updatePurpleHint()`、`showIntroPage(introPage)`、`updateStartButton()`、`setRailOpen()`）并同步所有 `[data-lang]` 的按下态。`setLanguage` 不碰 `updateState`/`currentTech`，所以切换语言不会打断进行中的术式。
- **动态内容**：指南是 `GUIDE_GOJO_ZH` / `GUIDE_GOJO_EN` 两份行数组，`getGuide()` 按当前语言返回（`tech` 标签用 `Construct/Release/Form/Deploy/Launch/Auto`）；音频标签由 `audioLabel(track)` 从 `labelKey` 取，技名部分在两种语言下都是繁中（英文只换 ` · I/II/Solo/Long/Short` 等后缀）。
- **永不翻译**：`updateState()` 里的技法名、顶栏 `#technique-name`、`SUBTITLE_CALL_OUTS` 术式字幕、`INTRO_TECH_LABELS`（教程页脚的 蒼/赫/茈/無量空処）、控制台日志，以及 `<h1>呪術廻戦 / Domain Expansion</h1>`。顶栏「茈」按钮的 `title` 也只是技名，保持中文。
- **入口**：欢迎页 `#intro-lang`（中文 / English）与左侧栏 `#lang-row`（中 / EN）；两处共用 `data-lang` 委托，选择写入 localStorage。
- 新增文案时两份字典都要加；只加中文会在英文界面回退到中文（`sat0ruT` 的兜底行为）。

## 16. 加载与缓存

**首屏目标**：不碰音频、不下载教程图、不下载 MediaPipe，只加载 HTML + three.js + 字体。

- **教程图**：`<img data-src="/assets/tutorial/*.webp" width height>` 没有 `src`；`showIntroPage()` 调 `loadIntroImage(name)`，轮到该页才把 `data-src` 提升为 `src`。四张图由 Pillow 从原 JPG 转成 WebP（900px 长边、quality 80，合计约 376 KB，原 JPG 约 820 KB）。`finishIntro()` 空闲时再预热一遍（通常已在缓存）。
- **音频**：9 个 `<audio preload="none">`。`primeAudio()` 在首次 pointerdown/keydown 静音试播：桌面只预热短音频（`LONG_AUDIO_KEYS` 之外的 8 条），iOS/Safari 则必须把 9 条都在同一个手势内 muted 试播，否则元素会保持锁定。`ensureLongAudio(key)` 在真正播放长音频（`void-long`）时把该元素设为 `preload="auto"` 并 `load()`；`play()` 因数据未到而 reject 时记入 `pendingAudioRetry`，下一次 pointerdown 重试一次；
  重试走 `playAudioClip()`，因此仍受术式语音总闸、独占播放（暂停其他 clip）、音频库行状态与字幕约束，
  语音已关时该次重试直接丢弃。教程关闭后 `prefetchLongAudio()` 用 `requestIdleCallback`（兜底 3s）预取两条长音频，iOS 跳过。`window.__sat0ruAudioState()` 暴露 `{primed, prefetched}` 供回归/调试。
- **MediaPipe**：`MEDIA_PIPE_SCRIPTS`（camera_utils / hands / drawing_utils）不在 `<head>`。`loadMediaPipeScripts()` 幂等串行注入（带 `data-mediapipe`），`startCameraPipeline()` 在 `cameraStarting = true` 后 `await` 它；失败会清空 promise 以便下次「启动」重试，脚本加载期间关掉开关会在 `new Hands` 前返回。教程关闭后空闲 `prefetchMediaPipeScripts()` 只插 `<link rel=prefetch as=script>`，不下载 wasm/模型（模型仍只在启动摄像头后按 `locateFile` 拉取）。
- **渲染**：`WebGLRenderer({ antialias: true, alpha: true, powerPreference: 'high-performance' })`；`animate()` 在 `document.hidden` 时不再排下一帧，`visibilitychange` 隐藏时 `cancelAnimationFrame(renderRafId)`，可见时若无 `renderRafId` 则重启；摄像头恢复播放仍走原逻辑。
- **serve.py**：`send_head()` 把目录 `/` 解析到 `index.html` 再走压缩；对 `COMPRESSIBLE`（html/js/mjs/css/json/svg/wasm/data/tflite）且客户端接受 gzip 的请求，返回内存缓存的 `gzip.compress(..., compresslevel=6, mtime=0)`（缓存键含 mtime/size，总上限 64 MB，超限清空）。`Content-Type` 用 `self.guess_type(path)`（注意 `SimpleHTTPRequestHandler.guess_type` 返回字符串，不是 `mimetypes.guess_type` 的元组）。`Cache-Control`：`/vendor/`、`/assets/`、`/audio/` → `public, max-age=31536000, immutable`，其余（含 HTML）→ `no-cache`；压缩响应带 `Vary: Accept-Encoding`。实测 `index.html` 85,447 B、three.js 257,952 B，二次命中约 3 ms。
