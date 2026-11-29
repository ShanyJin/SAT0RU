# AGENTS.md · Gojo Satoru · Cursed Techniques（SAT0RU）

给新会话的第一页。读完这页就能上手；深水区在 `docs/`。

## 这是什么

主人的私人「咒术回战」手势粒子工具（含摄像头实拍合成），最终版，默认「五条悟模式」。站点名用英文 **Gojo Satoru · Cursed Techniques**（中英界面同一站名），副标题 **咒术回战手势触发模拟**，中英双语、默认中文；**技法名与术式字幕永远保持繁体中文原名**。启动说明是**上下堆叠的单列排版**（欢迎页/介绍页一列到底，四式教程页仍是图左文右），首页列出推荐浏览器、性能提醒与「摄像头清晰、光线充足」的开播提示：

- **術式順転「蒼」**（引力）：**四指完全伸直的张开手掌**对着镜头保持 2 秒 → 构筑蓝色粒子球 →
  用力前推 / **握拳（2 帧）** / **快速甩出** / 合掌释放（慢移、横挥只跟手；弯着手指的手不算张开）；
  构筑成型再满 2 秒才播苍语音（`audio/blue.mp3`，每次构筑一次；提前释放/取消不播）
- **術式反転「赫」**（排斥）：食指向上指，或枪形（食指+中指并拢、拇指外张）→ 红色场；
  伸出手指即冒出红球；**释放（手往上一甩 / 收手）=「激发」**：指尖枪口闪光 + 沿手指方向（手腕→指尖）射出细长
  红色枪矛 + 前向冲击锥、红球后坐（向前打出去、不是炸开），同时**红球在原位缩成一点、瞬间消失**
  （`redBurnLayout`，220ms，无余烬、不淡化）；
  持续场是独立**小红球**（`RED_BALL`，1500 颗、半径 4.6 + 少量外圈火星），共享 2 万颗大场在赫全程熄灯
  （不插值、不上传属性，性能优先）；**结束后不回中**——打到哪里就停在哪里；
  任一赫手势保持 1 秒随机播放一段赫语音（`audio/he-1|2.mp3`，每次保持一次；两条随机但**不会死板 A-B-A-B 交替**，允许连续同一条，`pickTechniqueVoice`）；
  **术式持有期间换手势不打断也不切换**：红球在场时比出無量空処手印不会抢走赫，只有松开成无术式姿态（张开/握拳，200ms）或丢手（650ms）才释放，
  释放后留 180ms 中性停留再让别的术式进场（`HOLD`、`holdPresenceRed/holdPresenceVoid`）
- **領域展開「無量空処」**（领域）：**只用单手**，食指+中指并拢/交叉、拇指**内扣** → 白环 + 蓝色星云场；
  保持手势维持，松手退场（主要靠拇指内扣与赫枪形区分）；比出满 1 秒播单人版语音；
  **领域场在场时换手势不抢断**（竖食指不会把领域顶成赫，只有松手才退场）；**定格 3 秒只在比着手印时计时**——
  换成赫手势/放下时倒计时暂停，回到手印续计，不会被 17–34 秒动画吞掉；
  **定格 >3 秒**自动播开场动画（旧 PR #7 的流星宇宙移植进主场景，删标题/按钮，结尾换成本作白环粒子场；
  环出现后黑幕再保持 10 秒，随后黑幕先淡出、背景透明环还在，最后环淡出；一次保持只播一次）；
  左侧栏「长时间无量空处」开关打开后：手势满 1 秒：展开领域并**立即播 31 秒长语音**；
  **原地保持 8 秒**才进入 ~34 秒长动画（黑幕淡入也放慢到 1.5 秒），语音在等待期间继续放、先结束；
  松手则 8 秒等待从头计（语音不中断）
