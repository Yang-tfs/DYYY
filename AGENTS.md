# DYYY AI Agent 提示文档

本项目是基于 Theos/Logos 的抖音 UI 调整 Tweak。

**当前维护状态（重要）**：
- 本仓库是 `Yang-tfs/DYYY`（fork），基于已停更的 `Wtrwx/DYYY` 主线，并**移植了 `huami1314/DYYY`（DYYY3 v3.0.2）针对抖音 41.2.0 的适配**。
- 当前目标版本：**抖音 41.2.0（412021）**；`control`/`DYYYConstants.h` 版本号为 **3.0.2**。
- 仍在维护的工作分支：`sync-v3.0`；`main` 保持同步前的基线。
- 接手过程、移植清单、踩坑记录见 **`MAINTAINING.md`**，改代码前应先读。

回答需求时请以仓库现状为准，不要沿用旧版本描述（如"仅支持 36.5.0"）。

## 工程关键点
- **Hook 入口**：`DYYY.xm` 负责 Feed、浮窗、全局透明度与 Tab Bar 高度等通用 Hook；`DYYYSettings.xm` 负责抖音设置页相关 Hook（`AWESettingBaseViewController`、`AWELeftSideBarWeatherLabel` 等）并构造 DYYY 自定义设置。
- **业务核心**：`DYYYManager` 统一处理媒体下载、批量任务、Live Photo/GIF/WebP 转换及保存流程，内部维护 `NSOperationQueue` 与下载任务/回调映射；`DYYYSettingsHelper` 管理设置依赖、入口查找、用户协议弹窗；`DYYYUtils` 处理 IP 属地、颜色、窗口查找、缓存路径等可复用逻辑。
- **新增功能**：`DYYYLoginBypassManager` / `DYYYLoginBypassHooks.xm` / `DYYYLoginRepairHooks` 管理登录兼容；`DYYYPrivacyRecordUploadGuard` / `DYYYPrivacyHooks.xm` 拦截访客与作品浏览记录。
- **新增界面与显示**：`DYYYFeatureUI` / `DYYYFeatureHooks.xm` 处理应用下载引流和直播伴侣提示；`DYYYHideMessageAndMinePageHooks` 处理消息与我的页隐藏；`DYYYExactInteractionCountHooks` 显示完整互动数；`DYYYRuntimeHookInstaller` 校验运行时 Hook 签名。
- **评论暂停**：`DYYYCommentPlaybackCoordinator.(h/m)` / `DYYYCommentPlaybackHooks.xm` 使用原生评论暂停与恢复状态。
- **评论材质**：`DYYYCommentBlurCoordinator.(h/m)` 跟随实际评论面板管理毛玻璃与开关恢复。
- **全屏布局**：`DYYYFullscreenCoordinator.(h/m)` 协调媒体容器、底栏透明化与评论遮挡；`DYYYFullscreenGeometry.(h/m)` 提供可独立验证的纯几何计算。
  - 「启用首页全屏」的本质：把 `AWEFeedTableView` 高度从 `屏高-底栏` 撑到屏高，并让底栏背景透明（`layoutBottomBar`），使视频铺满。
  - 底栏是否透明由 `layoutRootTabBar` 的 `playback` 判定：需要在 `[self interactions]` 中存在一个 `usesFullscreenLayoutForController == YES` 且可见的控制器。
  - 新增"需要参与全屏"的宿主控制器时，调用 `+[DYYYFullscreenCoordinator registerPlaybackController:]` 登记（参考 `AWELiveNewPreStreamViewController`）。
- **41.x 新增宿主/卡片 hook（41.2.0 适配）**：`AWELiveNewPreStreamViewController`（推荐流直播，底部信息层 `IESLiveStackView` 根容器整体上移）、`AWESpecialCardTemplateLynxViewController`（Lynx 特殊卡片，如团购）、`AWEUserProfileUGCHeaderContributionGuideBannerSectionViewModel`（我的页「真实生活分享计划」横幅）。
- **UI 组件**：所有自定义视图/弹窗（如 `DYYYBottomAlertView`、`DYYYFloatSpeedButton`、`DYYYAboutDialogView` 等）都有 `.h/.m` 配对文件，并在设置控制器中组合使用。
- **模型/数据**：`CityManager` 负责本地城市映射与 GeoNames 查询；GeoNames 结果缓存逻辑在 `DYYYUtils`；`DYYYConstants.h`、`DYYYSettingsHelper` 中定义的 Key 控制远程 ABTest、依赖关系与通知。
- **AwemeHeaders**：项目依赖的抖音私有类、Category 声明、宏定义都集中在 `AwemeHeaders.h` 中，供整个 tweak 引入。

