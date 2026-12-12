# Web 技术与 Kotlin 混合开发规范

## 1. 总体结论

本项目应采用 **Kotlin 主控 + WebView 页面运行时 + 站点专属 JavaScript/CSS** 的混合架构，而不是在 Kotlin 中模拟浏览器，也不是把应用整体改成 Web App。

| 工作 | 推荐实现位置 |
|---|---|
| Android 生命周期、权限、导航、WebView 创建销毁 | Kotlin / Android |
| Compose 原生工具栏、查询界面和设置 | Kotlin / Compose |
| URL 解析、站点识别、API 结果模型 | Kotlin |
| 页面 DOM 查询、节点可见性、动态内容观察 | JavaScript |
| 文档站点局部样式增强 | CSS |
| 跨站点规则、任务调度、JSON 校验 | Kotlin |
| 官方站点自身搜索 | 优先调用网页现有搜索交互 |
| 页面内容持久缓存 | 后续评估；不默认缓存整页或复制官方文档 |

## 2. 目录与资源组织

站点脚本应放在对应 library 的资源目录中，使用独立文件管理，不要把长脚本拼接在 Kotlin 字符串中：

```text
library/android-api/src/main/resources/dom/
  inspect-page.js
  enhance-page.css
library/java-doc/src/main/resources/dom/
  inspect-page.js
  enhance-page.css
library/kotlin-doc/src/main/resources/dom/
  inspect-page.js
  enhance-page.css
```

如果 Android Gradle Library 对纯资源目录的打包/访问方式不适合当前工程配置，可改用 `src/main/assets/dom/` 或 Android resources，并通过统一的 ScriptRepository 加载。选定一种约定后，所有站点模块保持一致。

脚本命名建议包含职责而非模糊的 `common.js`：

- `inspect-search.js`：只检测搜索控件和状态。
- `extract-api-entry.js`：只提取 API 主体。
- `enhance-reading-layout.css`：只调整阅读布局。
- `observe-dynamic-content.js`：只观察动态 DOM，且可明确停止。

## 3. Kotlin → JavaScript 执行

简单、只需返回单个 JSON 的任务可以通过 WebView 的 `evaluateJavascript` 执行。执行脚本必须：

- 使用应用内受控脚本；
- 检查当前 URL origin 和页面类型；
- 返回可解析的 JSON 字符串；
- 对缺少节点、未知布局和超时提供明确状态；
- 不修改搜索控件或 API 主体；
- 对输入做 JSON 序列化，禁止直接拼接未转义用户字符串。

Kotlin 侧负责把结果交给 JSON decoder。不要把 JS 原始结果直接交给 Compose 作为长期业务模型。

## 4. JavaScript → Kotlin 通信

若任务需要页面主动上报动态变化，可评估 AndroidX WebKit 的消息监听 API（例如受 origin 限制的 WebMessageListener 能力），而不是暴露宽泛的 Java 对象桥。

安全约束：

- 只注册明确的 HTTPS origin 规则。
- 每条消息必须带 `schemaVersion`、`taskId`、`pageUrl` 和 `type`。
- 校验消息长度、字段类型、数组元素数量和 URL origin。
- 不接受网页发来的任意命令名、任意脚本或文件路径。
- 不能因为页面来自官方域名，就信任页面内所有第三方脚本或 iframe。
- 页面导航后使旧 taskId 失效。
- 消息处理不得直接执行高权限应用操作。

推荐消息格式示意：

```json
{
  "schemaVersion": 1,
  "taskId": "page-inspection-001",
  "pageUrl": "https://developer.android.com/reference/...",
  "type": "dom-ready",
  "payload": {
    "pageKind": "api-reference"
  }
}
```

## 5. DOM 读取与 API 信息提取

优先使用结构化 DOM，而不是正则表达式解析 HTML 字符串。HTML 会包含嵌套元素、实体编码、动态节点和代码块；正则适合处理已提取出的简单文本，不适合替代 DOM parser。

建议抽取字段：

- 页面标题与 canonical URL。
- 站点 ID、页面类型、文档版本/平台标记（页面明确提供时）。
- API 全限定名、包/模块名、类/接口/对象/函数名。
- 声明签名、修饰符、泛型、参数、返回类型。
- 描述、参数说明、返回说明、异常说明。
- 继承/实现关系、关联 API 链接、锚点。
- 代码示例及其语言标记。
- 页面更新时间或版本信息（仅当来源页面有明确数据）。

抽取时保留原始展示文本与结构化字段，不要擅自“纠正”官方签名。某站点不提供的字段应为 null/空集合，不要从上下文猜测。

