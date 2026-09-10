# 3D 魔方 / 五魔方 / 金字塔 / 八面体 / 二十面体

一个纯前端的 3D 魔方，使用 three.js（UMD 全局版，内联于 `index.html`），无需构建步骤，兼容 iOS 全版本与桌面浏览器。支持五种谜题：立方体（2–20 阶）、五魔方 Megaminx（2–10 阶）、金字塔 Pyraminx（3–20 阶）、八面体 Octahedron（2–10 阶）、二十面体 Icosahedron（2–10 阶）。

## 功能

- **多模式**：顶部模式按钮在 **立方体 / 五魔方 / 金字塔 / 八面体 / 二十面体** 之间切换；切换时重建谜题并重置操作记录与计时。八面体额外提供「**类型**」选择器，可在**转面型**（面心轴，单指朝相邻面方向拖动，120°）与**转角型**（顶点轴，朝某个顶点方向拖动，90°）之间切换；二十面体为**转角型**（朝某个顶点方向拖动，转动该顶点尖，单步 72°）。
- **多阶支持**：立方体 2–20 阶、五魔方 2–10 阶、金字塔 3–20 阶、八面体 2–10 阶、二十面体 2–10 阶，阶数可在顶部通过 `−`/`+` 按钮或直接输入数字（回车/失焦生效）切换。
- **转动某一层**：在魔方表面用左键/单指拖动转动对应的一层。
- **旋转视角**：在空白处用左键/单指拖动（四元数 trackball，越过上/下极点也平滑无万向锁）；双指整体拖动同样可旋转视角。
- **缩放**：滚轮或双指捏合缩放。
- **打乱 / 撤销 / 复原**：底部面板按钮。打乱采用动态逻辑（随机轴、随机层含中间层、随机方向）。
- **重置视角**：将相机重置为默认方向并自动适配屏幕（任意阶数/朝向均完整可见）。
- **背景颜色**：底部"背景"按钮内置取色器，实时更改场景背景。
- **拖拽灵敏度统一调节**：底部"灵敏度"按钮弹出对话框，一个滑块统一调节 立方体 / 五魔方 / 金字塔 三种模式的转层触发距离（对应屏幕拖拽距离），设置自动存档。
- **计时与步数**：顶部显示用时与当前步数（操作序列不再在界面上显示，仅内部保存用于撤销 / 重放 / 存档）。
- **进度自动存档 / 恢复**：基于 `localStorage`（key `rubik_state_v1`），自动保存阶数、背景色、步数、用时、历史操作、相机位置与朝向、每个方块的位置/朝向；下次打开自动恢复，并在旋转/切阶/复原/改背景/页面隐藏时落盘。在 App Inventor 的 WebView 中 `localStorage` 失效时，会自动改用 WebViewString 桥接（见下文「在 App Inventor 中使用」）。
- **清除存档**：底部"清除存档"按钮，一键清掉本地进度并恢复到当前模式的默认 3 阶已复原状态（五魔方 3 阶 6 色 / 立方体 3 阶，不弹确认框，适配无法显示 confirm 的预览环境）。

## 使用

直接用浏览器打开 `index.html` 即可，无需本地服务器或依赖安装。

如需通过本地服务器预览：

```bash
# 任选其一
python3 -m http.server 8123
# 然后访问 http://localhost:8123/index.html
```

## 版本

- v2.2.1
  - **修复八面体「类型」选择器无法切换**：v2.2.0 只加了选择器 UI 与状态/重建逻辑，漏挂了 `#octaTurnSwitch` 的点击监听，点「转角/转面」无反应。已补上（作废该模式缓存 → 重建 → 重置进度，并 `fitCamera`/重绘）。
- v2.2.0（八面体双分支 + 转角型层划分修正）
  - **八面体新增「转面 / 转角」分支选择器**：八面体与二十面体的转动都有「转面（轴在面心）/ 转角（轴在顶点）」两种。顶栏在八面体模式下新增「类型」切换：
    - **转面**：4 根面心轴、单步 120°（此前实现，默认分支）。
    - **转角**：3 根顶点轴、单步 **90°**（每个顶点 4 个三角面 → 4 重对称），判定与金字塔同法（朝哪个顶点方向拖就转哪个顶点尖）。
    - 切换分支会作废该模式缓存、重建并清空进度；分支选择持久化（`localStorage` 键 `cube_octa_turn`）。
  - **修正转角型的层划分（同时影响二十面体转角型）**：此前照搬面转向的 `K = floor(N/2)`，只切一半深度，导致每个三角面的等分网格不完整、面心附近挤出细长碎片。现改为转角型切 **`K = N-1`** 刀（沿「顶点 → 相邻顶点平面」按 1/N 等分；顶点切平面投影到面上恰好是「平行于对边」的线），每个三角面都是完整的 **N×N 三角网格**（每面格数 = N²）。
    - 二十面体转角：3 阶每面 9 格 / 180 张贴纸，4 阶 16 格 / 320 张。
    - 八面体转角：3 阶每面 9 格 / 72 张；2 阶每面 4 格（中央倒三角为固定块，不可抓取，点它转视角）。
  - **`isCenter`（不可抓取的固定中心）规则更稳健**：五魔方恒标记；其它模式仅当该格 slab 全 0（真正不可动）才标记——八面体转角 / 二十面体在多数阶数下没有固定中心格，全部可抓取。
- v2.1.2
  - **修复八面体「点在面中心被判为转视角」**：面心块此前被当作固定中心（`isCenter`）排除在层选择之外，点在面中心那一大块会落空成「转视角」。但转面型八面体的面心块其实会随相邻层一起转动、是可动块。现在仅对「面心为固定块」的模式（五魔方 / 二十面体）标记 `isCenter`；八面体面心可正常抓取并转动（含黑缝底衬）。
- v2.1.1
  - **修正八面体旋转判定 + 中间层可转**：八面体是「转面型」（转轴在面心），改为参照金字塔的做法——用拖拽方向与各候选轴在抓取点处的切向速度（`axis × p`）对齐来选轴，并把候选轴限定在「抓取块所在外层 / 中间层」的轴上；同时修正层号：抓取块在该轴 slab=0（中间层）时层号取 0（此前被写成 1，导致**中间层永远转不动**）。
  - **二十面体改为「转角型」**：二十面体与八面体一样有「转面（面心轴）/ 转角（顶点轴）」两种，现采用经典的转角型（Dogic / Impossiball 风格）——12 个顶点两两对跖 → 6 根顶点轴，单步 72°（每个顶点 5 个三角面），与五魔方对偶。切割为「每个三角形面 = 中心块 + 3 个顶点尖」的对称结构；3 阶每面 4 格（20×4 = 80 张贴纸）。判定与金字塔同法（拖拽朝向哪个顶点就转哪个顶点）。转角型不再有「中间固定块」，故不再涂灰。