- **虚式「茈」**（投射）：点右上角「茈」开关 → 苍/赫暂停；枪形、捏合或拇指内扣**稳定保持约 0.25 秒**才构筑紫色小球 →
  释放跟赫一样好触发：**快速甩手（任意方向）** 立刻发射；**球成形后收手 / 松手 / 握拳**也会发射（不再默默取消，
  拇指弹开与前推照旧可用）；球还没成形就松手只是作废、不会误射；两条茈语音
  （`audio/purple-short.mp3` 1.985 秒 / `audio/purple-long.mp3` 3.251 秒）
  每次随机一条（同样不会死板交替），**发射即播**；小球 380ms 飞到屏幕正中心后**悬停脉动蓄势**，
  录音喊出「茈」的瞬间（短 1.40 秒 / 长 2.22 秒，实测文件）才爆开；
  **爆开是核爆式全屏紫光**（`PURPLE_BLAST`：白热闪光 → 紫火球 → 全屏紫色洗光 → 宽冲击光带），
  粒子只是光里的火星；**冷却从爆点起算 2 秒**（长语音不会把冷却吃掉）
- **首次进入**：五页弹窗（欢迎 + 蒼/赫/茈/無量空処 教程，图在 `assets/tutorial/` 的 WebP，按页懒加载）；
  **欢迎页是上下排版**（标题/说明 → 推荐环境 → 性能提醒 → 启动提示 → 作者与隐私），四式教程页仍保持图左文右；
  欢迎页右上角有 **中文 / English** 语言按钮，还有一张醒目的「启动后请保持摄像头清晰、光线充足」提示卡；
  写明原作作者、原项目、改版作者、隐私（本地推理、不上传摄像头画面）与素材来源/联系邮箱声明；关掉弹窗后
  **还要点顶部栏正中的「启动」按钮**才会请求摄像头（默认不建 MediaPipe、不开摄像头）
- **顶栏**（加高到 64px）：左侧菜单按钮 + 标题；**正中是「启动」幽灵胶囊按钮**（蓝字 + 细蓝描边、
  **无红/蓝填充**，与毛玻璃 UI 统一；唯一摄像头门禁；按 `cameraStatus` 显示 启动/启动中/等待追踪/追踪中/
  追踪异常/启动失败，追踪中转青绿、异常转浅红，仅文字与图标换色）；技法名出现时与按钮同组居中、按钮向左让位；
  右侧是拍摄栏开关（相机图标）、茈提示与「茈」开关；窄屏隐藏标题、保留图标+短标签
- **左侧栏**：顶部分「模式与音频 / 指南 / 关于」三个小菜单（点击切换，H 切指南）；「模式与音频」里是
  设置开关（调试 D / 指南 H / **术式语音 V** / 长时间无量空处 L / **自定义无量空处 ★**；两个无量空处开关
  **互斥**——开一个自动关另一个，长版会关掉蛋覆盖层）与
  「音频」区块：**9 个本地音频**各一行，点击播放/停止，同一时间只播一条；**术式语音开关是手势语音的总闸**
  （默认开，关掉后苍/赫/無量空処/茈 全部静音），音频库手动点击不受影响；失败 / 校训两条只手动点击、不接任何手势
- **右侧栏（拍摄）**：窄栏（桌面 210px），从上到下是摄像头下拉框（`enumerateDevices`，按设备名显示）、
  **切换摄像头**按钮（在多个摄像头间循环，手机前/后/多摄都走这里）、**画面比例**下拉
  （自动（完整）/ 填满屏幕 / 4:3 / 3:2 / 16:9 / 1:1 / 9:16：自动=完整信箱化、填满=cover 裁切填满窗口、
  固定比例=按该比例裁切填满的居中取景框（粒子层也裁到框内）；选择即改舞台几何并存 `localStorage`）、大圆快门、定时拍摄 0/3/5/10 秒、
  提示文字；快门拍下的是**整屏合成 PNG**：按当前画面比例（contain 信箱化或 cover 裁切）显示的镜像摄像头 + 手部骨架 + 当帧粒子（three 重新渲染后 screen 混合），
  自动下载 `SAT0RU-<时间戳>.png`，带白色快门闪光；摄像头未启动时点快门会抖动「启动」按钮提示。
  **点「启动」时左右两栏都会自动收起**，顶栏菜单/相机图标可随时展开；点顶栏相机图标也能在未启动时收起本栏
