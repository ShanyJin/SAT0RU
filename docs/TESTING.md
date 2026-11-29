# 测试与验收 · SAT0RU

两条线：**逻辑靠无摄像头回归**（合成关键点喂真实管线，297 项 PASS/FAIL），
**视觉靠 Xvfb + 有头 Firefox 截图**（软件渲染只能定性）。改任何识别/阈值/状态机前后都跑第一线；
动了粒子/配色再跑第二线。

## 1. 无摄像头逻辑回归

### 1.1 为什么可行

驱动不碰摄像头：直接构造 MediaPipe 格式的 `multiHandLandmarks`（归一化 21 点），
每帧调用**真实的** `computeFrameScores → smoothScores → pickGestureFromScores → updateState` 链路。
所以阈值、EMA、状态机、冷却全部被测到，只是绕过了「摄像头 → 关键点」这一段。

### 1.2 生成与运行

```bash
cd /home/lain/sat0ru
python3 tools/make-logic-test.py index.html logic-test.html tools/logic-test-driver.js
```

生成器把驱动注入 `index.html` 的副本（同时覆写 `window.alert`，否则无摄像头时 MediaPipe 的
「Failed to acquire camera」模态框会卡死页面 JS），产物 `logic-test.html` **不入库**。

浏览器打开 `http://127.0.0.1:8787/logic-test.html?logictest=1`：
左上角绿色 `LOGICTEST PASS`（全过）或红色 `FAIL`（含逐项明细和异常堆栈）。

### 1.3 驱动结构（`tools/logic-test-driver.js`）

- 手型库：`OPEN`（21 点基准姿态）、`CURL`（各指收拢坐标）、`buildPose(curled[], pinch)`；
  `mkHand(wx, wy, pts)` 平移、`twoHands()` 双手。
- 常用姿势：`open1/fist1/red1`（食指指）、`gun1`（枪形）、`RED2/OPEN2/FIST2`（双手）、`scaledOpen1`（手掌缩放→前推）。
- `runFrame(hands, t)`：模拟一帧完整管线（含 purple flick 旁路与 `pendingBlueInstant`）；
  `step(hands, n)` 连续 n 帧（每帧 +33ms）；`drift(x0, dx, n)` 水平平移模拟拖动。
- `mark(name, expect)` / `markState(...)` 记录 `当前技法 == 期望`。

### 1.4 断言清单（297 项）

名字与回归横幅逐字一致（`LOGICTEST` 面板里能直接对照）；第 271 项 `end` 只是收尾标记。


**各节按驱动执行顺序统一编号；名字与回归横幅逐字一致**（`LOGICTEST` 面板里可直接对照）。

**苍 / 赫 基础与语音**

1. neutral
2. gun motion does not arm blue
3. red gun form shows
4. red orb is a small compact ball
5. red orb holds a small point budget
6. red orb breathes instead of shaking
7. red orb holds full size until release
8. red blanks the shared swarm
9. red cast starts with the field
10. red cast aims along the raised finger
11. red cast starts as a muzzle flash
12. red cast travels forward with age
13. red cast stays narrow (not an explosion)
14. red cast ends after the shot
15. red field recoils with the shot
16. red lance geometry moves forward only
17. red gun releases on drop
18. red release starts an implosion
19. red release implodes the orb
20. red implosion ends
21. red never eases back to the centre
22. red pointing shows
23. red form handoff stays red
24. red survives brief pose gap
25. red releases on drop
26. red recovers after 2s
27. red 2s cooldown blocks retrigger
28. red 2s cooldown recovers
29. blue blocked by red cooldown
30. red after cooldown
31. red started for the hold robustness tests
32. thumbnail pose sits in the old dropout band
33. red survives a thumb near the void line
34. red bridges a longer tracking dropout
35. red orb ignores landmark jitter
36. red orb follows a real move smoothly 6.08/39.06
37. red orb damping is slow enough to read as floating
38. camera shake is an impulse, not a held offset
39. void still takes over from a clear tuck
40. red voice waits for the 1 s hold
41. red voice fires after a 1 s hold
42. red voice picks a local clip
43. red voice plays once per hold
44. red voice fires on the gun form too
45. blue voice waits for the 2 s hold
46. blue voice waits 2 s after the charge
47. blue voice fires 2 s after the charge
48. blue voice picks the local clip
49. blue voice plays once per charge
50. short open hold does not arm blue
51. bent fingers do not arm blue
52. bent fingers stay neutral

**苍 释放（弯指负例、握拳、甩出、前推、合掌、丢手）**

53. blue1 charge armed (no bloom)
54. slow drag keeps charge
55. finger/size jitter keeps charge
56. fast sideways fling releases blue
57. fling release blooms blue
58. point during charge keeps charge
59. fist releases the blue charge
60. fist release blooms blue
61. blue re-armed for the push test
62. forward push releases
63. anim: other gestures ignored
64. cooldown: red ignored
65. blue2 charge armed
66. tracking loss releases
67. palms charge armed
68. palms together releases

**负例与 無量空処 基础**