- v2.1.0（新增两种正多面体）
  - **新增「八面体」与「二十面体」两种模式**（阶数 2–10）。八面体为**转面型**（转轴在面心）：8 个三角面 → 4 根面心轴，单步 120°，3 阶每面 3×3 网格（8×9 = 72 张贴纸）；二十面体为**转角型**（转轴在顶点）：12 顶点 → 6 根顶点轴，单步 72°，3 阶每面中心块 + 3 顶点尖（20×4 = 80 张贴纸）。
    - 实现：复用五魔方（Megaminx）的分层引擎。新增正八面体 / 正二十面体顶点几何生成器（`makeOctahedron` / `makeIcosahedron`，面 = 三个「两两相邻」顶点构成的三角，顶点统一归一到外接球半径 √3），`buildMegaminx` 泛化为按多面体配置（`FT_CFG`：面边数 / 单步转角）与轴类型（面心 / 顶点）构建；`isFaceTurn()` 统一 mega / octa / icosa 的选层、朝向群、面标签、动作表与存档分支。配色 / 外壳 / 层切边界均按多面体自适应。
    - 与既有模式共用：复原判定（每面单色）、颜色矩阵存档 / 恢复、动作码撤销、打乱、拖拽灵敏度、自适应视角全部适用；渲染与判定仍为 mesh 单路径。
- v2.0.2
  - **移除体素 cubie 模式残留，mesh 成为唯一渲染与判定路径**：三种谜题统一基于「贴纸 mesh」几何，清理仍依赖旧体素结构的死代码与不可达分支。转动 / 选层 / 复原 / 颜色矩阵仍为同一套，行为不变。
    - 删除经典立方体判定 `cubeDetermine`（全文件无任何调用点，且读取体素 `cubie.position` 取层）及其唯一使用者 `projectDirToScreen`。
    - `pointerdown` 删除读取 `hit.cubie.quaternion` 的体素 else 分支（射线只在贴纸 mesh 上拾取、命中恒为贴纸，该分支不可达），仅保留 mesh 贴纸路径。
    - `endPointer` 由 `MESH_MODE ? mesh : 经典分支` 收敛为单条 `startLayerRotationMesh(...)`（三种模式的判定现均返回 `{axis, layerCoord, sign}`）。
    - 同步修正指向体素语义的误导注释（颜色矩阵增量更新的 `moved`、操作日志中 `chosen` 的说明）。
- v2.0.1
  - **修复「持久化整体失效（默认 MESH_MODE 下存档丢失）」**：`hasGlobals()` 此前仅判断 `cubies.length` 是否为真来决定能否保存/恢复，而本应用默认 `MESH_MODE`、该模式下 `cubies` 恒为空数组，导致 `hasGlobals` 始终返回 `false`、`saveState`/`saveSoon` 的全部保存被静默拦截（刷新 / 切模式 / 改背景后进度全部丢失、回到复原态）。改为同时判断 `meshStickers`（mesh 模式）与 `cubies`（cubie 模式）任一就绪即可保存/恢复。App Inventor 的 WebViewString 桥接不受影响（仅后端分支，本次未改动）。
- v2.0.0（大版本）
  - **新增「拖拽灵敏度」统一调节**：底栏新增「灵敏度」按钮，点击弹出对话框，用一个滑块**统一调节 立方体 / 五魔方 / 金字塔 三种模式**的转层触发阈值（对应屏幕拖拽距离）。
    - 实现：新增全局灵敏度系数 `DRAG_SENS`（默认 1.0，范围 0.3–3.0）。三种模式的实际判定阈值统一改为 `base / DRAG_SENS`：立方体 `ORDER * DRAG_THRESHOLD / DRAG_SENS`、五魔方 `MEGA_DRAG_THRESHOLD / DRAG_SENS`、金字塔 `PYRA_DRAG_THRESHOLD / DRAG_SENS`。`DRAG_SENS` 越大越灵敏（所需屏幕拖拽越短），越小越稳重（需拖更远）。
    - 交互：对话框含一个滑块（拖动即时生效）、当前倍率显示（如 `×1.50`）、「默认」按钮（一键复位 1.0）、「完成」按钮（或点击遮罩外关闭）。
    - 持久化：灵敏度存入独立 `localStorage` 键 `cube_drag_sens`，重载后自动恢复（App Inventor WebView 下 `localStorage` 不可用时 try 兜底为 1）；操作日志中的 `thr` 同步反映当前灵敏度，便于对照本次转层是否达阈值。
    - 说明：立方体阈值原本已按阶数归一（各阶屏幕手感一致）；五魔方 / 金字塔因采用固定世界阈值，本次仅做统一倍率缩放（跨阶屏幕归一未额外处理，既有的 `0.4` 手感保持不变）。纯交互/手感调节，转动 / 判定 / 复原逻辑不变。
- v1.2.36
  - **五魔方 / 金字塔「纯 mesh」模式（与立方体同框架）**：mega/pyra 的 `?mesh=1` 路径现已与立方体一致——完全抛弃体素 cubie，选层 / 转轴 / 旋转 / 颜色矩阵逻辑均基于贴纸 mesh 几何。构建按「等分点分割」重新实现（不复用 cubie 的凸多面体贴纸几何）：复用 `megaSlabOf`/`pyraSlabOf` 等分点分区得到每个面真实 cell 中心与 `slotFi`/`slotBi`，但贴纸多边形全新生成（五魔=正五边形、金字塔=正三角形，浮于黑色十二面体 / 四面体壳面，留黑缝）。核心函数通用化：`selectMovedMesh`/`meshWriteSticker`/`meshColorMatrix`/`meshPaintFromMatrix` 按 `MODE` 分发；`snapToCanonMesh` 对五魔(72°)/金字塔(120°)改用「朝向群最近元吸附」(`ORIENT_GROUP`) 替代立方体的矩阵四舍五入（否则旋转矩阵元素非整数会被破坏）。拖动判定复用 `megaDetermine`/`pyraDetermine`，仅入口在 `pointerdown` 补 `faceIdx` 与合成 cubie。因旋转 / 选层 / 矩阵 / 吸附与已验证的 cubie 模式**结构同构**（同一套等分点几何、同一套 slab/轴、同一套朝向群），打乱↔逆序↔复原应自洽。「正常」cubie / unified 模式完全不受影响。已知：本机无独立 chromium 内核，headless 自动验证未跑；贴纸半径按面尺度估算（`polyR`：mega=`MEGA_RIN*0.66/ORDER`、pyra=`2*面心距/ORDER*0.9`），视觉大小如需微调改这两处即可；建议浏览器内实拖确认手感。