- **自定义无量空处**（彩蛋，默认关闭）：设置里选版本 1/2/3；打开后下方有「说明 ▾」小箭头、
  版本 3 的 B 站链接输入框（粘贴 `bilibili.com/video/BV...`，可带 `?p=`，存 localStorage）；
  短版定格动画播到「穿梭」、白环出现前切断并全屏用 B 站官方 iframe 播放视频，Esc/关闭退出；
  这是唯一可能发起的外部请求，长版动画不触发，版本 3 没有链接时也不切断

单人拍摄/娱乐用，不作为公开服务运营；代码托管在主人自己的 GitHub 仓库 **ShanyJin/SAT0RU**。
上游 reinesana/SAT0RU 无 LICENSE，`origin` 始终指向上游且**永不推送**。
其余上游技法（伏魔御廚子/嵌合暗翳庭/…）与「?mode=all」已按主人要求全部删除，只保留上面这些。

## 跑起来

```bash
cd /home/lain/sat0ru
python3 tools/serve.py . 8787        # 或 systemctl --user start sat0ru
```

- 常驻服务：`sat0ru.service`（systemd 用户级，Linger 已开，随机启动）
  - 状态 `systemctl --user status sat0ru` · 日志 `journalctl --user -u sat0ru`
  - 只监听 `127.0.0.1:8787`；主人通过 SSH 隧道访问
- 浏览器只在 `localhost`/`https` 下给摄像头；无摄像头时 MediaPipe 会弹错（正常）
- 手机访问也必须 HTTPS，且 `serve.py` 只绑 127.0.0.1：推荐 `tailscale serve --bg 8787`，手机开
  `https://lain.tailc73ce5.ts.net`（tailnet 内；首次要下载 ~23MB 本地模型，等顶部「启动」按钮变成「追踪中」）
- 全部依赖在 `vendor/`，**零外网请求**；MIME 必须有 `.wasm→application/wasm`、`.data/.tflite→application/octet-stream`（`tools/serve.py` 已处理）
- 公网部署 → `docs/DEPLOY.md`：GitHub Pages（官方静态托管、免费 CDN）或宝塔静态站 + Nginx；
  资源路径全为相对路径，域名根目录或 `/SAT0RU/` 子目录都能跑
- `tools/serve.py` 默认 gzip + 缓存头：文本/模型压缩结果缓存在内存，`/vendor/`、`/assets/`、`/audio/` 为 immutable，HTML 为 `no-cache`；改了 `index.html` 刷新即生效，改 `serve.py` 后要 `systemctl --user restart sat0ru`

发布到主人的 GitHub 仓库（`main` 与 `final` 同步；`origin` 不动）：

```bash
git push mine final                 # 工作分支
git push --force-with-lease mine final:main   # main 跟 final 对齐
```

远端 `mine` 已配好 `core.sshCommand`（`ssh -F /dev/null -i ~/.ssh/sat0ru_deploy …`），
不需要改 `~/.ssh/config`；部署密钥必须勾选 **Allow write access**，否则只会报
`Permission … denied to deploy key`（能读不能写）。

## 铁律

1. **`origin` 是上游仓库，绝不 push**（推送即污染别人的项目）；发布只推 `mine`
   （`git@github.com:ShanyJin/SAT0RU.git`）。部署密钥 `~/.ssh/sat0ru_deploy`（只读公钥可公开，
   **私钥一律不入库**），本仓库的 `core.sshCommand` 已指向它。
