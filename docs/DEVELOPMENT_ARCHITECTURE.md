# 开发架构与技术设计

> 项目：ZeroStudio Develop Document API Query  
> 文档状态：架构基线（当前实现 + 目标设计）  
> 当前开发分支：`feat/application-webview-foundation`

## 1. 项目定位

本项目是一个 Android 原生文档浏览与 API 查询应用，优先使用官方文档作为内容来源：

- Android 平台与 AndroidX：`https://developer.android.com`
- Java API：以官方 Java API/Javadoc 站点为准
- Kotlin API：以 Kotlin 官方 API Reference 为准

应用不是重新实现或镜像整套官方文档，也不应在本地维护一份容易过期的 API 数据库。第一阶段以官方站点 WebView 浏览为基础，后续逐步增加 URL 识别、站点适配、页面结构提取、站内搜索保留、API 条目定位和统一查询结果模型。

核心原则：

1. **官方内容优先**：原始文档仍由官方站点提供，避免复制后产生版本漂移。
2. **Kotlin 主导业务逻辑**：导航、站点识别、策略、状态、缓存元数据、查询模型和测试均由 Kotlin 实现。
3. **Web 技术负责网页语义**：HTML DOM、CSS、页面内 JavaScript、动态渲染和站内搜索仍在 WebView 的网页运行环境中处理。
4. **职责分层**：Compose 不直接承担 DOM 处理；三个站点适配器不各自创建 WebView；页面清理不与 API 提取耦合。
5. **渐进增强**：没有适配器或页面结构不匹配时，必须退回原始网页浏览，不得让清理脚本破坏站点。
6. **可验证**：URL 规则、DOM 选择器、搜索保留、页面导航和提取结果均需要测试与诊断信息。

## 2. 技术栈与职责边界

| 技术 | 主要职责 | 不应承担的职责 |
|---|---|---|
| Kotlin | 应用业务、模型、策略、状态流、解析结果、错误处理 | 直接解析 WebView 内部 DOM 对象 |
| Jetpack Compose + Material 3 | 原生应用壳、工具栏、后续查询结果/设置界面 | 复制网页内容或实现网页 CSS |
| Android WebView | 加载官方站点、执行站点原生 JavaScript、呈现 HTML/CSS | 作为任意 URL 的无约束浏览器 |
| AndroidX WebKit | 新 WebView 能力兼容性检测、安全消息监听等 | 替代 WebView 本身 |
| JavaScript | 在页面上下文中读取 DOM、观察动态内容、执行受控页面增强 | 承载全部应用业务状态或任意远程代码 |
| HTML/CSS | 网页结构识别与局部视觉调整 | 全局删除未知节点 |
| Gradle Version Catalog | 统一依赖与插件版本 | 在各模块重复声明版本 |

### 2.1 为什么采用 Kotlin + Web 技术混合

官方 Android、Java、Kotlin 文档都是网页应用，页面通常包含动态目录、搜索框、异步渲染、锚点、代码示例和站点自身的交互逻辑。Kotlin 适合管理 Android 生命周期、导航、策略和类型安全的数据模型；JavaScript 适合在网页上下文访问真实 DOM。两者通过窄接口协作，避免用 Kotlin 硬解析网页字符串，也避免把整个应用写成网页。

建议边界：

- Kotlin 决定“在哪个站点、何时执行、执行哪一份受控脚本、如何解释结果”。
- JavaScript 只负责“在当前页面读取或轻量调整哪些 DOM 节点”。
- JS 返回结构化 JSON；Kotlin 解码为稳定的数据类。
- WebView 的导航、权限、生命周期和 Compose UI 始终由 Android 层控制。

## 3. 目标模块架构

当前仓库尚处于 application 基础阶段。下列模块是目标拆分，不代表这些目录已经存在。

```text
:application
    Android 应用入口、Compose UI、WebView 容器、导航与生命周期
:library:document-core
    URL/Host 识别、文档站点契约、DOM 任务协议、查询模型、策略注册
:library:android-api
    Android / AndroidX 文档站点适配器
:library:java-doc
    Java API / Javadoc 站点适配器
:library:kotlin-doc
    Kotlin API Reference 站点适配器
```

依赖方向：

```text
application
  ├── document-core
  ├── android-api ─────┐
  ├── java-doc ────────┼──> document-core
  └── kotlin-doc ──────┘
```

约束：

- `document-core` 不依赖具体站点模块。
- 站点适配器依赖 `document-core`，不依赖 application。
- WebView 实例由 application 的浏览器宿主统一持有；适配器只提供站点策略和页面任务。
- 后续若增加独立查询 API，应优先把可纯 Kotlin 测试的逻辑放入 core。
- 不要为了模块数量而提前拆分微型模块；先建立清晰接口，再按真实依赖落地。

## 4. 核心数据流

### 4.1 页面加载与适配

