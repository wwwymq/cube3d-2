# 3D 魔方 / 五魔方 / 金字塔

一个纯前端的 3D 魔方，使用 three.js（UMD 全局版，内联于 `index.html`），无需构建步骤，兼容 iOS 全版本与桌面浏览器。支持三种谜题：立方体（2–20 阶）、五魔方 Megaminx（2–10 阶）、金字塔 Pyraminx（3–20 阶）。

## 功能

- **多模式**：顶部模式按钮在 **立方体 / 五魔方 / 金字塔** 之间切换；切换时重建谜题并重置操作记录与计时。
- **多阶支持**：立方体 2–20 阶、五魔方 2–10 阶、金字塔 3–20 阶，阶数可在顶部通过 `−`/`+` 按钮或直接输入数字（回车/失焦生效）切换。
- **转动某一层**：在魔方表面用左键/单指拖动转动对应的一层。
- **旋转视角**：在空白处用左键/单指拖动（四元数 trackball，越过上/下极点也平滑无万向锁）；双指整体拖动同样可旋转视角。
- **缩放**：滚轮或双指捏合缩放。
- **打乱 / 撤销 / 复原**：底部面板按钮。打乱采用动态逻辑（随机轴、随机层含中间层、随机方向）。
- **重置视角**：将相机重置为默认方向并自动适配屏幕（任意阶数/朝向均完整可见）。
- **背景颜色**：底部"背景"按钮内置取色器，实时更改场景背景。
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

- v1.2.12
  - 移除界面上的「操作记录栏」（底部展示操作序列的 textarea），并修掉高步数下严重的性能问题。实测（3 阶，headless Chromium）：`updateRecordBar()` 每走一步都把**整条历史**重新拼成字符串写进 textarea，单步成本随步数**线性增长**（累计 O(N²)）——单步由 0.547ms（前 1000 步）涨到 9.165ms（末 1000 步），**注入 10000 步耗时 38.8 秒**。拆解确认瓶颈不在 JS（纯字符串构建仅 0.9ms/次），而在把约 3 万字符写入 textarea 触发的重排（10.4ms/次；内容不变时仅 0.7ms，关掉换行也无改善）。修复：删除记录栏 DOM/CSS，`updateRecordBar()` 置为空实现（保留函数以兼容撤销/打乱/复原/恢复等多处调用）。**复测：注入 10000 步 38.8s → 38ms（约 1000 倍），单步降至 0.003ms 且恒定。**
  - 完整历史仍保存在 `history` 中，撤销 / 重放 / 存档 / 恢复功能不受影响（已通过冒烟验证：走子、撤销、重载恢复、按模式切换保留进度、打乱均正常，无页面错误）。
  - 已知剩余成本（本次未改动）：载入恢复时的重放为 O(步数 × 方块数)，3 阶万步约 25–30ms，高阶（如 20 阶约 2168 块）同量步数预计达秒级；存档体积随步数线性增长（万步约 576KB），`localStorage` 配额约 5MB，约 8.5 万步会写满。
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
  - 持久化改进（紧凑存档）：存档只记录「操作历史 + 元信息」（阶数/模式/背景/步数/用时/相机），不再写入每个方块的浮点坐标。恢复时按历史用 `waitRotate` 重放重建状态，与正式转动逻辑完全一致、无坐标漂移、存档体积更小；旧存档若仍含逐块坐标且历史缺失则自动回退到逐块坐标恢复。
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
- 每个 cubie 为一个 `BoxGeometry`，表面贴 `PlaneGeometry` 彩色贴纸；贴纸间距露出近黑底色（`0x080808`）形成网格黑边。
- `fitCamera` 动态测量顶部栏与底部面板的真实占高（含安全区），反推相机后退距离，并动态设置 `near/far` 防止高阶被远裁剪面截断。
- 阶数切换时重建魔方并重置记录/计时。
- 存档：独立脚本块包装 `setOrder` / `finishRotation` / `setMode` 在每次变更后落盘（防抖 200ms）。启动 `startupRestore()` 先即时恢复一遍，App Inventor 下再轮询 WebViewString 最多约 3.6s 等待 App 侧写入。**紧凑存档**：只写「操作历史 + 元信息」，不写逐块浮点坐标；恢复时按历史用 `waitRotate` 重放重建状态（与正式转动数学一致、无漂移），旧存档若含逐块坐标且历史缺失则回退到逐块恢复。持久化层（`rawGet/rawSet/rawRemove`）会优先检测 `window.AppInventor`：存在则使用 WebViewString 桥接，否则回退 `localStorage`，业务代码无需区分。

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