2. **一切改动集中在 `index.html`**（单文件应用）；工具在 `tools/`；别拆散。
3. **改识别/阈值后必须跑全量无摄像头回归（当前 297 项）**（`docs/TESTING.md` 有完整命令），跑完再交付。
4. **视觉验收用 Xvfb + 有头 Firefox**（无头 Firefox 建不出 WebGL）；临时验证文件不留在仓库。
5. **镜头前工具**：改动要保证粒子运动可读、帧率优先（软件渲染下会掉到 1–3fps，只能定性判断）。
6. 密钥/口令一律不入库。

## 目录

| 路径 | 内容 |
|---|---|
| `index.html` | 全部逻辑：识别管线、苍/赫状态机、粒子系统、UI |
| `vendor/` | MediaPipe Hands、three.js r160、字体（本地化） |
| `tools/serve.py` | 静态服务器（wasm/data MIME、gzip、缓存头） |
| `tools/make-logic-test.py` + `tools/logic-test-driver.js` | 无摄像头回归生成器/驱动（生成物 `logic-test.html` 不入库） |
| `audio/` | 本地语音 9 条：苍 `blue.mp3`、赫 `he-1/2.mp3`、无量空处单人 `void.mp3`、长版 `void-long.mp3`、茈短语音 `purple-short.mp3`、茈长语音 `purple-long.mp3`、失败 `fail.mp3`、校训 `creed.mp3`（后两条只在音频库手动点击）；零外网请求 |
| `assets/tutorial/` | 首次进入教程的 4 张本地 WebP：`blue/red/purple/void.webp`（900px 长边，按页懒加载） |
| `docs/archive/domain-expansion-pr7/` | 独立「無量空処」开场页（旧 PR #7，不接入 UI，留档） |
| `docs/ARCHITECTURE.md` | 技术细节：管线、状态机、参数表 |
| `docs/TESTING.md` | 回归 + 截图验收菜谱 |
| `docs/CHANGELOG.md` | 改造史（含每轮为什么改） |
| `docs/DEPLOY.md` | 部署菜谱：GitHub Pages（官方静态托管）与宝塔/Nginx |
| `CONTRIBUTORS.md` | 本项目与上游贡献者名单（GitHub 自动列表不认无账号的 Claude，以此为准） |

## 去哪改（grep 锚点）

- 手势判定/阈值 → `handShape()`、`computeHandScores()`、`TUNING`、`CHARGE`、`BLUE_SEQ`；
  张开手掌的严格判定 → `handShape()` 里的 `straightFinger`（四指链条伸展比 ≥0.90 + 指节夹角 <41°）
- 苍的形态 → `ORB_RINGS`、`fillOrbPositions()`、`animate()` 的 charge 块；持掌时长 → `BLUE_SEQ.holdMs`（2 秒）、
  构筑后语音延迟 → `BLUE_SEQ.voiceDelayMs`（2 秒）；释放分支 → `CHARGE.fistFrames`（握拳）、
  `CHARGE.flingMinSpeed/flingMinDisplacement/flingRunFrames/flingMaxSampleGapMs`（甩出）、`updateBlueCharge` 的 fling 块
- 赫的手势/锚点 → `gunForm`、`redAnchor`（含 `aimX/aimY` 手腕→指尖方向）、`redFollow`；悬停距离 →
  `RED_HOLD.gapMin/gapMax/gapScale`（`gapMax 13` 单位，让红球离开指尖）；术式持有锁 → `HOLD`（`poseReleaseMs/lostReleaseMs/releaseDwellMs`）、
  `holdPresenceRed/holdPresenceVoid/holdPresenceHandsLost`、`lastHoldPresenceMs`、`holdReleaseDwellUntilMs`、
  `holdReleaseDwellTech`、`pickGestureFromScores` 里的持有/释放分支、`voidCinemaPauseAtMs`（没比手印时暂停定格计时）；语音 → `VOICE_HOLD_MS`、`updateTechniqueVoices`、
  `redEnteredAtMs`（`updateState` 写入）、`audio/he-1|2.mp3`