1. 用户打开初始页面或输入/点击一个文档 URL。
2. Kotlin 的 URL 解析器校验 scheme、host 和允许的端口。
3. 导航控制器决定站内 WebView 导航、允许的外部跳转或拒绝。
4. 页面加载完成后，等待站点 DOM 就绪；不能仅把 `onPageFinished` 等同于 SPA 内容已完成。
5. Host Registry 根据最终 URL 选择 Android、Java 或 Kotlin 站点配置。
6. 站点配置声明页面类型、选择器版本、是否支持清理、搜索区域和 API 内容区域。
7. 页面任务执行后回传 JSON 结果。
8. Kotlin 校验版本、页面 URL 和字段，再转换成统一模型。
9. UI 展示结果；若任务失败则保留原始网页并报告非致命错误。

### 4.2 查询流程

```text
QueryRequest
  -> QueryNormalizer
  -> DocumentationTargetResolver
  -> SiteAdapter
  -> WebPageTask
  -> DOM extraction (JavaScript in WebView)
  -> JSON result
  -> Kotlin decoder + validation
  -> ApiEntry / SearchResult
  -> Compose UI
```

查询需要区分两种模式：

- **站内搜索模式**：优先使用官方站点的搜索控件/搜索路由，保留站点已有搜索能力。
- **API 定位模式**：根据 URL、符号名或限定词定位具体 API 页面，再提取标题、包/模块、签名、参数、返回类型、说明、继承关系和锚点。

第一阶段不应假设可以跨站点直接用同一个搜索接口。每个站点的搜索 UI 和索引机制可能不同，先识别并调用官方能力；只有确认有稳定公开接口后，才封装独立搜索客户端。

## 5. document-core 目标契约

建议初期定义以下概念（命名可在实现时调整）：

- `DocumentationSite`：站点 ID、允许的 host、基础 URL、站点类型。
- `DocumentationPageType`：首页、搜索结果、API 详情、指南、未知页面。
- `DocumentationSiteAdapter`：判断 URL 是否匹配、提供页面策略、构造页面任务。
- `PageProfile`：页面类型、选择器版本、内容根节点、保留区域、可选清理规则。
- `DomTask`：只读提取、可逆样式增强或页面状态检测。
- `DomTaskResult`：schemaVersion、当前 URL、页面类型、提取时间、数据和诊断信息。
- `ApiEntry`：统一 API 条目数据。
- `SearchResult`：标题、摘要、目标 URL、面包屑/所属站点等。
- `NavigationDecision`：IN_APP、EXTERNAL、REJECT。

接口草案：

```kotlin
interface DocumentationSiteAdapter {
    val siteId: String
    fun matches(url: Uri): Boolean
    fun resolvePage(url: Uri): DocumentationPageType
    fun profileFor(type: DocumentationPageType): PageProfile?
}

interface DomTask {
    val id: String
    val schemaVersion: Int
    fun buildScript(profile: PageProfile): String
}
```

该草案用于明确职责，不要求在当前提交中提前创建所有接口。

## 6. DOM 清理与网页增强策略

“清理网页”必须定义为按站点、按页面类型执行的可控增强，而不是全局清除网页节点。

### 6.1 必须保留

- 站点搜索输入框、提交按钮、搜索建议和搜索结果。
- 页面导航、面包屑、目录、页内锚点和返回链接。
- API 标题、包名/模块名、类/接口/函数签名。
- 参数、返回值、异常、继承关系、实现关系和注解。
- 代码示例、复制代码按钮、版本提示和平台限定说明。
- 动态加载区域、分页/折叠控件和无障碍语义。
- 页面原有必要脚本及站点运行状态。

### 6.2 可选清理

仅在逐站点验证后，才考虑隐藏重复页眉、营销横幅、非文档推荐卡片、冗余页脚或遮挡阅读的浮层。优先使用 CSS class/attribute 标记并可恢复，不直接删除 DOM 节点。清理配置必须支持关闭。

### 6.3 禁止的粗暴方案

- 不得全局删除所有 `script`、`style`、`link`、`nav` 或 `header`。
- 不得清空 `body` 后重新拼装文档正文。
- 不得通过移除脚本标签宣称撤销已经执行的 JavaScript。
- 不得依赖单一 CSS 选择器覆盖所有站点和所有版本。
- 不得在页面未知或选择器失效时执行破坏性操作。

### 6.4 动态页面与重试

对 SPA 或异步渲染页面：

- 使用 DOM ready、目标节点出现检测和有限超时的组合。
- 对动态变化可用 MutationObserver，但必须在任务结束或页面卸载时断开。
- 防止重复注入：脚本使用明确版本标记或任务 ID。
- 对页面跳转、刷新和跨文档导航取消旧任务。
- 选择器未命中时返回结构化的 `UNSUPPORTED_LAYOUT`，而不是抛出未捕获异常。

## 7. WebView 安全与导航规则

WebView 只用于已知官方文档站点。安全规则应集中在浏览器宿主/导航策略中：