- v1.2.35
  - **立方体「纯 mesh」模式（已 headless 验证，`?mesh=1` 开启）**：完全抛弃体素 cubie，所有判定与旋转逻辑均基于贴纸 mesh 几何。模型 = 1 个正多边形外壳（整体 `BoxGeometry`，不随层转）+ 6 面各 `ORDER²` 个贴纸 mesh；贴纸多边形由「面内棱边等分点连线精确分割」得到（`inset=0.93` 内缩），浮于壳面。选层 / 转轴 / 判定全走 `mesh` 几何：① 触摸命中贴纸 mesh；② 拖动方向在面内找「最平行边」定转轴（= 面法线，即体心→面心射线）；③ 过选中贴纸中心且⊥转轴的平面切到的贴纸即旋转层；④ 层号 = 中心沿转轴投影，落在标准对称坐标（与 `moveCode` 兼容）。颜色矩阵 `_matrix` 仍为状态真理，复原判定复用 `checkSolvedCube`。当前仅 cube 模式走纯 mesh；mega/pyra 仍走 cubie，后续同框架迁移。「正常」cube 模式（cubie）完全不受影响。拖动转轴 sign 初版用「最平行边」算切向，而该边⊥拖动，致 `drag3D·tangent` 恒为 0、sign 永远 +1（无法反向转层）；已改为用贴纸中心相对体心径向向量 `axis × picked.position` 算切向，并经 headless 验证：前表面拖右→绕 y 轴 +1、拖左→绕 y 轴 -1、向上拖→绕 x 轴 -1（旋转/矩阵/复原管线亦已验证：打乱非复原、逆序转回复原、每面单色）。
- v1.2.34
  - 统一层（Unified Body）轻量渲染推广到五魔方 Megaminx 与金字塔 Pyraminx：`?unified=1` 开启的「单本体壳 + 合并贴纸」路径此前仅立方体可用，现三模式均走该路径。实测 mega/pyra 切换后 `drawCalls=2`、`geometries=2`、`cubeGroup` 下无分散 cubie（普通层为几十~上百个 Mesh），渲染开销与几何体数量降至最低；立方体统一层既有的材质单例复用、几何按阶数缓存等低端机优化一并继承。转动 / 判定 / 复原逻辑不变。
- v1.2.33
  - **修复切换/换色/换模式「卡顿约 1 秒」**：v1.2.26 引入脏标记 + 心跳兜底后，阶数变更、五魔方配色切换、模式切换都是「重建谜题后不主动请求重绘」，画面只能等 `RENDER_HEARTBEAT_MS=1000` 心跳兜底才刷新，表现为操作后要等约 1 秒才更新。根因为 `buildPuzzle()` 的两条路径（缓存换挂 / 全新重建）均未调用 `requestRender()`。现于 `buildPuzzle()` 两分支末尾各补一次 `requestRender()`：因渲染延迟到下一帧，事件处理中置位 `needsRender` 即可让下一帧带着「新几何 + 新相机」立即重绘，彻底不再依赖心跳。该改动同时覆盖阶数/配色/模式三种切换，脏标记省电/省 GPU 的好处（空闲帧仍跳过渲染）保持不变。
- v1.2.32
  - **切换 / 换配色低端机专项优化**：修复「模式切换、五魔方换 6/12 色在低端设备上延迟更严重」的回归。① 立方体统一渲染的贴纸 / 本体材质改为复用单例（`uniStickerMaterial` / `uniBodyMaterial(slot)`），不再每次进 cube 重编译 shader（`disposeUnified` 也不再 dispose 共享材质），消除低端 GPU 反复编译卡顿；② 五魔方几何（`makeDodecahedron` + 面采样 + 凸包切块）与配色无关，按阶数缓存（`megaGeoCache`），换 6/12 色只重跑「第二遍」建 Mesh。实测阶数 5 换配色从约 60ms 降至约 8ms（≈7.5× 提速），cube 重进从 ~3ms 降至 ~0.5ms。转动 / 判定 / 复原逻辑不变。
- v1.2.31
  - 金字塔贴纸缝宽对齐立方体 / 五魔方：`PYRA_STICKER_INSET` 0.88→0.93（贴纸占面 93%、留 7% 黑边），三模式黑边现统一为同款细线观感。
- v1.2.28
  - **三模式贴纸黑边统一细化**：此前三模式贴纸缝宽不一致（立方体 0.86、五魔方比例内缩使中心五边形缝偏宽约 1.7–2.5 倍、金字塔 0.82），逐项收窄、统一为细线。
    - **五魔方固定距离内缩**：贴纸内缩由「按各自尺寸比例」改为「固定世界距离 `MEGA_STICKER_GAP=0.055`」，任意相邻两贴纸黑缝恒为 `2×erode`、处处相等（中心五边形缝不再偏宽）；并新增 `dedupePlanes` 去除「最外层切平面与外壳面重合」产生的重复平面，每个 facelet 不再被画两遍（贴纸数减半、draw call 减半）。
    - **立方体** `stickerGeo` 0.86→0.93，缝宽 `(1-s)×CELL = 0.07`（曾试 0.95 棱线过细、回退定 0.93）。
    - **金字塔** `PYRA_STICKER_INSET` 0.82→0.93，与立方体同占 93%、留 7% 边。
  - 纯视觉调整，转动 / 判定 / 复原逻辑不变。
- v1.2.26
  - **空闲帧不再无谓渲染（脏标记优化）**：主循环引入 `needsRender` 脏标记，仅当发生交互（转视角 / 拖拽 / 缩放 / 键盘 / resize / 背景色）、动画进行中、或程序化状态变更（`buildPuzzle` / `setMode` / `setOrder` / `repaintSolved` / `applyModeState` / `waitRotate` 打乱复原 / `schemeSwitch` 等）时才调用 `renderer.render`，空闲时跳过渲染，节省 GPU / 电量。已覆盖全量画布变更入口：所有事件监听（pointerdown/move/up、wheel、keydown、resize、背景色 `input`）、`waitRotate`（打乱/复原批量转动无动画直改场景）、`applyModeState`（启动早期/异步恢复）、`window load` 二次适配，以及 `visibilitychange` 回到前台（避免离屏清空后黑屏）。初始 `needsRender=true` 保证首帧与恢复态正常绘制。纯性能优化，行为与判定结果不变。
- v1.2.27
  - **主循环心跳兜底重绘（脏标记安全网）**：在 `v1.2.26` 脏标记基础上新增 `RENDER_HEARTBEAT_MS=1000` 心跳——主循环记录上次实际出图时间 `_lastRenderTime`，若距上次渲染已超过 1 秒（`heartbeat = now - _lastRenderTime >= 1000`），无论 `needsRender` 是否为真都强制 `renderer.render` 一次。目的：脏标记的**唯一风险**是「某画布变更点漏接 `requestRender()` → 画面永久冻结」，心跳把最坏情况从「永久」降级为「最多卡约 1 秒后自动自愈」；空闲时每秒仅补 1 帧，GPU 开销可忽略，脏标记省电/省 GPU 的好处基本保留。正常路径（有动画/有变更）仍按需渲染，心跳仅在「长时间没画过」时兜底。纯健壮性优化，行为与判定结果不变。
