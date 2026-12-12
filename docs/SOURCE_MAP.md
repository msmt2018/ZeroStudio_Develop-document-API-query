# 源码文件地图

> 本文区分 **当前仓库实际存在的文件** 与 **后续建议新增的文件**。目标路径是架构规划，不代表已经提交。

## 1. 当前仓库结构

```text
.
├── .gitignore
├── LICENSE
├── README.md
├── settings.gradle.kts
├── build.gradle.kts
├── gradle/
│   └── libs.versions.toml
├── application/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       └── java/com/zerostudio/idea/docquery/
│           └── MainActivity.kt
└── docs/
    ├── DEVELOPMENT_ARCHITECTURE.md
    ├── SOURCE_MAP.md
    └── WEB_KOTLIN_INTEGRATION.md
```

## 2. 当前文件职责

| 文件 | 当前职责 | 后续维护注意事项 |
|---|---|---|
| `settings.gradle.kts` | 插件仓库、依赖仓库、根项目名、模块 include | 新模块落地时在这里 include；保持仓库集中管理 |
| `build.gradle.kts` | 根级插件别名声明（apply false） | 不在根脚本重复写模块依赖版本 |
| `gradle/libs.versions.toml` | AGP、Kotlin、Compose、AndroidX WebKit 等版本目录 | 新依赖优先添加 alias，避免散落硬编码版本 |
| `application/build.gradle.kts` | application 插件、namespace、SDK、Java/Kotlin target、Compose 与依赖 | 业务库依赖应通过模块依赖接入；不要把站点解析逻辑堆在此处 |
| `application/src/main/AndroidManifest.xml` | INTERNET 权限、应用标签、启动 Activity 和网络安全基础配置 | 若增加 deep link、provider 或网络配置，需同步评估 exported 与安全规则 |
| `MainActivity.kt` | 当前 Compose 入口、顶部工具栏、WebView 创建/设置、返回导航和销毁 | 目前是基础实现集中点；后续拆出 BrowserHost 后应只保留 Activity 入口和主题挂载 |

## 3. 当前 MainActivity 结构说明

当前文件内主要职责：

- `INITIAL_DOCUMENT_URL`：默认文档首页 URL。
- `MainActivity.onCreate`：设置 Compose 内容。
- `DocumentBrowserScreen`：创建 WebView、设置 WebSettings、配置 WebViewClient/WebChromeClient、加载首页。
- `BackHandler`：当 WebView 有历史记录时执行网页后退。
- `DisposableEffect`：停止加载、解除客户端引用并销毁 WebView。
- `Scaffold/TopAppBar/AndroidView`：构成单工具栏 + 网页主体的最小界面。

当前实现适合第一阶段验证，不适合作为最终扩展点。后续应将 WebView 生命周期、导航决策、站点策略、DOM 任务和 UI 状态拆分，避免 MainActivity 变成数千行控制器。

## 4. 目标源码目录建议

以下目录在相应阶段创建，不要一次性生成空文件占位。

```text
application/src/main/java/com/zerostudio/idea/docquery/
├── MainActivity.kt
├── app/
│   ├── DocQueryApp.kt
│   └── AppTheme.kt
├── browser/
│   ├── BrowserScreen.kt
│   ├── BrowserViewModel.kt
│   ├── BrowserUiState.kt
│   ├── BrowserCommand.kt
│   ├── BrowserHost.kt
│   ├── BrowserWebViewFactory.kt
│   ├── BrowserWebViewClient.kt
│   ├── BrowserWebChromeClient.kt
│   └── BrowserNavigationPolicy.kt
├── dom/
│   ├── DomTaskExecutor.kt
│   ├── DomResultDecoder.kt
│   └── DomScriptRepository.kt
├── query/
│   ├── QueryScreen.kt
│   ├── QueryViewModel.kt
│   └── QueryUiState.kt
└── diagnostics/
    └── WebViewDiagnostics.kt

library/document-core/src/main/kotlin/com/zerostudio/idea/docquery/core/
├── model/
│   ├── DocumentationSite.kt
│   ├── DocumentationPageType.kt
│   ├── ApiEntry.kt
│   ├── ApiMember.kt
│   ├── ApiParameter.kt
│   ├── SearchResult.kt
│   ├── PageProfile.kt
│   └── DomTaskResult.kt
├── url/
│   ├── DocumentationUrl.kt
│   ├── UrlNormalizer.kt
│   └── HostMatcher.kt
├── adapter/
│   ├── DocumentationSiteAdapter.kt
│   └── DocumentationAdapterRegistry.kt
├── dom/
│   ├── DomTask.kt
│   ├── DomTaskRequest.kt
│   └── DomTaskStatus.kt
└── query/
    ├── QueryRequest.kt
    └── QueryResult.kt

library/android-api/src/main/kotlin/com/zerostudio/idea/docquery/android/
├── AndroidDocumentationAdapter.kt
├── AndroidPageProfiles.kt
├── AndroidSelectors.kt
└── AndroidApiExtractor.kt

library/android-api/src/main/resources/dom/
├── android-page-inspector.js
└── android-page-enhancement.css

library/java-doc/src/main/kotlin/com/zerostudio/idea/docquery/java/
├── JavaDocumentationAdapter.kt
├── JavaPageProfiles.kt
├── JavaSelectors.kt
└── JavaApiExtractor.kt

library/java-doc/src/main/resources/dom/
├── java-page-inspector.js
└── java-page-enhancement.css

library/kotlin-doc/src/main/kotlin/com/zerostudio/idea/docquery/kotlin/
├── KotlinDocumentationAdapter.kt
├── KotlinPageProfiles.kt
├── KotlinSelectors.kt
└── KotlinApiExtractor.kt

library/kotlin-doc/src/main/resources/dom/
├── kotlin-page-inspector.js
└── kotlin-page-enhancement.css
```