69. open only no trigger
70. fist>open alone no trigger
71. red gun is not void
72. void gesture triggers
73. void voice waits for the 1 s hold
74. void holds while gesture held
75. void voice fires after a 1 s hold
76. void voice picks the local clip
77. void voice plays once per hold
78. void releases when gesture drops
79. red holds when a void sign appears
80. the void sign does not fire inside a held red
81. release lets the next technique in
82. void holds when a red sign appears
83. the red sign does not fire inside a held void
84. void cinematic waits for the void sign
85. the held void keeps its entry clock

**茈 按钮模式（双语音、悬停爆点、随机不交替）**

86. purple mode button exists
87. purple mode button toggles on
88. purple mode button toggles off
89. purple gun flash does not arm
90. purple gun arms orb
91. purple mode blocks red gun
92. purple pose drop fires the shot
93. purple pinch arms orb
94. purple thumb-under arms orb
95. purple instant snap while arming is ignored
96. purple snap fires once armed
97. purple short shot picks the short line
98. purple short shot waits for its recorded shout
99. purple shot still hovers before the shout
100. purple snap shot impacts
101. purple snap cooldown blocks recharge
102. purple snap cooldown recovers
103. purple slow drift does not fire
104. purple forward push fires
105. purple shot plays the short clip
106. purple shot impacts
107. purple 2s cooldown blocks recharge
108. purple cooldown recovers
109. purple thumb-under flick fires
110. purple long shot picks the long line
111. purple long shot waits for its later shout
112. purple long shot plays the long clip
113. purple long shot still hovers at 1.65 s
114. purple long shot impacts on its shout
115. purple long cooldown blocks recharge
116. purple long cooldown recovers
117. purple rearmed for snap tests
118. purple slow thumb-out stays charging
119. purple thumb-out snap fires
120. purple snap survives tracking gap
121. purple fling test arms
122. purple quick hand fling fires like red
123. purple release-test rearmed
124. purple hand release fires the shot
125. purple fist release fires the shot
126. voice picker never locks into A-B-A-B
127. voice picker still allows repeats
128. purple voices keep their recorded shout onsets
129. purple long call-out uses its own clip length
130. lone index hand still fires red

**無量空処 定格 3 秒开场动画**

131. void under 3s no cinematic
132. void held 3s starts cinematic
133. cinematic hides UI chrome
134. cinematic ring reveals void field
135. cinematic field fades in
136. cinematic streaks dissolve
137. ring holds on black before fade
138. black stage fades, ring stays
139. ring fades at the tail
140. cinematic ends and restores UI
141. cinematic no loop while holding
142. cinematic replays after re-entry

**长时间无量空处**

143. long void switch exists
144. long void switch toggles on
145. long timeline outlives its voice
146. long void under 1 s no cinematic
147. long void plays the long voice at the 1 s trigger
148. long void skips the short voice
149. long void waits 8 s before cinematic
150. long void starts long cinematic after 8 s
151. long voice does not replay at cinematic start
152. long cinematic ends after the voice
153. long void switch toggles off

**音频库（9 条）**

154. audio block lists every clip
155. audio block includes the second Purple voice
156. audio row click plays the clip
157. audio block includes the failure clip
158. audio block includes the creed clip
159. failure clip plays on click
160. creed clip plays on click
161. audio labels drop the old year
162. purple voice uses the renamed clip
163. about shows the build tag
164. viewport meta enables phone layout
165. camera video is inline and muted
166. phone layout has a small-screen rule

**手机排版**

167. left rail has three sub-menu tabs
168. rail tab order
169. main tab is open by default

**左侧栏三菜单 + 语音开关**

170. main tab holds settings and audio
171. guide tab switches the panel
172. guide drops the old year
173. about tab switches the panel
174. about credits the manga author
175. about lists both bilibili videos with thanks
176. about gives an infringement contact email
177. about links the owner repo
178. about says all assets come from the internet
179. about credits the two build models
180. main tab returns
181. settings keep debug/voice/voidlong/egg
182. synthesized SFX are gone for good
183. technique voices are on by default
184. gesture voice plays while the switch is on
185. voice switch turns off
186. gesture voice is silent when switched off
187. manual audio-library click still plays when voices are off
188. voice switch turns back on
189. a rejected long clip queues a retry
190. long clip retry respects the voice gate
191. long clip retry is dropped while voices are off
192. long clip retry takes over the audio stage
193. long clip retry counts as a normal play
194. first visit shows the intro modal
195. intro has welcome plus four technique pages
196. intro credits the manga author, original project, fork author and site

**首次教程与欢迎页**

197. intro promises local-only processing
198. intro carries the asset notice and contact
199. intro asks for a bright clear play space
200. welcome lists supported browsers
201. welcome warns about performance
202. tutorial technique order
203. tutorial images are local webp files
204. tutorial image files are served
205. tutorial images wait for their page
206. intro starts at step one
207. intro acknowledgement button exists
208. acknowledgement opens the blue tutorial
209. tutorial walks through to the void page
210. tutorial images load as their pages open
211. purple tutorial text drops the old year
212. finishing the tutorial closes the modal
213. intro gate reaches the app
214. camera and model are idle before opt-in
215. top bar holds the start button
216. start button defaults off with a click-to-start label
217. start button calls the camera once