- v1.2.25
  - **流畅度优化（渲染循环）**：`animate` / `applyView` 每帧 `new` 的临时对象（`Vector3` / `Quaternion`）提升为模块级复用（`_viewOff` / `_qAnim`），消除连续转视角 / 层旋转时的 GC 抖动；旋转动画由「每帧固定比例 `target*0.2`」改为**基于时间步长**（固定 `ROT_MS=90ms`），与刷新率无关——高刷屏不再转得过快、低刷屏（30Hz）不再发拖，手感一致。纯性能优化，行为与判定结果不变。
- v1.2.24
  - **复原判定复用常驻颜色矩阵 `_matrix`，消除每步重复遍历色块**：`checkSolved` 及各模式判定改为直接读取转动时由 `updateMatrixForMoved` 增量维护的 `_matrix`（与快照/存档同源），不再每步遍历全部 cubie×贴纸做 `applyQuaternion` + 面索引 + `Set` 去重。数据来源统一、逻辑更清晰，高阶层数下减少一次 O(块×贴纸) 遍历。纯工程优化，不影响交互手感与判定结果。
- v1.2.23
  - **修复「模式切换时视角被重置」回归**：v1.2.22 引入常驻缓存后，`setMode` 命中缓存（跳过 `applyModeState`）时其无条件调用的 `fitCamera()` 会把相机朝向重置回默认 `CAMERA_DIR`，导致切换模式视角跳回默认。改为 `fitCamera(true)`：保留当前视角朝向、仅按新模式尺寸重算观察距离（**适应屏幕，不重置视角**），与 v1.2.22 之前（由 `applyModeState` 的 `fitCamera(true)` 保留朝向）的行为一致。显式「重置视角」按钮与「清除存档」仍按预期重置朝向，未改动。
- v1.2.22
  - **三种魔方对象常驻内存、模式切换瞬时无卡顿**：`buildPuzzle()` 引入按「模式 + 阶数 + 配色」签名的缓存层（`modeBuilds`）。首次访问某配置才 `new` 几何并涂色、由 `applyModeState` 按存档恢复；再次切回直接 `detachActiveObjects` + `attachEntry` 换挂几何并恢复全套易失全局变量（阶数/配色全局、`_matrix` 颜色矩阵、`history`/`scrambleMoves` 历史步、步数、计时、外壳），**跳过重建与重贴**，消除切模式掉帧。
  - **修复「旧缓存复活」类回归（清除存档 / 阶数变化 / 配色切换）**：缓存引入后，曾访问过的高阶或旧配色会把清除前的打乱态留存内存，导致「清除存档后加阶数」「切回旧阶数/旧配色」时命中旧缓存、显出已清除的进度。新增 `clearPuzzleCacheForMode(mode)` 在 `clearSave()`、`setOrder()`、`schemeSwitch()` 三处均作废该模式名下全部阶数/配色缓存，使同模式内的任意配置变化都重建为全新复原态；跨模式切换（cube/mega/pyra）仍保留各自进度、瞬时常驻（由 `setMode` 的 `snapshotActiveMode` 负责，未改动）。
- v1.2.21
  - 贴纸材质由 `MeshStandardMaterial` 改为 **`MeshLambertMaterial`（纯漫反射、无 specular 高光）**：specular 不乘 albedo、直接往表面叠白光，会把饱和色（尤其黄/橙）冲淡成奶白，是「光照下黄/橙难区分」的真因；去高光后贴纸为真实色，辨识度恢复。灯光强度维持原始值。
  - 五魔方 **6 色方案回退到原始标准色**（白 `#f5f5f5` / 红 `#e53935` / 橙 `#ff6f00` / 黄 `#ffd600` / 绿 `#43a047` / 蓝 `#1e88e5`）：原以为需加大色差（v1.2.20），实测黄/橙难分主要是 specular 发灰所致，去高光后即足够，故回退——原色橙-黄 ΔE76≈59 偏低，但无高光叠加后绿通道差（黄 214 / 橙 111）得以保留，不再发灰。
  - 五魔方 / 金字塔 **块间黑色缝隙消除**：`MEGA_SHRINK` / `PYRA_SHRINK` 由 0.96 改 1.0（不收缩），块间正好贴合、与立方体一致；面内黑线仍由贴纸 `INSET` 提供（同立方体）。
- v1.2.20
  - （⚠ 此版「6 色加大色差」的改色已在 **v1.2.21 回退**为原始标准色；拓扑结论仍成立）五魔方 6 色的**相邻关系与色序无关** —— 枚举 5 种环色的全部 120 种排列，「相邻颜色对」集合完全相同（6 色两两皆相邻，15 对 = C(6,2)）。故无法靠重排色序让相近色不相邻，只能调整色值本身（v1.2.21 改为「改用无高光材质」而非改色值来提升辨识度）。
- v1.2.19
  - 修复「动作码越界导致 `reading 'axis'` 崩溃」：`decodeMove(code)` 在 `code` 超出当前 `(mode, order)` 动作表范围时，`mt.table[code]` 为 `undefined`，再读 `e.axis` 抛错。越界来源有两类——(A) 实时转动中 `moveCode` 失败返回 -1 被 `addHistory` 漏入 `history`；(B) 恢复存档时把旧版本 / 跨阶数残码直接塞进 `history`/`scrambleMoves`。加固共四处：① `decodeMove` 越界/非整数/缺失一律返回 `null`，由调用方丢弃，不再抛错；② `addHistory` 拦截 `moveCode` 返回 -1；③ `undoLast`、`codeLineHTML`/`codeLineText`（操作日志）、`vizMoveMap`（调试面板）对 `null` 安全降级；④ `applyModeState` 恢复时将整数码与 `moveTable().table.length` 比对，越界残码直接丢弃。据此撤销 / 渲染 / 加载存档均不会再因历史动作码越界崩溃。
  - 顺带修复 mega/pyra「切模式 / 刷新后贴图错乱」：此前 `megaPaintFromMatrix`/`pyraPaintFromMatrix` 用 `ch.material.color.set(col)` 就地改色，因 `megaMat` 按颜色缓存共享材质，会污染所有同色贴纸；改为按目标色重新指派 `ch.material = megaMat(col)`（立方体本就独立材质故一直正常）。