## 5. 目标文件职责地图

### application

| 文件/目录 | 职责 |
|---|---|
| `app/DocQueryApp.kt` | Compose 应用级入口和全局依赖装配 |
| `app/AppTheme.kt` | Material 3 主题、颜色与排版 |
| `browser/BrowserScreen.kt` | WebView 与 Compose 的 UI 容器，不包含站点 DOM 规则 |
| `browser/BrowserViewModel.kt` | 当前 URL、标题、加载状态、错误和导航状态 |
| `browser/BrowserUiState.kt` | 不可变 UI 状态模型 |
| `browser/BrowserCommand.kt` | UI 到浏览器宿主的命令模型 |
| `browser/BrowserHost.kt` | WebView 宿主协调器，统一导航和页面任务时序 |
| `browser/BrowserWebViewFactory.kt` | 集中创建 WebView 并设置安全选项 |
| `browser/BrowserWebViewClient.kt` | 页面加载回调、重定向和导航事件 |
| `browser/BrowserWebChromeClient.kt` | 标题、进度、权限/窗口回调；默认拒绝不需要的权限 |
| `browser/BrowserNavigationPolicy.kt` | HTTPS、host allowlist、外部链接和拒绝规则 |
| `dom/DomTaskExecutor.kt` | 执行由适配器提供的受控 DOM 任务 |
| `dom/DomResultDecoder.kt` | 校验并解码 JS 返回的 JSON |
| `dom/DomScriptRepository.kt` | 加载应用内版本化 JS/CSS 资源 |
| `query/*` | 查询输入、查询状态和结果呈现 |
| `diagnostics/*` | WebView provider、版本、页面类型、任务耗时等诊断 |

### document-core

| 文件/目录 | 职责 |
|---|---|
| `model/*` | 跨站点统一模型；不包含 WebView 类型 |
| `url/*` | URL 解析、规范化、host 匹配和安全判定 |
| `adapter/*` | 站点适配器协议与注册表 |
| `dom/*` | DOM 任务输入/输出协议和状态码 |
| `query/*` | 查询请求与统一结果模型 |

### 三个站点适配器

每个站点模块只负责该站点的页面结构、URL 模式、选择器、页面类型和抽取逻辑。不得复制 WebView 工厂、通用 URL 解析或通用 JSON 解码器。

- Android API：Android Developers / AndroidX API 页面。
- JavaDoc：Java 官方 API 文档页面及其具体 Javadoc 页面布局。
- KotlinDoc：Kotlin 官方 API Reference 页面布局。

## 6. 测试目录建议

```text
application/src/test/...
application/src/androidTest/...
library/document-core/src/test/...
library/android-api/src/test/...
library/android-api/src/androidTest/...
library/java-doc/src/test/...
library/java-doc/src/androidTest/...
library/kotlin-doc/src/test/...
library/kotlin-doc/src/androidTest/...
```

测试分层：

- JVM 单测：URL、Host、数据模型、JSON 解码、选择器配置版本。
- Android instrumentation：WebView 实际加载、JS 执行、生命周期、导航和消息通道。
- 页面回归：固定代表性 URL，验证搜索、API 主体、锚点和代码块。
- UI 测试：Compose 工具栏、加载错误、返回行为及查询结果状态。

## 7. 文件归属规则

1. Android framework / WebView 生命周期代码放 application。
2. 与 Android 无关的 URL、模型和策略放 document-core。
3. 站点专属 CSS/JS 资源跟随对应 adapter 模块。
4. 不要把网页 DOM 选择器放进 Compose UI 文件。
5. 不要把 WebView 对象放入 ViewModel 或共享数据模型。
6. 不要在每个 adapter 重复定义 API 结果模型。
7. 新增文件必须同步更新本地图谱和对应模块 README（当模块正式创建后）。