**启动门禁与顶栏**

218. start button waits for tracking
219. start button shows running
220. switching off stops the camera
221. start button returns to off
222. settings no longer hold the start row
223. camera feed is letterboxed, not cropped
224. hand mapping follows the letterboxed feed
225. photo capture follows the stage geometry
226. photo capture composites without errors
227. capture panel offers a camera aspect control
228. aspect auto letterboxes the whole frame
229. aspect fill covers the whole screen
230. aspect 16:9 crops to a centred 16:9 frame
231. hand mapping follows the chosen aspect box
232. ratio frames clip the particle stage
233. aspect 9:16 fits a centred portrait frame
234. aspect choice persists locally
235. aspect labels are bilingual
236. settings include the custom void easter egg
237. custom void defaults off
238. custom void switch turns on

**自定义无量空处**

239. egg panel opens with the switch
240. egg info starts collapsed
241. egg info explains the custom video
242. egg info arrow expands the description
243. egg offers three versions and starts at one
244. egg version two is selected
245. void egg overlay starts hidden
246. void cinematic arms for the egg
247. egg waits for the transit to finish
248. egg cuts in when the transit ends
249. egg plays the selected bilibili video
250. egg can be closed and clears the iframe
251. custom egg rejects b23.tv short links
252. custom egg parser extracts the BV id and page
253. custom egg rejects text without a video id
254. egg version three waits for a link
255. custom egg input appears for version three
256. custom egg saves the pasted link
257. custom egg plays through the bilibili player
258. custom egg link persists locally
259. custom egg confirms the saved link
260. egg switch turns off again
261. custom void disarms long void
262. long void disarms custom void
263. L key keeps the void modes exclusive

（261–263 是「两个无量空处开关互斥」：蛋开着再点长时间 → 蛋关且面板收起；长时间开着再点蛋 → 长时间关；L 键同理。）

**术式字幕**

264. call-out subtitle element exists
265. call-out lines are traditional fansub titles
266. call-out only appears for the playing clip
267. call-out timing tracks the clip length
268. call-out ends with its clip
269. domain call-out fades on the black cut
270. black stage never keeps a call-out
271. end

**中英双语**

272. language defaults to Chinese
273. site title uses the new site name
274. welcome uses the new site name and tagline
275. settings hold a language row outside the switches
276. English switch updates html lang
277. English switch updates the title
278. English switch localizes the rail tabs
279. English start label is localized
280. English keeps technique names in Traditional Chinese
281. language choice is persisted
282. English localizes the welcome tutorial body
283. English welcome keeps the support and performance cards
284. English localizes the settings labels
285. English localizes the gesture guide
286. English localizes the about page labels
287. English localizes the custom void panel
288. English audio labels keep the Traditional Chinese technique name
289. English keeps the top-bar technique name in Traditional Chinese
290. a technique in progress survives a language switch
291. switching back restores Chinese

**加载与缓存**

292. switching back restores the site title
293. audio elements do not preload at startup
294. MediaPipe scripts stay out of the first load
295. MediaPipe lazy loader exists
296. MediaPipe header scripts load on demand
297. MediaPipe lazy loading is idempotent

gzip/缓存头不在浏览器回归里，按 §2.6 的 `curl` 菜谱单独验。

### 1.5 加用例的坑

- **2 秒冷却**：赫/茈/無量空処触发后要空步 drain ~60~80 帧（×33ms ≈ 2~2.6s）；苍释放是 2.5s 演出 + 2s 锁，
  需要 ~140~180 帧。现有用例习惯多 drain 到 180~260 帧，稳。参考红冷却的 9→10→11 节奏。
- **EMA 与帧数**：进入要 smoothed ≥0.75，姿势切换给足 20~25 帧；`redFormSeen` 这类「立即清零」的逻辑
  在单帧上生效，不需要长窗口。
- **苍 = 持掌 2 秒**：`armBlue1` 是 `step(open1(x), 100)`（3 帧起算 + 2000ms ≈ 64 帧，留余量）。
  持掌不足的负例用 40 帧。想在同一用例里做第二段持掌，必须**用握拳帧断掉上一次保持**
  （`step(fist1(0.5), 3)`）：无手帧早退时不会清 `blueHandStates`，直接空步会让旧 stage=1 续上，
  第二段持掌一开局就完成。冷却期内的开掌帧会被 `othersOwnHands` 重置，不会偷偷攒苍。
- **术式语音（赫/無量空処 1 秒、苍构筑后 2 秒）**：`updateTechniqueVoices` 由 `runFrame` 每帧调用、
  走合成时钟；断言数「尝试播放次数」而不是听声音（测试页里 `play()` 会被浏览器拒绝，驱动统计
  `audioPlayCounts` 与 `lastAudioKey`）。赫/無量空処保持 1s ≈ 进入技法后再 30+ 帧；断「不足 1s」给
  <30 帧。苍的计时读 `blueCharge.startedMs`：构筑成型（2s）后还要再 60 帧左右才播，断「不足 2s」
  给 ~44 帧；`blueCharge` 消失即复位 `blueVoicePlayed`，提前释放/取消不播。测完语音可直接
  `cancelBlueCharge()` 清场（不要让它走释放，否则会带出 2.5s 演出 + 2s 锁）。