- v1.2.18
  - 修复「撤销/返回越过已还原态后计时停死」：`checkSolved` 原先只在判定已还原时调 `stopRun()`，从不重启计时。正向转动因 `startLayerRotation(record=true)` 内已调 `startRun()` 暂时正常，但一旦中途还原过一次（计时被停），后续走撤销路径（`record=false` 不调 `startRun`）回到打乱态时，计时便永远停在停止态。改为 `checkSolved` 返回布尔、由 `finishRotation` 在「未还原且会话仍在进行（`history` 非空）」时重新 `startRun()`；并以 `history.length>0` 区分「会话进行中」与「打乱/恢复」（`history` 已清零或恢复路径显式 `timer.running=false`），避免误启动计时。
  - 新增「防漂移」：每次转动完成（`finishRotation` 动画结束 + `waitRotate` 批量转动）后，把被转动的 cubie 吸附回规范位姿，消除浮点转动的误差累计。位置吸附到最近的 `CANON_POS`（全体 cubie 的 home 位置，在转动群下封闭，故任意合法转动后精确位姿必等于集合中某项）；朝向：立方体把旋转矩阵元素四舍五入到 `{-1,0,1}`（精确对应 24 个合法 90° 朝向），五魔/金字塔吸附到「各面转轴生成的有限旋转群」`ORIENT_GROUP`（建块时 BFS 一次性生成）的最近群元。注意 home 朝向（立方体/五魔/金字塔均为 identity）不等于可达朝向，故明确走「整数矩阵 / 旋转群」而非「home 朝向」吸附路径，否则会把已转出的朝向错误拉回复原朝向。
- v1.2.17
  - **恢复架构校正（以此为准，上一版文档描述有误）**：恢复并非「移除颜色矩阵 + 白块复位 + 重放」。真正被删除的是从矩阵**反推姿态**的 `cubeReader`/`megaReader`/`pyraReader`（O(n²) 慢路径，对 mega/pyra 贴纸重复计数 2×、rotationGroup 算错）；而 `cubeColorMatrix`/`megaColorMatrix`/`pyraColorMatrix`（`saveState` 仍写 `matrix`）、`cubePaintFromMatrix`/`megaPaintFromMatrix`/`pyraPaintFromMatrix`（恢复按矩阵给白色方块贴图）、以及 `buildFaceCells`/`MEGA_FACE_CELLS`/`PYRA_FACE_CELLS`/`cubeCellOf` 配套**全部保留**。`applyModeState` 恢复时直接 `cubePaintFromMatrix(ms.matrix)`（复位到标准位 + 重设贴纸颜色），**不重放历史**（`history`/`scramble` 仅内存重建供本次会话撤销用）。复杂度：立方体 O(方块数)=O(order³)（20 阶 ~8000 块，几毫秒）；五魔/金字塔每个贴纸对 `MEGA_FACE_CELLS[fi]` 做最近邻搜索，最坏 O(方块数×每面 cell)，最大阶仍仅几十毫秒。恢复时间与步数无关、不随阶数爆炸（详见「性能实测」）。
- v1.2.16
  - 层归属改为由 position/quaternion 当场派生，去除 `coords`/`center`/`slabs` 冗余维护：立方体用 `position*2` 得对称整数逻辑坐标，五魔/金字塔用 `initialCenter.applyQuaternion` 算体心再 `megaSlabOf`/`pyraSlabOf` 推层；`selectMoved`/`finishRotation`/`waitRotate` 不再更新这些字段，转动逻辑与朝向/位姿解耦。
- v1.2.15
  - 修复「模式切换 / 刷新不恢复」：mega/pyra 模式下切模式或刷新后状态丢失、停在复原态。根因为早先的「颜色矩阵 reader」恢复子系统对 mega/pyra 贴纸重复计数 2×、rotationGroup 算错，且 cube 20 恢复 ~5.2s 过慢。恢复架构改回「复原态 + 同步重放动作码」：打乱步用新增 `scramble` 整数码数组与用户步 `history` 分开存（撤销边界停在已打乱基准态、不变），矩阵 reader 仅作极旧存档兜底（`applyModeState` 优先重放、失败才退矩阵）。已验证 cube/mega/pyra 三种模式「重放复现实时打乱」与「__rubikRestore 重放存档」物理差异均为 0。（注：该版采用的「重放」恢复在后续版本中又被「颜色矩阵贴图恢复」取代，当前实际恢复路径见 v1.2.17 条目与「性能实测」。）
  - 测试经验（避免把浮点误差当 bug）：魔方位姿比较绝不能用 `toFixed(3)` 字符串相等或裸四元数分量相减——`q` 与 `-q` 表示同一旋转，符号相反时分量差可达 1.618（φ），物理状态一致。须用符号不敏感比较 `min(‖q1−q2‖, ‖q1+q2‖) < 1e-9`。之前误报的「确定性误差 1.618」与「22 步差异」均为此假象，撤销/回放逻辑本身精确无误。
- v1.2.12
  - 移除界面上的「操作记录栏」（底部展示操作序列的 textarea），并修掉高步数下严重的性能问题。实测（3 阶，headless Chromium）：`updateRecordBar()` 每走一步都把**整条历史**重新拼成字符串写进 textarea，单步成本随步数**线性增长**（累计 O(N²)）——单步由 0.547ms（前 1000 步）涨到 9.165ms（末 1000 步），**注入 10000 步耗时 38.8 秒**。拆解确认瓶颈不在 JS（纯字符串构建仅 0.9ms/次），而在把约 3 万字符写入 textarea 触发的重排（10.4ms/次；内容不变时仅 0.7ms，关掉换行也无改善）。修复：删除记录栏 DOM/CSS，`updateRecordBar()` 置为空实现（保留函数以兼容撤销/打乱/复原/恢复等多处调用）。**复测：注入 10000 步 38.8s → 38ms（约 1000 倍），单步降至 0.003ms 且恒定。**
  - 完整历史仍保存在 `history` 中，撤销 / 重放 / 存档 / 恢复功能不受影响（已通过冒烟验证：走子、撤销、重载恢复、按模式切换保留进度、打乱均正常，无页面错误）。
  - 已知剩余成本（本条为 v1.2.12 时的估算，已被后续版本推翻）：当时估算恢复为 O(步数 × 方块数)；但当前实际恢复为「颜色矩阵贴图」——`applyModeState` 用 `cubePaintFromMatrix` 按矩阵贴图到标准位白色方块，**不重放历史**，复杂度 O(方块数)（五魔/金字塔最坏 O(方块数×每面 cell)），与步数无关，详见 v1.2.17 条目与「性能实测」。故该估算不再成立。存档体积随 `history`/`scramble` 动作码线性增长，与阶数无关。