## 类路径速查（按 UI/功能分组）
- **入口 Hook / 控制器**
  - `DYYY.xm`、`DYYYSettings.xm`：全局 Hook、设置页 Hook。
  - `DYYYSettingViewController.(h/m)`：自定义设置主界面。
  - `DYYYSettingsHelper.(h/m)`：设置项依赖、入口、协议弹窗。
- **业务/下载**
  - `DYYYManager.(h/m)`：下载、合成、任务管理、授权。
  - `DYYYDownloadScheduler.(h/m)`：下载并发限制、等待队列与取消调度。
  - `CityManager.(h/m)`：城市映射与 GeoNames 查询。
  - `AWMSafeDispatchTimer.(h/m)`：安全延时定时器。
- **通用工具/常量**
  - `DYYYUtils.(h/m)`：窗口/颜色/路径等工具。
  - `DYYYConstants.h`：Keys、URL、通知名。
- **设置页复用 UI（按交互类型）**
  - 列表/选择：`DYYYKeywordListView.(h/m)`、`DYYYOptionsSelectionView.(h/m)`、`DYYYFilterSettingsView.(h/m)`。
  - 输入/图标配置：`DYYYCustomInputView.(h/m)`、`DYYYIconOptionsDialogView.(h/m)`、`DYYYImagePickerDelegate.(h/m)`、`DYYYBackupPickerDelegate.(h/m)`。
  - 弹窗/提示：`DYYYBottomAlertView.(h/m)`、`DYYYConfirmCloseView.(h/m)`、`DYYYAboutDialogView.(h/m)`、`DYYYToast.(h/m)`。
- **浮窗与快捷操作**
  - 显示协调：`DYYYFloatingButtonCoordinator.(h/m)`，根据实际选中页面、评论、纯净模式与前后台状态统一管理两个悬浮按钮。
  - 漂浮按钮：`DYYYFloatSpeedButton.(h/m)`、`DYYYFloatClearButton.(h/xm)`。
  - 长按/面板：`DYYYLongPressPanel.xm`、`DYYYBottomAlertView.(h/m)`（复用提示）。
- **辅助代理**
  - `DYYYImagePickerDelegate.(h/m)`、`DYYYBackupPickerDelegate.(h/m)`：统一封装系统 Picker 逻辑。
  - `DYYYCustomInputView.(h/m)`：文本输入。
- **ABTest / 远程配置**
  - `DYYYABTestHook.(h/xm)`：抖音 ABTest 注入。
- **全屏 / 布局 / 底栏**
  - `DYYYFullscreenCoordinator.(h/m)`：全屏布局、底栏透明化（`registerPlaybackController:`）、播放器/图片框、评论避让。
  - `DYYYFullscreenGeometry.(h/m)`：纯几何计算（可单测）。
  - `DYYY.xm` 中相关 hook：`AWEFeedTableView`（全屏时表格高度）、`IESLiveStackView`（直播信息层）、`AWELiveNewPreStreamViewController`、`AWESpecialCardTemplateLynxViewController`。
- **维护工具（非 tweak 运行时）**
  - `scripts/fetch-artifact.ps1`：从 GitHub Actions 下载构建产物 dylib 到 `artifacts/dylib/`。
  - `MAINTAINING.md`：接手/移植/踩坑/验证记录（**改代码前必读**）。

(按上述分组定位 `.h/.m/.xm` 文件，可快速找到对应 UI 或业务类。若新增类，请将文件放入同类路径并在这里补充。)

## DYYYManager 与 DYYYUtils 职权边界（必须遵守）
- **DYYYManager（业务编排层）**
  - 负责“业务流程”与“任务生命周期”：下载发起/取消、批量任务、进度聚合、回调分发、相册保存、失败收敛、资源清理。
  - 允许维护业务状态与映射（如 downloadID、batchID、progress/completion 字典）。
  - 可以调用 `DYYYUtils` 完成底层工具能力，但不应在这里堆积与业务无关的通用工具。