- **音频库**：`AUDIO_TRACKS` 按页面里实际存在的 `<audio>` 过滤；回归页有完整侧栏，应得 9 行。
  点击态用 `toggleAudioClip(key)` 或直接 `row.click()`，断言 `audioPlayCounts[key]` +1 与 `.playing` 类；
  同一时间只播一条的行为由 `playAudioClip` 先暂停其它轨道保证。
- **长时间无量空处**：`longBtn.click()` 切换 `voidLongMode`；打开后保持 void 1 秒：
  领域展开并立即 `audioPlayCounts['void-long']` +1（`audioPlayCounts['void']` 不变），
  但 **8 秒等待内不会开播 cinematic**（`runFrame` 里 `maybeTriggerVoidCinematic` 要等
  `holdMs 1000 + startDelayMs 8000`）。合成时钟下持续 `step(void1, …)` 约 9 秒（~275 帧）才启动长版
  （`voidCinematic.timeline === VOID_CINEMA_LONG`），启动时长语音计数不再增加（不重播）。
  用 `VOID_CINEMA_LONG.endMs`（33800，动画从黑幕算）快进收尾，断言 `endMs > audioMs + 1000`；
  收尾后关掉开关（`resetRealClockFx` 也会把 `voidLongMode` 复位）。
- **前推链**：`scaledOpen1` / `scaledGun1` 的缩放必须逐帧递增且持续 ≥110ms、累计 ≥24% 才会释放；
  中间一帧不涨即断链。写「应该释放」的用例时给足 5 帧以上；写「不该释放」的用例时，
  一个 2~3 帧的尺寸跳变即可复现旧版误触。
- **拇指外弹**：用 `thumbUnder1`（拇指内扣）+ `gun1`（拇指外张）模拟跳变；`thumbLerp1` 做慢速外张的
  反例。跳变必须在 `PURPLE_CAST.snapWindowMs`（500ms）内且 `thumbGapRatio` 增幅 ≥0.15 才发射；
  用例之间重新蓄势要 drain 上一发的 2s 冷却（`step(gun1, 70)` 足够）。
- **赫式释放（甩手 / 收手 / 握拳）**：`gun1` 蓄势通过 `armMs` 后，两帧把 `x` 从 0.5 → 0.56 → 0.68
  （每帧 33ms，速度 ≥1.4 屏宽/秒、合计 ≥0.08 屏宽）即触发 `purpleFling`；`step([], …)` 或
  `step(fist1, …)` 让 `holding` 掉线，宽限 280ms（拇指刚内扣 500ms）后发射——这是「收手即激发」，
  不再走 `cancelPurpleCharge`。握拳判定走 `shape.isFist`（`pinchScore` 只看指尖距离，握拳也会命中，
  所以 `holding` 必须排除）。这些释放会消耗随机语音并推进 `purpleVoiceState` 的反交替记忆，
  后面的固定语音用例要先 `purpleVoiceState.prev/prevPrev = null` 再 `forceVoice()`。
- **茈双语音与悬停爆点**：`Math.random` 在用例里用 `forceVoice(roll, fn)` 临时替换，确定性选到
  短/长语音；断言 `purpleShot.voiceKey`、`impactAtMs == fireMs + PURPLE_VOICES[key].shoutMs`
  （1400 / 2220），并在 1.65s（短版已爆、长版仍在悬停）分别验证小球状态。爆点与冷却都在
  渲染时钟与状态机双挂，快进要同时推进 `nowMs`（`runFrame` 的合成时钟即可）。
- **语音随机不交替**：`pickTechniqueVoice` 的第三个参数 `r` 可直接注入；连抽 `[0, .9, .1, .9]`
  之类序列断言永不出现 A-B-A-B，同时允许 A-A / A-B-B 的连续重复，赫与茈各自独立记忆。
- **术式字幕**：断言走真实函数（`playAudioClip`/`showTechniqueSubtitle`/`subtitleTiming`/
  `cueDomainSubtitleBlackCut`/`startVoidCinematic`），不依赖声音；`play()` 在测试页会被拒绝，但字幕由
  `showTechniqueSubtitle` 直接驱动，所以文案/门控/时长都能断言。`&end=sub&call=<key>` 是字幕截图态，
  `&live=1` 让它走真实定时器并断言排程（`shown/fade/gone` 三时刻，允许 ±1000ms 以吸收后台节流）。
  注意：软件渲染下 CSS 过渡的 `opacity` 会被合成器节流（读到恒 0/跳变），所以「淡出是否平滑」只能靠
  排程断言 + 真机肉眼看，别试图用 `getComputedStyle` 逐帧采样。