- v1.2.11
  - 存档改为「按魔方类型分槽」：每种魔方（立方体 / 五魔方 / 金字塔）拥有独立的进度状态，切换魔方互不影响，清除存档只影响当前类型。存档容器由 v1 单槽升级为 v2 多槽：`{ v:2, bg(全局共享背景), mode(最后活跃模式), modes:{ cube:{...}, mega:{...}, pyra:{...} } }`，每个模式槽存各自的 `order / history / 步数 / 计时 / 视角`。配套：`saveState` 只覆盖 `modes[MODE]`（其它模式与全局 `bg` 保留）；`setMode` 包装改为「先存当前模式 → 切到目标模式 → 载入其存档（无则复原态）」；`clearSave` 只把 `modes[MODE]` 置空；`peekValidSave` 适配 v2。载入恢复时先恢复「当前模式」槽到内存，避免切模式时把默认复原态写回、覆盖其它模式存档。旧 v1 单槽存档首次保存时自动迁移。`applyRestore` 拆分为 `applyModeState(ms)`（恢复单模式状态）与 `applyRestore(container)`（容器级）。
- v1.2.10
  - 重要经验（两条）：
    1. **四元数 trackball 累积必须每次归一化**：连续拖拽旋转时 `viewQuat` 用 `premultiply` 不断累积，浮点误差会使其逐渐失范（不再是单位四元数）。非单位四元数在 `applyView` 中会让相机偏移向量被悄悄缩放（距离漂移）、并令 `camera.matrixWorld` 带缩放→整个场景被渲染缩放、变形、偏离原点、飞出屏幕。修复：在 `rotateView` 与 `setViewFromCamera` 累积后都 `normalize()`。
    2. **载入后保持姿态做屏幕适应**：部分平台（如 App WebView）初始布局/安全区未就绪，`fitCamera` 在启动时用错误画布尺寸算出的距离会让画布不居中；而旧逻辑 `fitCamera` 会无条件把朝向重置为默认 `CAMERA_DIR`，覆盖掉存档恢复的视角。修复：`fitCamera` 增加 `keepOrientation` 参数（为 `true` 时只按当前真实画布尺寸重算观察距离、保留 `viewQuat` 朝向）；`applyRestore` 改为先恢复相机姿态再 `fitCamera(true)`；并新增 `window.load` 后一次 `fitCamera(true)` 兜底，确保任意平台载入后居中且姿态不变。
- v1.2.9
  - 修复 App（WebView）下「复原态退出再重载（无操作记录）卡顿约 3.6s 无法操作」：`startupRestore` 在 App 环境会轮询 `WebViewString` 等待 App 写入存档，但 `applyRestore` 对「无 history 且无逐块坐标」的复原态存档一律 `return false`，导致轮询跑满 24×150ms=3.6s 才停（有操作记录时因能成功恢复而立即返回，故不卡）。新增 `peekValidSave()`：只要 App 已写入有效存档（即便只是复原态、无记录）即短路停止轮询。浏览器侧行为不变；并顺带避免无记录且阶数≠默认时 3.6s 内被反复 `setOrder` 重建 24 次。
- v1.2.8
  - 双指手势补全旋转：v1.2.7 双指只触发捏合缩放、无法旋转视角。现双指进入手势时记录两指质心，移动时以质心位移驱动 trackball 旋转，叠加上原有的捏合缩放——双指可一边缩放一边转视角；单指/左键空白处拖动旋转不变。
- v1.2.7
  - 视角控制重写为「四元数 trackball」：v1.2.6 在 `OrbitControls` 球坐标上放开极角，但越过极点时 `up=+Y` 与视线平行产生万向锁，表现为「疯狂跳动」。现彻底弃用 `OrbitControls` 的旋转，改用 `viewQuat` 累积相机朝向、`viewDist` 控制距离：空白处/单指绕相机自身右轴与上轴旋转，双指捏合缩放，滚轮缩放。绕相机局部轴累积旋转，任意方向（含越过上/下极点）均平滑无跳变、无万向锁。存档新增相机姿态四元数 `cam.q`（旧存档无 `q` 时回退由位置推算朝向）。
- v1.2.6
  - 视角旋转尝试改为「无限垂直旋转」（`OrbitControls` 放开极角并反向折算折叠）。该方案在极点仍触发万向锁跳动，已被 v1.2.7 的 trackball 方案取代。
- v1.2.5
  - 修复「连续两次打乱后恢复异常」：打乱原先在当前状态上叠加随机步、`history` 又被清空，导致存档只含最后一次打乱、恢复无法复现叠加态。改为打乱前先重置回当前模式的已复原状态，使每次打乱都以复原态为基准（与 v1.2.4 的 scramble 标记配合，恢复按完整历史精确重放）。
- v1.2.4
  - 修复「打乱状态不持久化」：打乱曾清空 `history` 且 `waitRotate` 不记录步骤，导致存档缺失打乱序列、刷新后恢复成已复原状态（异常）。改为打乱每步写入带 `scramble` 标记的 `history`（仅用于持久化重放，不计入步数、不显示在操作记录栏），并在打乱完成后立即落盘；恢复时按含打乱的完整历史重放，状态一致。
- v1.2.1
  - 修复五魔方 `selectMoved` 层号丢失符号（`sign` 因子被误删）导致「抓一面却转对跖面 / 非触摸层」：恢复按转轴方向带符号的层号 `sign * m`，抓某轴对跖端那一面时正确落到对跖端层，不再错转到正端。金字塔轴恒正向，`sign=+1`，行为不变。
- v1.2.2
  - 持久化改进（紧凑存档）：存档只记录「操作历史 + 元信息」（阶数/模式/背景/步数/用时/相机），不再写入每个方块的浮点坐标。恢复时按颜色矩阵贴图重建状态（`saveState` 写 `matrix`，`applyModeState` 用 `cubePaintFromMatrix` 贴图到标准位白色方块），与正式转动逻辑完全一致、无坐标漂移、存档体积更小；旧存档若仍含逐块坐标且矩阵缺失则自动回退到逐块坐标恢复。
- v1.2.3
  - 修复计时持久化：正常运行时 `timer.elapsed` 一直为 0（仅 `stopRun` 才累加进行中这段），原 `saveState` 只存 `timer.elapsed` 导致刷新后计时归零。改为存档时折入 `performance.now() - timer.start` 这段实时计时，恢复后保留已用时间并在下一次操作继续累加。
- v1.2.0
  - 新增金字塔魔方（Pyraminx / 正四面体）：黄底标准配色、顶点轴转动、速度匹配转轴、默认更大显示；标题固定为 3D 魔方；模式按钮金字塔置前；清除存档同步重置视角。
- v1.1.12
  - 五魔方阶数上限由 8 扩大到 10（2–10 阶）
  - 底部安全区适配：底部控制条与浮层加 `safe-area-inset-bottom`，并完善四角圆角避让（`left`/`right`/`bottom`）
  - 五魔方中途切换配色时重置进度（复原 + 清空操作记录 + 步数归零 + 重置计时）