- **DYYYUtils（无状态工具层）**
  - 负责可复用的通用能力：窗口/控制器查找、文件与缓存路径、媒体格式识别与转换、视频音频合成辅助、颜色与文本渲染、通用提示封装。
  - 方法应尽量“输入明确、输出明确”，不保存下载任务状态，不承担批量流程编排。
  - 不依赖 `DYYYManager`，保持单向依赖：`DYYYManager -> DYYYUtils`。
- **落点判定规则**
  - 需求涉及任务状态机、重试/取消、批次统计、统一收尾：放 `DYYYManager`。
  - 需求可被多个模块复用，且不需要业务上下文状态：放 `DYYYUtils`。
  - 若同一功能同时包含“流程编排 + 工具细节”，编排留在 `DYYYManager`，细节下沉为 `DYYYUtils` 新方法。
- **禁止项**
  - 禁止在 `DYYYUtils` 新增下载任务字典、批量计数器、业务开关同步逻辑。
  - 禁止在 `DYYYManager` 新增纯 UI 颜色算法、通用视图遍历、与下载/保存无关的杂项工具函数。

## 开发规范
### 1. 头文件管理
1. **所有新增的抖音类/方法声明必须写入 `AwemeHeaders.h`**，保持集中管理，避免在其他文件里散落声明。
2. 自定义 `UIView` Category 或辅助宏同样放在 `AwemeHeaders.h`，必要时按功能分段并维持已有注释风格。
3. 外部库统一通过已有 `AwemeHeaders.h` 或对应 `.h` 引入，避免重复 import。

### 2. 类与函数组织
1. 项目内业务类一律使用 `DYYY` 前缀，并拆分 `.h/.m`；Logos Hook 保持在 `.xm` 文件。
2. **禁止随意添加全局 C 函数**。如需新能力，请优先扩展已有类（`DYYYManager`、`DYYYSettingsHelper`、`DYYYUtils` 等）或创建新的 `DYYYXXX` 类。
3. 使用 `#pragma mark` 分隔方法区域，公开方法在 `.h`，实现细节留在 `.m`。

### 3. Hook 实现
1. 使用 Logos 语法 `%hook/%orig/%new`。对敏感类（如 `AWESettingBaseViewController`）需要在 `dealloc` 中清理 KVO/通知（示例：`DYYYRemoveRemoteConfigObserver`）。
2. Hook 中新增的手势、子视图必须通过 `objc_setAssociatedObject` 或弱引用管理生命周期（天气控件入口即参考）。
3. 所有 UI 写操作必须在主线程 `dispatch_async(dispatch_get_main_queue(), ^{ ... })`，避免阻塞抖音线程。

### 4. 设置/远程配置
1. 开关值均来自 `NSUserDefaults`，统一使用 `DYYYGetBool/DYYYGetString` 等宏或 `DYYYSettingsHelper` 提供的方法。
2. 复杂依赖关系写入 `+[DYYYSettingsHelper settingsDependencyConfig]`，包括 `dependencies/conditionalDependencies/conflicts/mutualExclusions/valueDependencies/synchronizations`。
3. 远程配置与 ABTest 常量统一在 `DYYYConstants.h`（如 `DYYY_DEFAULT_ABTEST_URL`、`DYYY_REMOTE_CONFIG_FLAG_KEY`、`DYYY_REMOTE_CONFIG_CHANGED_NOTIFICATION`）；新增配置时保持命名一致并添加注释。

### 5. 下载与媒体处理
1. 与下载、文件系统相关的逻辑集中在 `DYYYManager`，复用单例属性（下载队列、任务映射等）。新增流程必须复用 `finalizeDownloadWithFileURL:success:` / `finalizeDownloadWithID:success:fileURL:` 一类公共清理方法。
2. 操作 `PHPhotoLibrary` 前必定请求授权并回到主线程触发 UI（参考 `+saveMedia:mediaType:completion:`）。
3. 转码/合成任务使用 `dispatch_queue_t` 或 `NSOperationQueue`，并通过回调通知 UI 层，避免阻塞 Hook。