## 6. 搜索能力保护

搜索功能属于站点核心交互，DOM 增强不能使其失效。

每个站点 profile 应明确：

- 搜索框及其祖先容器。
- 搜索提交控件。
- 搜索建议/自动完成容器。
- 搜索结果列表与分页/加载更多入口。
- 搜索路由及 URL 参数规则（经实测确认后）。
- 搜索所需脚本、事件处理和动态状态。

禁止全局隐藏 `form`、`input`、`button`、`nav`、`header`、`aside` 等通用元素。即使需要隐藏某个站点的冗余区域，也必须以站点 profile 中精确选择器为范围，并且在搜索页禁用可能影响搜索的规则。

回归测试必须真实输入关键词并提交，不只是断言搜索框仍存在。

## 7. CSS 增强原则

- 仅使用命名空间化 class，例如 `zs-docquery-*`。
- 尽量使用注入 style sheet 或可移除的 style 节点。
- 所有样式应可通过一个开关关闭。
- 不改变代码字体、字号或颜色语义，除非有明确用户需求。
- 不隐藏可能承载搜索、目录、版本选择、语言切换或 API 继承信息的区域。
- 避免高优先级全局选择器和 `!important` 泛滥。
- 不改变页面布局造成固定定位元素遮挡正文。

## 8. SPA 与动态内容处理

`onPageFinished` 只表示 WebView 收到页面完成回调，不能保证单页应用的异步内容、搜索索引和 API 主体已全部呈现。

可采用以下组合：

1. 页面完成回调后执行轻量 readiness 检查。
2. 等待站点特定的主内容选择器出现。
3. 对有限时长的动态区域使用 MutationObserver。
4. 检测到目标内容后执行一次提取。
5. 超时后返回 `CONTENT_NOT_READY` 或 `UNSUPPORTED_LAYOUT`。
6. 导航、刷新或宿主销毁时取消 observer 与待处理任务。

不要用无限轮询或无边界 MutationObserver；这会造成 CPU/内存占用和重复结果。

## 9. URL 与版本兼容

站点适配器不应假设 URL 永远不变。每个 adapter 应：

- 解析 host、path、query、fragment。
- 对已知页面模式建立测试样例。
- 将选择器与页面类型绑定，而不是散落在多个函数。
- 对未知路径返回 UNKNOWN，不尝试猜测。
- 允许多个 profile 版本并存，只有验证后才切换默认版本。
- 保留原始 URL 和 canonical URL，不能丢失 API 锚点 fragment。

## 10. 失败降级

DOM 提取和样式增强均为可选能力，不是浏览网页的前置条件。

失败状态建议统一为：

- `UNSUPPORTED_SITE`
- `UNSUPPORTED_PAGE`
- `UNSUPPORTED_LAYOUT`
- `CONTENT_NOT_READY`
- `SELECTOR_NOT_FOUND`
- `SCRIPT_EXECUTION_FAILED`
- `RESULT_SCHEMA_INVALID`
- `TASK_CANCELLED`

出现失败时：

1. 不清空网页。
2. 不阻止用户继续原生浏览和使用站点搜索。
3. 清理本次任务注入的临时 observer/style。
4. 记录不含敏感内容的诊断信息。
5. 允许重新执行或回退到纯 WebView 浏览。

## 11. 性能与资源管理

- 避免每次 Compose recomposition 创建新的 WebView。
- WebView 由明确的宿主生命周期管理。
- JS 只提取必要字段，不把整棵 DOM 序列化回 Kotlin。
- 大型代码示例和长正文按需提取，不在首屏无差别扫描。
- 对重复查询使用页面 URL + profile 版本 + task 类型作为缓存键；缓存应设置上限和失效策略。
- 取消旧页面任务，防止快速跳转时堆积。
- 对 WebView provider 版本进行诊断，但不要因单一 provider 版本判断页面数据正确性。

## 12. 实施顺序

1. 稳定 WebView 宿主、导航、安全规则和错误状态。
2. 实现 document-core 的站点/页面/任务/结果协议。
3. 先做只读 DOM inspector，输出页面类型与关键节点，不做清理。
4. 为 Android Developers 建立真实 URL fixture 和搜索回归。
5. 实现 API 结构化提取。
6. 在独立开关下逐条加入 CSS 增强。
7. 复制相同流程到 JavaDoc、KotlinDoc，但每站点独立 profile。
8. 最后再做统一搜索与跨站点查询体验。

**重要：先证明“识别和读取正确”，再做“隐藏和清理”。**