- 默认仅允许 HTTPS。
- 对 host 使用精确 allowlist 或经过审查的子域规则，避免简单字符串后缀匹配错误。
- 拒绝 `file:`、`content:`、`javascript:`、`data:` 等不需要的导航。
- 禁止混合内容、文件访问和不必要的内容访问。
- 默认禁用多窗口和自动弹窗。
- 不暴露通用 `addJavascriptInterface` 对象给网页。
- 若需要 JS→Kotlin 通信，优先评估 AndroidX WebKit 的受限消息监听能力；绑定明确 origin，并验证消息 schema、大小和任务 ID。
- 所有脚本由应用内资源提供并版本控制，不执行从网页下载的任意脚本。
- 对外部链接使用明确的外部打开策略，不允许不受控的 Intent scheme。
- 不记录完整查询中的敏感输入；诊断日志避免保存用户私有内容。

JavaScript 与 DOM Storage 对官方文档站点可能是必要能力，但应持续评估是否可按站点最小化启用。

## 8. Web 与 Kotlin 的通信建议

首选流程：

1. Kotlin 根据站点配置选择一个应用内 JS 资源。
2. Kotlin 使用 WebView/AndroidX WebKit 的受支持 API 执行任务。
3. JS 在页面上下文中检查 URL、页面标记和 DOM 结构。
4. JS 返回 JSON 字符串或通过受限消息通道发送结构化消息。
5. Kotlin 对 JSON 大小、schemaVersion、URL origin、字段类型和数量做校验。
6. Kotlin 将结果转换成数据类，Compose 只消费 Kotlin State/Flow。

建议避免：

- 将复杂 Kotlin 对象直接暴露给网页。
- 让 JS 直接控制 Compose 页面。
- 让网页消息触发任意文件读写、网络请求或应用内部操作。
- 在 WebView 每次页面加载时无条件注入所有站点脚本。

## 9. 状态管理与并发

建议在 application 层使用 ViewModel 管理页面状态，使用 Kotlin Coroutines/Flow 表达异步任务：

- `StateFlow<BrowserUiState>`：当前 URL、标题、加载状态、错误、后退能力。
- `SharedFlow<BrowserEvent>`：一次性导航/提示事件（仅在确有事件流需求时使用）。
- 页面任务使用任务 ID 与当前导航 ID 绑定，旧页面结果不得覆盖新页面。
- WebView API 调用遵循主线程要求；DOM 结果解码可在后台 dispatcher 进行。
- 对同一页面的 DOM 任务做去重或串行化，避免多个任务相互覆盖。
- 页面销毁时取消协程、观察器和未完成任务。

不要把 WebView 本身放入 ViewModel；它有 Context、View 生命周期和主线程约束，应由 UI/宿主持有，ViewModel 只管理可序列化状态和命令。

## 10. 测试策略

### 单元测试

- URL 规范化、host 匹配、scheme 拒绝。
- 页面类型判定。
- JSON schema 解码和缺失字段处理。
- API 条目规范化与去重。
- 站点配置选择器版本映射。

### WebView 集成测试

- 首页加载和站内导航。
- Android/Java/Kotlin 各站点真实页面。
- 搜索框可见、可输入、可提交、结果可打开。
- 目录、锚点、代码示例、复制按钮仍可用。
- 页面加载期间切换 URL，旧任务结果不覆盖新页面。
- 选择器变化、空 DOM、超时、网络错误和重定向。
- 非 HTTPS、未知 host、弹窗和多窗口被正确处理。

### 回归基线

每个站点适配器必须保留未经增强的原始页面截图/行为作为对照。任何 DOM/CSS 变更都要验证“搜索能力未退化”和“API 正文未丢失”。

## 11. 实施阶段

| 阶段 | 目标 | 完成标准 |
|---|---|---|
| 0 | Compose + WebView 基础壳 | 初始官网可加载，最小工具栏，系统返回可用 |
| 1 | 构建与浏览器宿主稳定化 | Wrapper、编译、生命周期、导航策略、加载错误状态 |
| 2 | document-core | URL/Host、页面模型、适配器契约、DOM 任务协议 |
| 3 | Android API 适配 | 页面识别、搜索保留、API 内容提取和回归测试 |
| 4 | JavaDoc 适配 | Java API 页面识别与结构化提取 |
| 5 | KotlinDoc 适配 | Kotlin API Reference 页面识别与结构化提取 |
| 6 | 查询体验 | 统一查询入口、结果展示、历史/收藏（经需求确认后） |
| 7 | 性能与质量 | 缓存策略、可访问性、测试覆盖、诊断和文档完善 |

## 12. 当前实现边界

截至本架构文档编写时，仓库已实现的是 application 基础壳：Compose Material 3、单一 TopAppBar、WebView 加载 Android Developers、基础 WebSettings、安全 scheme 拦截、页面返回和销毁处理。

尚未实现：独立 BrowserHost/ViewModel、站点 allowlist 的完整策略、DOM 注入、搜索适配、API 提取、三个 library 模块、Gradle Wrapper、自动化测试。不得把目标架构误认为已经交付的源码。