### 6. UI 与交互
1. 所有弹窗、输入框、选择视图均继承自 `UIView` 或自定义控件，负责自己的布局和动画，控制器或 Hook 仅负责组装。
2. 新的设置项请沿用 AWESetting 模型（`AWESettingSectionModel`、`AWESettingItemModel`）的构造方式，保持 icon/identifier/type 配置完整。
3. Toast、提示统一调用 `DYYYToast` / `DYYYBottomAlertView`，不要直接 `UIAlertController`。

### 7. 资源与缓存
1. `DYYYCustomAssetsDirectory`、`NSCache` 等资源缓存均用 `dispatch_once` 初始化。新增缓存时务必限制容量或提供清理策略。
2. 自定义图片命名遵循 `DYYYCustomIconFileNameForButtonName` 中的映射逻辑，保持文件夹结构一致。

### 8. 代码风格
1. 注释与 UI 文案使用简体中文，文案集中在对应视图或 `DYYYConstants` 中。
2. 常量使用 `static const` 或 `#define`，根据是否需要编译期常量选择，命名与现有风格一致（如 `kDYYYGlobalTransparencyDidChangeNotification`）。
3. 统一 clang 格式：4 空格缩进，`@interface` 属性使用 `nonatomic, strong/assign/copy` 顺序。

### 9. 调试与日志
1. 允许在调试时使用 `NSLog(@"[DYYY] ...")`，发布前要确保不会过度刷屏。
2. 关键路径失败时发送 UI 反馈（`DYYYToast showToast:`）并写 log，保证用户可感知。

### 10. 最终检查
- 新增 Hook 是否受开关保护并能恢复默认行为。
- 是否确保弱引用/通知/定时器释放（`AWMSafeDispatchTimer` 用于延时场景）。
- 所有新增抖音类声明已写入 `AwemeHeaders.h`。
- 是否在对应类/文件中添加函数，并补充必要头文件 import。

## 布局类 Hook 红线（血泪教训，务必遵守）

以下几条都是在抖音 41.2.0 上真实踩过并导致"卡死 / 错位 / 白屏"的：

1. **禁止用窗口坐标算位移。**
   `convertRect:toView:window` + `view.frame` 在滚动容器里不可靠：信息流 cell 的 `contentOffset` 可达数万，且 `frame` 会被自身 transform 污染，逐次累加会把视图算到屏幕外（实测出现过 `y=-18426`）。
   需要位移时用**固定值/原生相对位置**，不要依赖窗口坐标。

2. **禁止在 `layoutSubviews` / `viewDidLayoutSubviews` 里遍历 `visibleCells`。**
   在表格自身布局过程中读取可见 cell 会强制触发布局，形成**布局重入 → 刷视频卡死**。

3. **禁止修改 Lynx 容器（`AWESpecialCardTemplateLynxViewController` 等）的 view 尺寸。**
   改高度会触发 Lynx 重新布局并再次回调 `viewDidLayoutSubviews`，形成**无限循环 → 一遇卡片就卡死**。
   若确需调整占位，只能改**信息流表格高度**（并且要带幂等判断）。

4. **底栏透明化只认已登记的播放控制器。**
   新宿主控制器必须调用 `registerPlaybackController:`，否则底栏保持不透明、内容会被盖住。
   反之，若某类卡片叠加透明底栏后观感差（白字压浅色），**不要**登记它。

5. **任何"改自身/宿主 frame"的 Hook 都要幂等。**
   用 `fabs(当前值 - 目标值) > 0.5` 之类的守卫，避免每次布局都赋值触发下一轮布局。

6. **调试优先看证据，不猜。**
   需要用户提供：截图（先看现象）+ 摇一摇导出的视图树（`设置 → 隐藏设置`… 实际开关为 `DYYYShakeExportViewTree`，导出到剪贴板）。
   视图树的 `frame` 是**相对父视图**的，要逐级累加，且受 transform 影响；不要直接当成屏幕坐标。

## 设置项新增约定

- 设置项统一在 `DYYYSettings.xm` 的对应分类数组里追加字典（`identifier/title/subTitle/detail/cellType/imageName`），identifier 即 `NSUserDefaults` key。
- 分类归属要选对：`messageAndMineSettings` 属于 **隐藏设置 → 消息页与我的页**；`miscellaneousSettings` 属于 **杂项设置**（主页）；以此类推。新增后请在 `MAINTAINING.md` 记录**完整点击路径**。
- 开关默认关闭：除非在 `%ctor` 的 `registerDefaults` 中显式设为 `@YES`，`DYYYGetBool` 未写入时返回 NO。