- v1.1.11
  - 清除存档保持当前模式并恢复到该模式默认 3 阶已复原状态（五魔方 3 阶 6 色 / 立方体 3 阶），不再强制切回立方体
  - 五魔方拖动触发阈值 `MEGA_DRAG_THRESHOLD` 由 0.8 调小到 0.4，拖动更跟手（预知距离更短）
- v1.1.9
  - 进度自动存档 / 恢复（`localStorage`），含"清除存档"按钮
  - iOS 安全区适配（`viewport-fit=cover` + `env(safe-area-inset-*)`），顶栏/面板避让刘海与 Home 指示条
  - 阶数选择器单独成行，顶部栏布局调整
  - `fitCamera` 改为实测 UI 真实占高，自动计入安全区，修复底部遮挡
  - 标题版本号由 JS 从 `<meta name="app-version">` 动态渲染
- v1.1.0
  - 新增背景颜色设定
  - 默认视角自适应屏幕，"重置视角"即自适应（修复高阶被截断）
  - 阶数支持直接输入（2–20）
  - 动态打乱逻辑（修复 3 阶以上打乱错误）
  - 黑边底色加深提升网格对比
  - 背景按钮文字居中

## 实现说明

- 单一透视相机（`THREE.PerspectiveCamera`），近大远小效果。
- 每个 cubie 为一个 `BoxGeometry`，表面贴 `PlaneGeometry` 彩色贴纸；贴纸间距露出近黑底色（`0x080808`）形成网格黑边。三模式贴纸黑边由各自统一内缩机制生成、缝宽一致：立方体 `stickerGeo = PlaneGeometry(0.93*CELL)`（贴纸占格 93%，缝 `(1-0.93)*CELL`）；五魔方固定世界距离内缩 `MEGA_STICKER_GAP=0.055`、`dedupePlanes` 去除与外壳面重合的重复切平面（每个 facelet 只画一遍），任意相邻两贴纸缝恒 `2×erode` 处处相等；金字塔比例内缩 `PYRA_STICKER_INSET=0.93`（贴纸占面 93%、留 7% 边）。
- `fitCamera` 动态测量顶部栏与底部面板的真实占高（含安全区），反推相机后退距离，并动态设置 `near/far` 防止高阶被远裁剪面截断。
- 阶数切换时重建魔方并重置记录/计时。
- 切换/换配色做了低端机专项优化：**立方体**统一渲染的贴纸/本体材质改为复用单例（不再每次进 cube 重编译 shader，避免低端 GPU 卡顿）；**五魔方**几何（`makeDodecahedron`+面采样+凸包切块）与配色无关，按阶数缓存，切换 6/12 色只重跑「第二遍」建 Mesh——实测阶数 5 换配色从约 60ms 降至约 8ms（≈7.5× 提速）。
- 存档：独立脚本块包装 `setOrder` / `finishRotation` / `setMode` 在每次变更后落盘（防抖 200ms）。启动 `startupRestore()` 先即时恢复一遍，App Inventor 下再轮询 WebViewString 最多约 3.6s 等待 App 侧写入。**紧凑存档**：`saveState` 写 `matrix`（颜色矩阵快照）+ `history`/`scramble` 动作码 + 元信息，不写逐块浮点坐标；恢复时由 `applyModeState` 用 `cubePaintFromMatrix` 按矩阵贴图到标准位白色方块重建状态（与正式转动数学一致、无漂移、不重放历史），旧存档若含逐块坐标且矩阵缺失则回退到逐块坐标恢复。持久化层（`rawGet/rawSet/rawRemove`）会优先检测 `window.AppInventor`：存在则使用 WebViewString 桥接，否则回退 `localStorage`，业务代码无需区分。

## 性能实测（基准方法与数据）

### 基准方法

在**真实 Chromium** 中跑页面内 JS 计时（headless + SwiftShader 软件渲染），复用本机 `local-toolchain` skill 的启动脚本（已内置正确的 `executablePath`，绕开 Playwright 与已装浏览器版本不匹配的问题）：

```bash
# 1) 起静态服务（端口被占用就换一个；检查占用：lsof -ti:8123）
cd <项目目录> && python3 -m http.server 8123

# 2) 在浏览器中执行页面内 JS，结果以 JSON 打印
NODE=/Users/eliyang/.workbuddy/binaries/node/versions/22.22.2-2/bin/node
$NODE ~/.codebuddy/skills/local-toolchain/scripts/browser_eval.js \
  http://localhost:8123/index.html /tmp/bench.js \
  --wait "typeof cubies !== 'undefined' && cubies.length > 0"
```

- 无头环境**必须**带 `--enable-unsafe-swiftshader`（脚本已内置），否则 three.js/WebGL 初始化异常。
- 传入的 JS 支持 `async`；用 `--wait` 等页面就绪比 `sleep` 可靠。

### 页面内可直接使用的入口（无需改代码）

- 脚本是普通 `<script>`（非 module）：顶层 `function` 声明挂在 `window`，顶层 `let/const`（`cubies`、`MODE`、`ORDER`、`MEGA_ORDER`、`PYRA_ORDER`、`history`）不在 `window` 上，但可按名字**直接访问与赋值**。
- 驱动用：`setMode('cube'|'mega'|'pyra')`、`setOrder(n)`、`buildPuzzle()`、`moveTable()` / `decodeMove(code)` / `waitRotate(axis, layer, sign)`、`window.__rubikSave()` / `window.__rubikRestore()`。
- **坑 1**：`waitRotate(axis, layer, sign, cb)` **传 `cb` 会走 `setTimeout(cb, 30)`**（打乱动画用）。性能计时必须**不传 `cb`** 走同步路径，否则每步凭空 +30ms（1 万步 = 300 秒，完全掩盖真实开销）。
- **坑 2**：`setOrder` 包装的落盘是 `saveSoon()` **防抖 200ms**。测存档体积前必须显式 `window.__rubikSave()`，否则读到的是上一次的旧值。
- 存档 key 是 **`rubik_state_v1`**（容器 `v:2`，三模式分槽，故体积是多槽累计值，单模式体积需取差值）。

### 实测：颜色矩阵贴图恢复（当前方案，v1.2.17 起，ms）

`saveState` 写 `matrix`（`cubeColorMatrix`，存档侧），`applyModeState` 用 `cubePaintFromMatrix` 按矩阵给白色方块贴图（恢复侧，**不重放历史**）。下表为各阶单次存档 / 恢复的平均耗时（30 次取均值，含 5 次预热）：