- **無量空処开场动画**：`maybeTriggerVoidCinematic` 用合成时钟的 `lastFrameNowMs`，所以
  `step(void1(0.5), …)` 攒够 3 秒就会在 `runFrame` 里自动开播；播报期间 `runFrame` 冻结（镜像
  `onResults`），此时 `step` 不会推进任何手势状态。快进同样直接改 `voidCinematic.startMs` 再
  `updateVoidCinematic(t)`；「结束」也走它（age ≥ `VOID_CINEMA.endMs` 即收尾）。一次保持只播一次，
  重播要先 `step([], 30)` 松手。

### 1.6 视觉演示态

`?logictest=1&end=charge|blue|red|redcast|redburn|purplecharge|purpleburst|void|voidform|voidring|voidclear|voidlong|sub`（加 `&nobanner=1` 可隐藏左上角测试横幅，加 `&noui=1` 可隐藏侧栏与菜单按钮看构图）：

- `charge`：武装苍后把球钉在屏幕中央并轻微摆动（看构筑球 + 尘埃被吸引、绕球）；
- `blue`：触发释放（看屏幕中央蓝爆 + 尘埃炸开）；
- `red`：合成枪形手保持 30 帧（看红场 + 尘埃被排开成净空）；
- `redcast`：触发赫后把激发的相位**钉在 `&age=<ms>`**（默认 170；建议 40 看枪口闪光、
  170 看枪矛出手、330 看锥面扩散）——验证「向前射出、不是炸开」；
- `redburn`：把释放缩没的相位钉在 `&age=<ms>`（默认 200）——验证球在原位缩成一点、瞬间消失，而不是淡回中央；
- `purplecharge`：开启茈模式、合成枪形蓄势，球钉在世界原点轻微摆动（看右上按钮激活 + 小紫球 + 拖尾）；
- `purpleburst`：发射后把爆炸**钉在 94% 剩余时长**（约 100ms 处的早期爆心），避免软件渲染低帧率
  错过 1.6s 的爆炸；按钮冷却环同时保持可见；
- `void`：`forceTechnique('void')` + `updateState('void', true)`，直接展示白环 + 蓝色球壳的领域场
  （不需要摄像头）；
- `voidform`：固定领域场后 `startVoidCinematic`，把相位冻结在「流星成型中」——黑幕 + 1200 条彩色射线
  向心流动（无标题、无按钮）；
- `voidring`：同上门槛，把相位冻结在 4.5s 的「换环中」——星星外溶解淡出、中心淡入 app 自己的
  白环 + 蓝色星云（黑幕上）；
- `voidclear`：把相位冻结在「黑幕已淡出 + 环还没开始收」的时刻——背景透明、白环仍全亮，
  验收主人要求的「黑幕消失、环还在」节拍；
- `voidlong`：直接 `startVoidCinematic(performance.now(), true)`，把相位冻结在长版换环后的
  黑幕保持段——验证 24 秒长黑幕上白环仍亮、bloom 在慢呼吸；
- 截 UI（顶栏/侧栏）时加 `&nobanner=1`：否则左上角的测试横幅会盖住菜单按钮；`&noui=1` 用
  `display:none` 直接藏掉侧栏与菜单按钮（应用里的 clean-mode 已删，别再用那个类）。

演示在真实时钟（`performance.now()`）上跑，但回归本身用合成时钟；驱动里的 `resetRealClockFx()`
会在演示前清掉合成时钟遗留的 `purpleExplosionUntilMs`/震动/冷却，否则 canvas 会被巨大的
`translate` 偏移，截图里的球会跑到屏幕外（排查时踩过）。

### 1.7 無量空処手势的参考视频扫描

临时用与 app 相同参数的 MediaPipe Hands 跑了 `视频/领域展开，无量空处.mp4` 的 6 个清晰帧
（t=5/7/9/11/13/15s），逐帧打印 `fingerGap`、`thumbGapRatio` 和食中指交叉的横向序。结论：

- 食中指交叉**不可靠**：`tipSide/pipSide` 在 -1.87~+0.70 间跳，多帧被模型还原成平行两指；
- 拇指内扣稳定：`thumbGapRatio` 0.375~0.65（全部 <0.75），`fingerGap` 0.016~0.048；
- 因此判定用「两指举起 + 指尖靠近 + 拇指内扣」，与赫枪形的「拇指外张 >0.75」互补。

重扫时建议用临时页 + 视频抽帧 + 相同的 `maxNumHands/modelComplexity/minDetectionConfidence`，
扫完删掉临时文件；不要把视频帧或扫描页留在仓库。

## 2. 视觉验收（Xvfb + 有头 Firefox）

### 2.1 为什么不能用无头

无头 Firefox 建不出 WebGL（"Error creating WebGL context"）。正确姿势：
`xvfb-run` 起虚拟屏 + **有头** Firefox + `gnome-screenshot`。软件渲染（llvmpipe）只有 1~3fps，
所以只能验证「画面对不对」，不能验证「流畅不流畅」。

### 2.2 一次性截图脚本（/tmp 下自建，别放仓库）