## 常见工作流示例
1. **新增抖音 UI Hook**
   - 在 `AwemeHeaders.h` 声明目标类/属性。
   - 于 `DYYY.xm` 或 `DYYYSettings.xm` 新增 `%hook`，逻辑用 `NSUserDefaults` 开关控制。
   - 如果需要 UI，则在 `DYYY` 前缀视图中实现并在 Hook 内调用。
2. **扩展设置开关**
   - 在 `DYYYSettingsHelper` 为依赖体系补充 key。
   - 在设置面板中创建 `AWESettingItemModel`，identifier 与 `NSUserDefaults` key 对齐。
   - 按职责边界实现功能：业务流程进 `DYYYManager`，通用无状态能力进 `DYYYUtils`。
3. **新增媒体处理能力**
   - 在 `DYYYManager` 内添加对应实例/类方法，并封装异步流程。
   - 通过现有回调（下载完成、进度回调等）向 UI 传递状态。

## 构建与测试

### 当前实际流程（维护者本机为 Windows，无 Theos）
1. 改完代码后 **push 到 `sync-v3.0`**（该分支已加入 `.github/workflows/build.yml` 的 push 触发列表）。
2. 也可用 GitHub API 触发 `workflow_dispatch`（workflow id 见 `MAINTAINING.md` 的记录）。
3. 等 Actions 出结果：**macOS runner 经常排队超时被 `cancelled`，这不是编译错误**，直接重新触发即可。
4. 构建成功后运行 `scripts/fetch-artifact.ps1` 把 dylib 下载到 `artifacts/dylib/`（该目录已 gitignore），文件名 `DYYY_<版本>_run<run-id>.dylib`，并向用户报告 SHA-256。
5. 历史产物可用 `-RunId <id>` 重新下载（用于回滚到某一版行为）。

### 传统 make 流程（有 macOS + Theos 时）
- 本地验证优先执行 `make clean package`（或至少 `make package`），确认 tweak 能编译并生成 `.deb`。
- 需要安装到设备验证时，执行 `make package INSTALL=1`（依赖 `THEOS_DEVICE_IP` 配置），编译完成后会通过 `after-package` 自动推送并 `dpkg -i`。
- 切换不同包方案（roothide/rootless）时，通过 `make package SCHEME=rootless` 之类的命令指定 `SCHEME`，保持与目标设备一致。
- CI 或无人值守只需运行 `GITHUB_ACTIONS=true make package`，脚本会自动跳过安装并将产物放在 `packages/`。
- 本地机器建议通过 `Makefile.local` 覆盖 `THEOS_DEVICE_IP` 等私有配置，避免直接改主 `Makefile`。
- 每次回答涉及编译/测试的需求前，先说明是否已运行上述 `make` 命令以及结果，避免 AI 漏检构建错误。

## 复查清单（AI 回复前自检）
- 需求涉及的类是否已存在，若无应在 `AwemeHeaders.h` 与对应 `DYYY` 类中创建。
- 逻辑是否保持线程安全（UI→主线程，IO→后台）。
- 是否引用了现有工具（`DYYYUtils`、`DYYYSettingsHelper`、`DYYYToast`），避免重复造轮子。
- 是否描述了用户可见的行为及开关，确保可通过设置界面操作。
- **是否触碰了"布局类 Hook 红线"**（窗口坐标算位移 / 遍历 visibleCells / 改 Lynx 容器尺寸）——任何一条命中都要重新设计。
- 新增/修改的 Hook 是否会周期性重复执行？frame 赋值是否有幂等守卫？
- 新增设置项是否放对了分类？是否已把**完整点击路径**写进 `MAINTAINING.md`？
- 改完是否 push 到 `sync-v3.0`、CI 是否成功、dylib 是否已下载留存并向用户报告路径与 SHA-256？
- 若本次改动推翻了旧方案，是否已在 `MAINTAINING.md` 记录"为什么推翻、踩了什么坑"？

遵循以上约定可以保证 tweak 的 Hook 安全性和可维护性，也方便 AI Agent 在回答问题或生成补丁时保持统一风格。