| 模式 / 阶 | 块数 | 存档 saveMs | 恢复 loadMs |
|---|---|---|---|
| cube 3 | 27 | 0.06 | 0.05 |
| cube 7 | 343 | 0.08 | 0.15 |
| cube 20 | 8000 | 0.42 | **1.22** |
| mega 2 | 62 | 0.04 | 0.09 |
| mega 4 | 242 | 0.22 | 0.38 |
| mega 10 | 1502 | 2.59 | **4.75** |
| pyra 3 | 15 | 0.03 | 0.03 |
| pyra 20 | 1374 | 6.25 | **11.27** |

### 历史实测：无动画同步重放（v1.2.15 曾采用，后弃用，ms）

> 该表为早期「恢复 = 按历史 `waitRotate` 重放」方案的实测，仅作历史对照；当前恢复已改为上表的「矩阵贴图」（更快、且与步数无关）。

| 模式 / 阶 | 块数 | 200 步 | 1000 步 | 3000 步 | 10000 步 | 30000 步 | 每步(稳态) |
|---|---|---|---|---|---|---|---|
| cube 3 | 27 | 3.2 | 5.9 | 8.9 | 19 | 40 | 0.002 |
| cube 7 | 343 | 2.2 | 14.4 | 40.0 | 83 | 263 | 0.008 |
| cube 20 | 8000 | 29.5 | 149.7 | 462.4 | 1048 | 3119 | 0.105 |
| mega 2 | 62 | 1.5 | 5.7 | 12.7 | 31 | 90 | 0.003 |
| mega 4 | 242 | 2.4 | 10.9 | 29.3 | 77 | 244 | 0.008 |
| mega 10 | 1502 | 8.7 | 34.2 | 105.0 | 298 | 860 | 0.030 |
| pyra 3 | 15 | 0.4 | 1.7 | 3.1 | 12 | 27 | 0.001 |
| pyra 20 | 1374 | 6.5 | 27.7 | 72.2 | 196 | 544 | 0.020 |

### 历史实测：颜色矩阵 reader（最早方案，已弃用，ms）

> 从矩阵**反推姿态**的 O(n²) 慢路径（对 mega/pyra 贴纸重复计数 2×、rotationGroup 算错），已被删除。仅留作「为何不用 reader」的对照。

| 模式 / 阶 | 块数 | reader |
|---|---|---|
| cube 3 | 27 | 0.7 |
| cube 7 | 343 | 8.5 |
| cube 20 | 8000 | **5246 / 5444**（两次复现） |
| mega 2 | 62 | 0.6 |
| mega 4 | 242 | 1.6 |
| mega 10 | 1502 | 10.1 |
| pyra 3 | 15 | 0.3 |
| pyra 20 | 1374 | 10.0 |

### 结论

1. **当前恢复（矩阵贴图）与阶数、步数均弱相关、绝对极小**：立方体 O(方块数)=O(order³)，20 阶恢复仅 **1.22ms**；五魔/金字塔每个贴纸对 `MEGA_FACE_CELLS[fi]` 做最近邻搜索（最坏 O(方块数×每面 cell)），最大阶恢复仍仅 **4.75ms（mega 10）/ 11.27ms（pyra 20）**。恢复耗时**与走子步数无关**（不重放），因此对任何实际阶数都是「几到十几毫秒」的近定值，不存在旧 reader 那种 20 阶 5.2 秒的爆炸——即「高阶恢复时间基本是定值」。
2. **历史对照 —— 同步重放（v1.2.15 曾采用）严格线性**：每步成本与步数无关（cube 20 稳态 0.105ms）；但恢复耗时 = 步数 × 每步，单局 300–700 步最坏 ~110ms（cube 20）、多数 < 30ms。相比当前矩阵贴图，重放在长局下反而更慢且随步数增长。
3. **历史对照 —— 颜色矩阵 reader（最早方案）是超线性的**：27 → 343 → 8000 块对应 0.7 → 8.5 → 5444 ms，约 O(n²)。**20 阶立方体恢复一次要 5.2 秒**，故被弃用。
4. **体积是唯一的反向代价，但可忽略**：矩阵体积与阶数/步数无关（各模式固定 0.7 / 2.0 / 17.8 / 1.8 / 3.2 / 19.1 / 0.7 / 20.6 KB），动作码（`history`/`scramble`）线性增长（200 步 0.8KB → 3000 步 12KB → **10000 步 53KB**）。53KB 约占 `localStorage` 5MB 配额的 1%，约 96 万步才写满。
5. 三种方案都要先付 `buildPuzzle` 构造开销（cube 20 108.9ms、mega 10 135.9ms、pyra 20 50.4ms），该成本与恢复策略无关；`reset` 回复原态可忽略（≤1.6ms）。

## 文件结构

- `index.html`：全部 HTML/CSS/JS 与 three.js 库（内联），单文件即可运行。
- `README.md`：本说明文档。

## 在 App Inventor 中使用

App Inventor 的 **WebViewer** 以 `file://` 方式直接打开资源里的 `index.html` 时，Android WebView 上的 `localStorage` 经常被禁用或每次启动清空，导致「进度自动存档」失效。本项目的 `index.html` 已内置兼容：**检测到 `window.AppInventor` 时，自动改用 WebViewString 桥接**，由 App 端负责把状态真正落地到手机存储。

### App 端需要做的三件事

1. **把 `index.html` 放进资源（Assets）**。
2. **Screen1.Initialize**：先把存档读出来喂给 WebViewString，再**显式指定本地页面路径** `file:///android_asset/index.html`（注意必须是完整路径，不能只写 `"index.html"`，否则 WebView 不会按 `file://` 加载资源、持久化桥接也不会生效）：
   ```
   when Screen1.Initialize
     set WebViewer1.WebViewString to
       TinyDB1.GetValue("rubik_state_v1", "")   // 没有存档就给空串
     set WebViewer1.HomeUrl to
       "file:///android_asset/index.html"
   ```
3. **WebViewer1.WebViewStringChange**：页面每次保存都会改写 WebViewString，在此把它写回 TinyDB 即可：
   ```
   when WebViewer1.WebViewStringChange(newString)
     do TinyDB1.StoreValue("rubik_state_v1", newString)
   ```

> 说明：
> - `WebViewString` 只是「字符串通道」，真正的持久化由 App 侧的 **TinyDB**（或你自己的数据库/文件）完成，因此关掉 App 再打开进度仍在。
> - 不必在 `WebViewStringChange` 里再回头 `set WebViewString`，否则会与页面保存互相覆盖；只写入 TinyDB 即可。
> - 页面启动后会轮询 `getWebViewString()` 最多约 3.6 秒，等待 App 在 `Screen.Initialize` 中写入完成，无需额外同步。
> - 同一份 `index.html` 在普通浏览器中仍走 `localStorage`，行为不变。