- 赫的激发/释放 → `RED_CAST`、`redCast`、`redBurn`、`redCastLayout`、`redBurnLayout`、`startRedCast`、`startRedBurn`；
  释放即「球快速缩成一点再消失」→ `redBurnLayout` 的 `ballScale=(1-t)²` / `ballAlpha=(1-t)^0.7`（`burnMs 220`）；
  `updateRedCastFx`、`fillRedLancePositions`、`fillRedFlashPositions`、`fillRedConePositions`、
  `redLance/redFlash/redCone`（复用 `createRedFxPoints`）；演示态 `&end=redcast|redburn&age=<ms>`
- 音频库/语音 → `AUDIO_TRACKS`、`playAudioClip`、`toggleAudioClip`、`stopAudioClip`、`primeAudio`、
  `updateTechniqueVoices`、`blueCharge.startedMs`（苍语音计时）、`audioPlayCounts`、`buildAudioLibrary`、
  `#rail-panel-main` 的 `#audio-list`/`.audio-row`、`updateAudioRowState`；触发阈值 `VOICE_HOLD_MS`
  （赫/無量空処 1 秒）、`BLUE_SEQ.voiceDelayMs`（苍构筑后 2 秒）
- 术式字幕（繁中技名跟语音走）→ `#technique-subtitle`、`SUBTITLE_CALL_OUTS`、`SUBTITLE_FALLBACK_MS`、
  `showTechniqueSubtitle`、`subtitleTiming`、`endTechniqueSubtitleWithin`、`cueDomainSubtitleBlackCut`、
  `finishTechniqueSubtitle`（`playAudioClip` 的 `play().then` 里启动）、`window.__techniqueSubtitleState()`
- 术式语音总闸 → `voiceEnabled`（默认开）、`setVoiceEnabled`、`playAudioClip(key, manual)` 的
  `!voiceEnabled && !manual` 门控、`toggleAudioClip` 传 `manual=true`（音频库手动点击永远能播）
- 长时间无量空处 → `VOID_CINEMA_LONG`（`holdMs/startDelayMs/fadeInMs/audioMs/endMs`）、`voidLongMode`、`setVoidLongMode`、
  `setVoidEggEnabled`（两者互斥的唯一入口）、
  `maybeTriggerVoidCinematic`、`startVoidCinematic(nowMs, true)`、`#settings-list` 的 `voidlong` 行（L 键）；
  正常时长轴仍是 `VOID_CINEMA`
- 茈的模式/蓄势/发射/视觉 → `purpleMode`、`setPurpleMode`、`PURPLE_CAST`（`poseHoldFrames/poseHoldMs/armMs`、
  `pushMinSamples/pushMinMs/pushMinGrowth/pushMinRate`）、`PURPLE_VOICES`（短 `shoutMs:1400/durationMs:1985`、
  长 `2220/3251`）、`PURPLE_VOICE_KEYS`、`purpleVoiceState`、`updatePurpleMode`、`updatePushTracker(t,size,ms,cfg)`、
  `purplePoseInfo`、`purpleWorldAnchor`、`firePurpleCharge`（发射即播语音、写 `purpleShot.impactAtMs`）、
  `impactPurpleShot`（录音「茈」的瞬间爆开、冷却从此刻起算）、`purpleShot`、`purpleOrb`、`fillPurpleOrbPositions`、
  `updatePurpleButton`；飞行 380ms 后悬停脉动在 `animate()` 的 charge 块，爆点判定在 `updatePurpleMode` 与 `animate()` 两处；
  拇指外弹看 `PURPLE_CAST.snapWindowMs/snapJump`、`thumbUnderAtMs/thumbUnderRatio`；
  **赫式释放** → `purpleCharge.path/flingRun/flingTravel`（手掌中心轨迹，复用 `CHARGE.flingMinSpeed/
  flingMinDisplacement/flingRunFrames/flingMaxSampleGapMs`）、`purpleFling`（甩手即射，任意方向）、
  成形后收手/丢手/握拳的三处 grace 分支（`updatePurpleMode` 里 no-hands、重锚失败、`!holding`），
  `shape.isFist` 不算持有（否则捏合判定的邻近指尖会让球永远粘手）