```bash
cat > /tmp/ffshot.sh <<'EOF'
#!/bin/bash
# usage: xvfb-run -a -s "-screen 0 1280x900x24" bash /tmp/ffshot.sh <url> <out.png> [wait_seconds]
set -u
URL="$1"; OUT="$2"; WAIT="${3:-6}"
PROFILE=$(mktemp -d /tmp/ffp-XXXXXX)
cat > "$PROFILE/user.js" <<'UJS'
user_pref("webgl.force-enabled", true);
user_pref("webgl.disabled", false);
user_pref("webgl.disable-fail-if-major-performance-caveat", true);
user_pref("gfx.webrender.software", true);
user_pref("layers.acceleration.disabled", true);
user_pref("media.navigator.permission.disabled", true);
user_pref("browser.shell.checkDefaultBrowser", false);
user_pref("browser.translations.enable", false);
user_pref("browser.translations.automaticallyPopup", false);
user_pref("datareporting.policy.dataSubmissionPolicyBypassNotification", true);
user_pref("browser.aboutwelcome.enabled", false);
UJS
export LIBGL_ALWAYS_SOFTWARE=1
firefox --profile "$PROFILE" --new-instance --no-remote "$URL" &
FPID=$!
sleep "$WAIT"
gnome-screenshot -f "$OUT"
kill "$FPID" 2>/dev/null; wait "$FPID" 2>/dev/null
rm -rf "$PROFILE"
EOF
chmod +x /tmp/ffshot.sh
```

调用（等 **20~28s** 让 llvmpipe 把粒子跑起来；机器忙时 18s 可能还在加载）：

```bash
cd /home/lain/sat0ru
python3 tools/serve.py . 8787 &   # 或 systemctl --user start sat0ru
xvfb-run -a -s "-screen 0 1280x900x24" bash /tmp/ffshot.sh \
  "http://127.0.0.1:8787/logic-test.html?logictest=1" /tmp/shot-test.png 22
xvfb-run -a -s "-screen 0 1280x900x24" bash /tmp/ffshot.sh \
  "http://127.0.0.1:8787/logic-test.html?logictest=1&end=charge&nobanner=1" /tmp/shot-charge.png 26
xvfb-run -a -s "-screen 0 1280x900x24" bash /tmp/ffshot.sh \
  "http://127.0.0.1:8787/logic-test.html?logictest=1&end=red&nobanner=1" /tmp/shot-red.png 26
xvfb-run -a -s "-screen 0 1280x900x24" bash /tmp/ffshot.sh \
  "http://127.0.0.1:8787/logic-test.html?logictest=1&end=purplecharge&nobanner=1" /tmp/shot-purplecharge.png 26
xvfb-run -a -s "-screen 0 1280x900x24" bash /tmp/ffshot.sh \
  "http://127.0.0.1:8787/logic-test.html?logictest=1&end=purpleburst&nobanner=1" /tmp/shot-purpleburst.png 26
xvfb-run -a -s "-screen 0 1280x900x24" bash /tmp/ffshot.sh \
  "http://127.0.0.1:8787/logic-test.html?logictest=1&end=void&nobanner=1" /tmp/shot-void.png 26
xvfb-run -a -s "-screen 0 1280x900x24" bash /tmp/ffshot.sh \
  "http://127.0.0.1:8787/logic-test.html?logictest=1&end=voidform&nobanner=1&noui=1" /tmp/shot-voidform.png 36
xvfb-run -a -s "-screen 0 1280x900x24" bash /tmp/ffshot.sh \
  "http://127.0.0.1:8787/logic-test.html?logictest=1&end=voidring&nobanner=1&noui=1" /tmp/shot-voidring.png 36
xvfb-run -a -s "-screen 0 1280x900x24" bash /tmp/ffshot.sh \
  "http://127.0.0.1:8787/logic-test.html?logictest=1&end=voidclear&nobanner=1&noui=1" /tmp/shot-voidclear.png 36
xvfb-run -a -s "-screen 0 1280x900x24" bash /tmp/ffshot.sh \
  "http://127.0.0.1:8787/logic-test.html?logictest=1&end=voidlong&nobanner=1&noui=1" /tmp/shot-voidlong.png 36
```

`nobanner=1` 只影响测试横幅；页面标题仍是 `LOGICTEST PASS`，也可以从窗口标题
（`xwininfo -root -tree`）确认结果。注意新 profile 的首次启动可能弹出翻译/隐私提示页并抢占前台，
用上面的 prefs 关掉；软件渲染下页面载入慢，别急，必要时等到 36s 再截。

### 2.2b 双语欢迎页与英文界面

欢迎页右上角的 **中文 / English** 按钮直接点就能看两种语言。要自动化，用 Chromium + CDP
先把 `sat0ru.language` 写进 localStorage 再刷新（Node 24 自带 `WebSocket`，脚本放 `/tmp`，别进仓库）：

```bash
CHROME=~/.cache/ms-playwright/chromium-1255/chrome-linux64/chrome
"$CHROME" --headless=new --no-sandbox --disable-dev-shm-usage --remote-debugging-port=9333 \
  --use-angle=swiftshader --enable-unsafe-swiftshader --force-device-scale-factor=1 \
  --hide-scrollbars --window-size=1280,900 --user-data-dir=/tmp/sat0ru-cdp-profile \
  "http://127.0.0.1:8787/" &
node /tmp/sat0ru-cdp.mjs   # 里面 Runtime.evaluate 设语言 → Page.reload → Page.captureScreenshot
```

`/tmp/sat0ru-cdp.mjs` 骨架（连接 `http://127.0.0.1:9333/json` 里的 page target，`Runtime.evaluate`
设 `localStorage.setItem('sat0ru.language','en')`，`Page.reload` 后等 9s 再 `Page.captureScreenshot`）。
看三张：欢迎页两张卡片（`Recommended environment` / `Performance notes` 文案与窄屏单列）、
英文教程页四页、英文侧栏（设置/指南/关于）。**技法名与 `#technique-name` 必须仍是繁体中文**；
用作者名/项目链接检查换行。窄屏再补一张 `--window-size=420,900` 的欢迎页，
确认卡片变单列、语言按钮不溢出。

### 2.3 验证「动画真的在动」

静态截图看不出旋绕。方法：间隔 1~2s 截两张图，用 PIL 做像素差：

```bash
python3 -I - <<'EOF'
from PIL import Image, ImageChops
a = Image.open('/tmp/a.png').convert('RGB'); b = Image.open('/tmp/b.png').convert('RGB')
diff = ImageChops.difference(a, b)
print('bbox', diff.getbbox(), 'sum', sum(sum(p) for p in diff.getdata()))
EOF
```

差分为 0 且画面该亮的地方不亮 → 要么 `fieldIdle` 没解除，要么粒子没在跑。

### 2.4 常见坑

- **alert 卡 JS**：无摄像头时 MediaPipe 弹模态框，连定时器都停。测试页已覆写 `alert`；自己写临时页时也要覆写。
- **强杀 Firefox 会弄坏 profile**：每次都 `mktemp -d` 新 profile，别复用。
- **等久一点**：llvmpipe 首帧要几秒，粒子收敛（尘埃吸附/斥开）也是秒级。
- **llvmpipe 的 dt 封顶**：尘埃用真实 dt（封顶 0.1s）做阻尼，低帧率下收敛慢，截图可能看到中间态——这是环境问题，不是代码问题。
- **合成时钟 vs 真实时钟**：回归用合成 `t`（33ms/帧），`animate()` 用 `performance.now()`。
  测试里触发的爆炸/冷却会留下一个远在合成未来的 `purpleExplosionUntilMs`，于是 animate 里的
  `life` 可能 >1，把 renderer canvas 用 `translate` 甩出屏幕（表现为紫球失踪、只剩边缘光）。
  演示前调 `resetRealClockFx()`；自己加演示态时也要先清。
- **冷启动**：先确认没有上次遗留的无头 Chromium/Firefox 在烧 CPU，否则软件渲染页面可能 30s 都加载不完。
- **node 语法检查**：模块脚本要先抽出来再查，直接 `node --check` HTML 不行：
  ```bash
  python3 -I - <<'EOF'
  import re
  html = open('index.html', encoding='utf-8').read()
  m = re.findall(r'<script type="module">(.*?)</script>', html, re.S)
  open('/tmp/sat0ru-check.mjs','w',encoding='utf-8').write(m[-1])
  EOF
  node --check /tmp/sat0ru-check.mjs
  ```

### 2.5 手机排版与假摄像头追踪验证

无头 Chromium（Playwright 缓存里的 `chrome-linux64/chrome`）能开软件 WebGL，适合验窄屏排版：

```bash
CHROME=~/.cache/ms-playwright/chromium-1255/chrome-linux64/chrome
"$CHROME" --headless=new --no-sandbox --disable-dev-shm-usage \
  --use-angle=swiftshader --enable-unsafe-swiftshader --force-device-scale-factor=1 \
  --hide-scrollbars --window-size=420,900 --virtual-time-budget=8000 \
  --screenshot=/tmp/c-phone-intro.png "http://127.0.0.1:8787/"
```

应用本体（logic-test 会自己走完教程，等 45s）：

```bash
"$CHROME" --headless=new --no-sandbox --disable-dev-shm-usage \
  --use-angle=swiftshader --enable-unsafe-swiftshader --force-device-scale-factor=1 \
  --hide-scrollbars --window-size=420,900 --virtual-time-budget=45000 \
  --screenshot=/tmp/c-phone-app.png "http://127.0.0.1:8787/logic-test.html?logictest=1&nobanner=1"
```

验「摄像头能开但没追踪」不需要真机：加
`--use-fake-device-for-media-stream --use-fake-ui-for-media-stream`，用 CDP（`websockets` +
`--remote-debugging-port`）点完教程、点顶部栏「启动」按钮；按钮标签应从「等待追踪」变成「追踪中」，
D 面板里 `camera: tracking frames:N last:...ms err:-` 持续增长。首次要下载/编译约 23MB 模型，
**10s 左右才出第一帧是正常的**；20s 仍无结果看门狗才报「追踪无输出」。

同一假设备还能验 `auto` 的「画面不裁切」（contain）：1400×900 窗口 + 640×480 假流，截图里假设备图案
（含四角时间戳）应完整可见，左右各 100px 页面底色黑边（`containBox = [(W-w)/2, (H-h)/2, w, h]`；
`auto` 下元素盒就是全窗口，`object-fit: contain` 只在盒内信箱化）。手部世界坐标映射 `handPointToWorld` 与该信箱盒一致；
回归已断言这条几何（`hand mapping follows the letterboxed feed`），截图只做肉眼复核。