- 茈的核爆紫光 → `PURPLE_BLAST`、`startPurpleBlast`、`purpleBlastLayout`、`updatePurpleBlast`、
  `purpleBlastFlash/purpleBlastCore/purpleBlastWash/purpleBlastShock`、`createPurpleBlastSprite`、
  `purpleExplosionDirections`（均匀随机爆炸方向）；
  爆炸粒子的亮度/白热在 `animate()` 的 explosion 块（`dim`/`heat`），紫爆自转在 Technique-specific rotation 块
- 语音随机（禁止 A-B 死板交替，赫与茈共用）→ `pickTechniqueVoice(keys, state, r)`、`HE_VOICE_KEYS`/`heVoiceState`、
  `PURPLE_VOICE_KEYS`/`purpleVoiceState`（`prev/prevPrev` 回跳时换另一条）
- 無量空処的判定/视觉 → `computeHandScores()` 的 `void` 分支、`GOJO_GESTURES`、`getVoid()`；
  阈值 `fingerGap<0.075`、`thumbGapRatio<0.75`（拇指内扣，避开赫枪形的 >0.75）
- 無量空処定格 3 秒开场动画 → `VOID_CINEMA`、`VOID_STREAK_COUNT`、`startVoidCinematic`、
  `finishVoidCinematic`、`maybeTriggerVoidCinematic`、`updateVoidCinematic`、`voidCinematic`、
  `voidHoldAwarded`、`voidStreaks`、`#void-cinema`；触发门槛 `voidEnteredAtMs`（`updateState` 写入）、
  时间轴 `holdMs/fadeInMs/formDelayMs/formMs/ringAtMs/ringFadeMs/blackHoldMs/blackFadeMs/ringOutDelayMs/ringOutMs`
  （`blackFadeAtMs/ringOutAtMs/endMs` 为 getter 派生的绝对时刻）
- 环境尘埃（苍吸/赫斥）→ `DUST_COUNT` 种子 + `animate()` 的 dust 块
- 技法名/指南/关于 → `updateState()` 的 `nameEl`、`getGuide()`（`GUIDE_GOJO_ZH` / `GUIDE_GOJO_EN`）、`#about-body`（原作作者/素材鸣谢/B 站视频链接/mailto 邮箱）
- 中英双语 → 早期 classic 脚本里的 `SAT0RU_I18N`、`sat0ruT`、`sat0ruApplyStaticI18n`、`sat0ruSetLang`、
  `window.SAT0RU_LANG`；module 里的 `t()`、`setLanguage()`、`syncLangButtons()`、`#intro-lang`、`#lang-row`、
  `data-i18n` / `data-i18n-html` / `data-i18n-attr`、`audioLabel()`、`describeVoidEggCustom()`、
  `sat0ru.language`（localStorage）。**不译**：`updateState` 的技法名、`SUBTITLE_CALL_OUTS`、`INTRO_TECH_LABELS`、控制台日志
- 加载与缓存 → `loadMediaPipeScripts()`、`MEDIA_PIPE_SCRIPTS`、`prefetchMediaPipeScripts()`、`LONG_AUDIO_KEYS`、
  `ensureLongAudio()`、`primeAudio()`、`prefetchLongAudio()`、`pendingAudioRetry`（长音频失败后下次手势经 `playAudioClip` 重试）、`runWhenIdle()`、`loadIntroImage()`、教程图 `data-src`、
  `window.__sat0ruAudioState()`、`powerPreference`、`renderRafId`（隐藏标签页暂停）、`tools/serve.py` 的 gzip/缓存头