再验「画面比例」（拍摄栏下拉，三种模式）：
- `auto`：同上，完整信箱化（不裁切）；
- `fill`：假流铺满窗口——4:3 流在 1400×900 里上下被裁，四角时间戳应看不到；
- `16:9` / `1:1` / `9:16`：居中的取景框，框内是**按该比例裁切填满**的画面（不是完整画面装进框），
  框外是页面底色；`9:16` 在横屏应贴满高度、左右留宽边，框内只剩假流的中间窄条；
  粒子/骨架也被裁在框内（`body.void-cinema` 的全屏动画除外），被框切掉的手不会在框外留粒子。
切回 `auto` 恢复完整信箱。回归已断言盒、映射、取景框裁切与拍摄合成跑通（断言 226–235），截图只做肉眼复核。

### 2.6 静态服务器的 gzip 与缓存头

`tools/serve.py` 的压缩/缓存只影响传输，回归里看不到；改了 `serve.py` 或缓存策略后单独验：

```bash
# 文本/模型：有 gzip，Content-Type 正确（注意不能是 "t" 这种被截断的怪值），HTML 为 no-cache
curl -sI -H 'Accept-Encoding: gzip' http://127.0.0.1:8787/ | grep -iE 'content-(type|encoding|length)|cache-control'
# 期望：text/html · Content-Encoding: gzip · Cache-Control: no-cache · Vary: Accept-Encoding

curl -sI -H 'Accept-Encoding: gzip' http://127.0.0.1:8787/vendor/three/build/three.module.js \
  | grep -iE 'content-(type|encoding)|cache-control'
# 期望：text/javascript · gzip · public, max-age=31536000, immutable

curl -sI -H 'Accept-Encoding: gzip' \
  http://127.0.0.1:8787/vendor/mediapipe/hands/hands_solution_packed_assets.data \
  | grep -iE 'content-type|content-encoding|cache-control'
# 期望：application/octet-stream · gzip · immutable（.data 属 COMPRESSIBLE；请求不带 Accept-Encoding 时无 Content-Encoding）

curl -sI http://127.0.0.1:8787/assets/tutorial/blue.webp | grep -iE 'content-type|cache-control'
# 期望：image/webp · immutable（webp 不压缩）
```

重复请求应几乎瞬时（压缩结果在内存 `_cache` 里）；**改了 `serve.py` 要重启服务**
（`systemctl --user restart sat0ru` 或重跑 `python3 tools/serve.py . 8787`），改 `index.html` 不用。

## 3. 交付前验收清单

- [ ] `node --check` 通过
- [ ] 重建 `logic-test.html`，截图确认 `LOGICTEST PASS`（297 项）
- [ ] 动过视觉 → 截 `end=charge` / `end=red` / `end=redcast` / `end=redburn` / `end=purplecharge` / `end=purpleburst` / `end=void` / `end=voidform` / `end=voidring` / `end=voidclear` / `end=voidlong`（或相应态）确认无穿帮
- [ ] 动过顶栏/侧栏 → 确认：闲置时中央只有启动胶囊、有技法时名称白色居中（胶囊向左让位）、菜单按钮开合侧栏、三个小菜单可切换、设置 5 个开关（D/H/V/L/★）可切换、设置底部的**语言行**（中文 / English）可切换且刷新后保持、音频库 9 行可播放/停止、右上提示随「茈」模式变化
- [ ] 动过「茈」开关按钮 → 短按只切换开关、按钮外圈冷却环跟爆点起算；蛋 URL 输入框里打字/粘贴不触发任何快捷键
- [ ] 动过画面比例 / 摄像头层 → §2.5 假摄像头下逐个切 auto/fill/16:9/1:1/9:16 截图：比例框居中、骨架与图案对齐、`fill` 铺满且裁切方向正确、切回 auto 复原
- [ ] 动过顶栏/右侧栏 →「启动」胶囊位于顶栏正中（技法名出现时向右让位）：蓝字描边、无蓝/红填充，只有图标与文字换色（追踪中绿、异常浅红）；点启动后左右两栏自动收起；相机图标可随时开合右侧栏；摄像头下拉框列出设备名、切换按钮在多摄间循环；快门/定时 3·5·10 秒倒计时后自动下载合成 PNG（含骨架与粒子）；未启动时点快门抖动启动按钮
- [ ] 动过中英双语 → 英文下逐个看欢迎页两张卡片、教程四页、设置、指南、关于、自定义无量空处；确认技法名与字幕仍是繁体中文
- [ ] 动过性能相关（fieldIdle、粒子数、DPR）→ D 面板看 fps，至少不劣化
- [ ] 仓库无临时文件（`git status` 干净；`logic-test.html` 保持 untracked）
- [ ] 提交并推送 `mine`（`git push mine final && git push mine final:main`；`origin` 不动），
      汇报：做了什么 / 没动什么 / 风险点