- 顶栏 / 左侧栏 UI → `#menu-btn`、`#start-btn`、`#start-btn-label`、`updateStartButton()`、`#camera-rail-btn`、`#left-rail`、`#technique-name`、`#purple-hint`、`.rail-tab`/`.rail-panel`
  （`#rail-panel-main/guide/about`）、`#egg-panel`、`#egg-info-toggle`、`#egg-custom-url`、`setRailTab()`、`toggleGuideTab()`、`railTab`、
  `updateKeybindMenu()`（设置开关 D/H/V/L/自定义无量空处）、`updateEggPanel()`、`setRailOpen()`、`setRightRailOpen()`、
  `#right-rail`（`.cam-select`/`.cam-switch`/`.shutter`/`.cam-timer`/`.cam-note`）
- 摄像头管线/切换（取代 MediaPipe Camera util）→ `openCameraStream`（`deviceId:{exact}` → `facingMode:'user'` 兜底）、
  `startCameraPump`（串行 rAF 拉流）、`cameraSession`（换设备/停止时作废旧循环）、`cameraDeviceId`、
  `saveCameraDevice`、`refreshCameraDevices`（`enumerateDevices`，权限后才有设备名）、`switchCameraDevice`、`devicechange`、
  `sat0ru.cameraDevice`（localStorage）；`MEDIA_PIPE_SCRIPTS` 只剩 hands.js + drawing_utils.js 两个脚本
- **画面比例**（右侧栏）→ `CAM_ASPECT_KEY`（`sat0ru.cameraAspect`）、`CAM_ASPECT_RATIOS`、`cameraAspect`、
  `normalizeCameraAspect`、`cameraStageBox`（auto/fill/固定比例的舞台盒）、`cameraContentRect`
  （屏幕上实际的画面矩形，cover 时可溢出舞台盒）、`applyCameraAspect`（写 `--cam-box-x/y/w/h`、`--cam-fit`、
  比例模式的 `--cam-clip`）、`#camera-aspect`；`handPointToWorld` 和 `composeCaptureCanvas` 共用
  `cameraContentRect`，resize 时重算盒；比例模式 `#three-canvas` 裁到取景框，`body.void-cinema` 时取消裁切
- 拍摄/定时/下载 → `requestCapture()`、`captureTimer`（0/3/5/10 秒，`sat0ru.captureTimer`）、`capture-countdown`、
  `capture-flash`、`composeCaptureCanvas`（按 `cameraContentRect` 绘制的镜像视频 + `output_canvas` 骨架 + `composer.render()` 后的
  `renderer.domElement` screen 混合）、`SAT0RU-<时间戳>.png` 自动下载
- 启动门禁/首次教程 → `cameraEnabled`、`cameraStarted`、`startCameraPipeline`、`stopCameraPipeline`、
  `updateStartButton`、`#start-btn`、`INTRO_PAGES`、`showIntroPage`、`finishIntro`、`initIntro`、`introDone`、`#intro-modal`、`#settings-list`、
  欢迎页上下排版的 `.intro-cards`/`.intro-grid`、教程页两栏 `.intro-tutorial`、启动提示 `.intro-start-hint`
- 自定义无量空处 → `voidEggEnabled`、`voidEggVersion`、`VOID_EGG_VIDEOS`、`voidEggCustom`、`eggCustomDraft`、
  `parseBilibiliShareUrl`、`hasVoidEggVideo`、`saveVoidEggCustom`、`buildVoidEggUrl`、`openVoidEgg`、
  `closeVoidEgg`、`updateEggPanel`、`#egg-panel`、`#egg-info`、`#egg-custom`、`#void-egg`、`#void-egg-frame`、
  `sat0ru.voidEggCustom`（localStorage）、`maybeTriggerVoidCinematic` 里的 `ringAtMs` 切点
- 参数怎么调、为什么是现在这个值 → `docs/ARCHITECTURE.md` §参数速查

## 交付习惯

- 改完：重建回归 → 297/297 PASS →（涉及视觉就）截图验 → 提交 → 汇报做了什么/没动什么/风险点。
- 提交信息中文、`feat:/fix:` 前缀，末尾带 `Co-Authored-By` 行。