# Skill：移动端链式漏洞挖掘（服务端漏洞 × JSBridge / DeepLink / KRN / TK）

## 0. Skill 定位

本 Skill 用于挖掘和复核一类特殊漏洞：

> 服务端原本看似普通的 XSS、CORS、URL 跳转、CSRF、接口越权等问题，在移动端 App 环境中被 JSBridge、DeepLink、WebView、KRN/RN、TK 动态容器等能力进一步放大，最终形成用户身份继承、Native 能力调用、敏感路由穿透、无感知业务操作、Token 泄露或 App 行为控制。

本 Skill 的目标不是单点找漏洞，而是建立一套固定的链式审计流程：

```text
服务端漏洞 / 外部入口
  ↓
App 外部可达入口：DeepLink / App Links / WebView / RN / TK
  ↓
容器能力：WebView / KRN / RN / TK / Native Router
  ↓
Bridge 能力：request / openUrl / getToken / loadFile / pay / share / location
  ↓
登录态继承：Cookie / Token / SID / 设备公参 / 用户身份
  ↓
敏感 Sink：认证请求、内部路由、本地文件、支付、IM、关注、评论、授权
  ↓
链式放大风险
```

---

## 1. 适用场景

当输入中出现以下任意内容时，启动本 Skill：

- Android / iOS 客户端源码；
- APK / IPA 反编译代码；
- WebView 容器代码；
- JSBridge / Native Bridge 代码；
- DeepLink / URL Scheme / App Links 路由代码；
- KRN / RN / TK Bundle；
- 服务端漏洞线索，例如 XSS、CORS、URL 跳转、CSRF、接口越权；
- 活动页、广告落地页、支付页、IM 页面、直播页、商家后台页面；
- SRC 漏洞线索、疑似误报材料、漏洞复核材料。

---

## 2. 安全边界

本 Skill 只用于授权范围内的安全测试、代码审计、SRC 合规验证和企业内部安全建设。

禁止执行以下行为：

```text
1. 不读取、导出、上传真实用户 Cookie / Token / 隐私文件；
2. 不触发真实支付、关注、评论、授权、下单、删除等有业务影响的操作；
3. 不批量传播 DeepLink 或钓鱼链接；
4. 不绕过授权范围进行公网扫描或未授权 App 攻击；
5. 不使用真实用户数据证明漏洞；
6. 不进行持久化、隐蔽化、对抗检测、绕过封禁等行为。
```

推荐验证方式：

```text
1. 使用测试账号；
2. 使用测试环境；
3. 使用 canary token；
4. 使用无敏感内容的 canary 文件；
5. 只验证方法可达、参数可控、登录态是否自动携带；
6. 对敏感操作只验证到“即将触发”或“参数进入调用链”，不真正执行。
```

---

## 3. 是否需要联动 MCP 工具？

结论：**建议联动 MCP，但不是每一步都必须。**

这个方向的核心难点不是单个漏洞点，而是跨端链路拼接。因此，最好让不同 MCP 工具分别承担不同阶段：

```text
代码检索 MCP：找入口、Bridge、路由、Sink
Browser / Playwright MCP：验证 H5、跳转、XSS、页面加载行为
Burp MCP：观察请求是否自动携带 Cookie / Token / 公参
ADB / Android MCP：验证 DeepLink、Activity、logcat、App 内行为
Frida MCP：动态观察 Bridge 调用、Native 方法入参、鉴权结果
JADX / APKTool / MobSF 工具：静态反编译和移动端攻击面枚举
```

### 3.1 最小 MCP 组合

如果目标有源码，最小组合是：

```text
1. Code Search / Filesystem MCP
2. Browser / Playwright MCP
3. Burp MCP
4. ADB / Android MCP
```

用途：

| MCP | 作用 | 是否必需 |
|---|---|---|
| Code Search / Filesystem MCP | 搜索源码中的 Bridge、DeepLink、WebView、KRN/TK Sink | 强烈建议 |
| Browser / Playwright MCP | 打开 H5 页面、验证跳转链、触发测试页面 | 建议 |
| Burp MCP | 抓包观察 Cookie / Token / 公参是否自动携带 | 强烈建议 |
| ADB / Android MCP | 执行 `am start`、看 logcat、验证 DeepLink 是否外部可达 | 强烈建议 |

### 3.2 无源码场景的 MCP / 工具组合

如果只有 APK / IPA，建议增加：

```text
1. JADX / APKTool / MobSF：反编译与 Manifest 分析
2. ADB / Android MCP：动态启动 DeepLink
3. Burp MCP：代理 App 流量
4. Frida MCP：Hook Bridge / Router / WebView 方法
```

### 3.3 是否必须用 Frida MCP？

不一定。

优先级如下：

```text
源码充足：先静态审计，不急着上 Frida
只有 APK：建议上 Frida 辅助确认
Bridge 鉴权逻辑复杂：建议上 Frida 观察实际调用方、URL、方法名、参数
怀疑误报：建议用 Frida 验证是否真的进入敏感 Sink
```

Frida 只用于授权测试设备和测试账号，不用于绕过风控、对抗检测或窃取真实数据。

---

## 4. 审计总流程

### Step 1：建立外部入口清单

目标是回答：攻击者能从哪里进入 App？

重点入口：

```text
DeepLink / URL Scheme
App Links / Universal Links
WebView Activity
KRN / RN 页面入口
TK / 动态模板入口
广告落地页
IM 分享链接
直播间链接
支付页链接
外部 H5 活动页
```

输出表：

| 类型 | 入口 | 外部可达 | 可控参数 | 目标容器 | 初始风险 |
|---|---|---|---|---|---|
| DeepLink | app://xxx | 是/否 | url/nativeUrl | WebView/KRN | 高/中/低 |
| App Link | https://xxx | 是/否 | redirect | Native Router | 高/中/低 |
| WebView | ActivityName | 是/否 | url | H5 | 高/中/低 |
| KRN | bundleId | 是/否 | props | RN | 高/中/低 |
| TK | templateUrl | 是/否 | JS URL | TK | 高/中/低 |

---

### Step 2：建立 Bridge 能力清单

目标是回答：页面或脚本能调用哪些 Native 能力？

重点能力：

```text
getToken / getSidToken / getCookie
getUserInfo / getDeviceInfo / getAppInfo
request / httpRequest / fetch / upload / download
openUrl / openPage / loadUri / startRouter
readFile / writeFile / loadFile
pay / startPay / cashier
share / scan / location / getLocation
startFaceRecognition / auth / bind / unbind
setCookie / syncCookie
```

输出表：

| 能力 | Bridge 方法 | 调用方限制 | 域名限制 | Path 限制 | 是否带登录态 | 风险 |
|---|---|---|---|---|---|---|
| 获取 Token | getToken | 无/有 | 无/有 | 无/有 | 是 | 高 |
| Native 请求 | request | 无/有 | 无/有 | 无/有 | 是 | 高 |
| 打开页面 | openUrl | 无/有 | 无/有 | 无/有 | 可能 | 中/高 |
| 读取文件 | loadFile | 无/有 | 无/有 | 无/有 | 否 | 高 |
| 支付 | pay | 无/有 | 无/有 | 无/有 | 是 | 高 |

---

### Step 3：建立 Source → Sink 数据流

目标是回答：外部可控参数是否进入了危险 Sink？

重点 Source：

```text
DeepLink Query String
Intent Data
Intent Extra
customAppUri
nativeUrl
targetUrl
redirectUrl
jumpUrl
webUrl
url
bundleId
componentName
degradeWebUrl
templateUrl
initialProps
this.props
route.params
服务端配置
远程 JSON
广告投放配置
活动页配置
```

重点 Sink：

```text
WebView.loadUrl(url)
Intent.parseUri(...)
startActivity(intent)
Kds.invoke(namespace, method, params)
KRNBasic.open(url)
Linking.openURL(url)
KSURCTNetworkInterface.request(...)
fetch(url)
XMLHttpRequest.open(...)
merchant.startRouter({url})
loadFile(path, password)
new Function(...)
eval(...)
CookieManager.setCookie(...)
request.grant(request.getResources())
```

输出格式：

```text
Source: 外部 DeepLink 参数 url
传播路径:
  Activity.getIntent().getData()
  → Router.parse(uri)
  → props.url
  → Kds.invoke("platform", "loadUri", {url})
Sink: Native 打开任意 URL
校验情况: 未发现协议、host、path 白名单
风险结论: 外部 DeepLink 可控制 Native 加载任意页面，存在路由穿透风险
```

---

### Step 4：判断登录态继承

目标是回答：攻击链是否自动携带用户身份？

需要确认：

```text
1. WebView 是否自动注入 Cookie；
2. Native 网络层是否自动附加 Token / SID / 设备公参；
3. RN / KRN 的 request 是否走 Native 网络层；
4. Bridge request 是否默认带登录态；
5. DeepLink 打开的页面是否处于用户已登录 App 环境；
6. CORS 请求是否允许 credentials；
7. 服务 Token 是否可被跨域读取；
8. Cookie 是否被写入攻击者可控域名。
```

验证时禁止读取真实 Token，只验证：

```text
请求是否带测试账号 Cookie；
请求是否带测试 Token；
服务端是否识别为测试账号身份；
canary token 是否被自动附加。
```

---

### Step 5：拼接链式攻击

统一拼链模板：

```text
入口点:
攻击者可控的服务端漏洞 / DeepLink / H5 / URL 跳转 / KRN 参数

第一跳:
进入 App WebView / KRN / TK / Native Router

第二跳:
容器注入 Bridge 或继承登录态

第三跳:
外部参数进入 Native Sink

第四跳:
触发认证请求、敏感路由、本地文件、支付、IM、关注、评论、授权等能力

最终影响:
Token 泄露 / 账号行为控制 / 敏感信息泄露 / 内部路由穿透 / 本地文件读取 / 无感知业务操作
```

---

## 5. 关键攻击面审计

## A. JSBridge / Native Bridge

### A1. 搜索关键词

```text
addJavascriptInterface
@JavascriptInterface
evaluateJavascript
loadUrl("javascript:")
postMessage
messageHandlers
WKScriptMessageHandler
WebViewJavascriptBridge
JSBridge
NativeBridge
YodaBridge
Kds.invoke
callNative
invoke
callHandler
bridge.invoke
window.webkit.messageHandlers
ReactNativeWebView.postMessage
```

### A2. 审计问题

对每个 Bridge 方法回答：

```text
1. 谁能调用？
2. 是否限制域名？
3. 是否限制 path？
4. 是否校验实际调用 frame？
5. iframe 是否能绕过？
6. 是否区分 H5 / RN / TK / Native 内部调用？
7. 是否存在方法级权限？
8. 是否自动携带 Cookie / Token / 公参？
9. 参数是否来自外部？
10. 返回值是否包含敏感信息？
```

### A3. 高危判断

满足任意条件，优先判高危：

```text
任意 H5 可调用 getToken / getCookie / getSidToken
任意 H5 可调用 Native request
任意 H5 可打开内部路由
任意 H5 可读取本地文件
iframe 可绕过主页面域名校验
Bridge 只校验 WebView.getUrl()，不校验实际调用 frame
Bridge 白名单只校验 host，不校验 path
Bridge 方法权限分散在各模块，没有统一鉴权
```

---

## B. WebView 容器

### B1. 搜索关键词

```text
WebView
YodaWebView
X5WebView
WKWebView
UIWebView
WebViewClient
WebChromeClient
shouldOverrideUrlLoading
onPageStarted
onPageFinished
onPermissionRequest
setJavaScriptEnabled
setAllowFileAccess
setAllowUniversalAccessFromFileURLs
setDomStorageEnabled
CookieManager
setCookie
```

### B2. 重点配置

```text
JavaScript 是否开启
file:// 是否可访问
是否允许 file 跨域访问
是否自动注入 Cookie
是否自动注入 Bridge
是否所有域名都注入 Bridge
是否有 WebView 权限自动授权
是否允许任意 URL 加载
是否存在 URL 白名单绕过
```

### B3. 高危代码模式

```java
webSettings.setJavaScriptEnabled(true);
webSettings.setAllowFileAccess(true);
webSettings.setAllowUniversalAccessFromFileURLs(true);
```

```java
public void onPermissionRequest(PermissionRequest request) {
    request.grant(request.getResources());
}
```

```java
CookieManager.getInstance().setCookie(anyUrl, sensitiveCookie);
```

如果上述代码缺少严格域名判断或用户确认，应重点复核。

---

## C. DeepLink / URL Scheme / App Links

### C1. Android 搜索关键词

```text
android.intent.action.VIEW
android.intent.category.BROWSABLE
android:scheme
android:host
android:path
android:exported="true"
getIntent().getData()
Uri.parse
Intent.parseUri
startActivity
startActivityForResult
```

### C2. iOS 搜索关键词

```text
CFBundleURLTypes
CFBundleURLSchemes
LSApplicationQueriesSchemes
application:openURL
continueUserActivity
NSUserActivityTypeBrowsingWeb
WKWebView
```

### C3. 路由关键词

```text
Router
UriRouter
DeepLinkRouter
BusinessRouter
RouteHandler
nativeUrl
targetUrl
redirectUrl
jumpUrl
webUrl
url
uri
customAppUri
fallbackUrl
degradeWebUrl
```

### C4. DeepLink 风险判断

重点确认：

```text
外部 DeepLink 是否可直接打开 WebView；
外部 DeepLink 是否可直接打开 RN / KRN / TK 页面；
外部参数是否可控制内部路由；
外部参数是否可控制目标 Activity；
外部参数是否可控制 templateUrl / Bundle URL；
外部参数是否可触发敏感业务动作；
Intent.parseUri 是否可解析 intent: scheme；
nativeUrl / customAppUri 是否可覆盖原始跳转目标；
白名单是否依赖远程配置且无本地兜底。
```

### C5. 验证命令模板

只在授权测试设备上执行：

```bash
adb shell am start -a android.intent.action.VIEW -d "app://example/path?url=https://canary.example"
```

记录：

```text
1. 是否能被外部启动；
2. 打开的是哪个 Activity；
3. logcat 中路由解析结果；
4. 是否进入 WebView / KRN / TK；
5. 参数是否原样传递；
6. 是否触发敏感方法。
```

---

## D. KRN / RN / TK 动态容器

### D1. 搜索关键词

```text
React Native
KRN
KDS
TK
Tachikoma
bundleId
componentName
initialProps
props
degradeWebUrl
templateUrl
loadBundle
loadScript
new Function
eval
Function(
JSON.parse
decodeURIComponent
Kds.invoke
NativeModules
Linking.openURL
fetch
XMLHttpRequest
Image.source
Video.source
loadFile
TKNetwork
```

### D2. 高危 Sink

```text
Kds.invoke("platform", "loadUri", ...)
KRNBasic.open(url)
Linking.openURL(url)
NativeModules.xxx.open(url)
KSURCTNetworkInterface.request(...)
fetch(url)
XMLHttpRequest.open(...)
Image.source({ uri: url })
Video.source({ uri: url })
merchant.startRouter({ url })
merchant.loadUrlOnNewMerchantPage(url)
loadFile(path, password)
new Function(...)
eval(...)
JSON.parse(props.xxx)
decodeURIComponent(props.xxx)
```

### D3. 危险模式

```js
new Function("return " + userInput)()
```

```js
eval(userInput)
```

```js
JSON.parse(this.props.config)
```

```js
Kds.invoke("platform", "loadUri", {
  url: this.props.url
})
```

```js
request({
  url: this.props.url,
  method: "GET"
})
```

```js
loadFile(this.props.path, this.props.password)
```

### D4. 高危判断

如果满足以下条件，可初步判定为高危线索：

```text
Source 来自 DeepLink / 外部参数 / 远程配置；
Sink 是 openURL / request / loadFile / eval / new Function / Bridge invoke；
中间无协议限制、host 限制、path 限制、业务权限校验；
请求或页面加载自动继承用户登录态。
```

---

## 6. 服务端漏洞如何联动移动端放大

## A. XSS 放大判断

普通 XSS 需要继续判断：

```text
1. 页面是否可能在 App WebView 中打开？
2. WebView 是否注入 Bridge？
3. 当前域名是否在 Bridge 白名单？
4. iframe 是否也能调用 Bridge？
5. XSS 能否调用 request / getToken / openPage / loadUri？
6. 是否自动携带 Cookie / Token？
7. 是否能打开 DeepLink / KRN / TK？
```

结论模板：

```text
该 XSS 不应仅按普通 Web XSS 定级。
如果页面可在 App WebView 中打开，且 WebView 注入 Bridge，则攻击者可通过 XSS 调用 Native 能力，危害从 Cookie 窃取升级为 App 行为控制。
```

---

## B. URL 跳转放大判断

普通 URL Redirect 需要继续判断：

```text
1. 是否能跳到 app:// / kwai:// / intent://？
2. 是否能跳到 WebView 容器页？
3. 是否能跳到 RN / KRN / TK 容器？
4. 是否能控制 templateUrl / degradeWebUrl / nativeUrl？
5. 是否能绕过白名单？
6. 是否能触发自动业务动作？
```

高危链：

```text
URL Redirect
  ↓
DeepLink
  ↓
内部路由
  ↓
WebView / RN / TK
  ↓
Bridge / Native 能力
```

---

## C. CORS 放大判断

检查：

```text
Access-Control-Allow-Origin 是否信任业务开放平台域名；
Access-Control-Allow-Credentials 是否为 true；
开放平台域名是否允许普通用户发布页面；
返回内容是否包含 serviceToken / sidToken / userId / did；
是否能在 App WebView 中加载并继承登录态。
```

高危链：

```text
开放平台存储型 XSS
  ↓
向认证中心发起 credentialed CORS 请求
  ↓
读取测试 serviceToken / 用户标识
  ↓
通过 App WebView 展示或进入后续业务请求
```

---

## D. CSRF / DeepLink 无感知操作

检查：

```text
DeepLink 是否自动继承登录态；
是否无弹窗确认；
是否能自动关注、评论、支付、授权、绑定、解绑、修改资料；
是否能通过私信、群聊、短信传播；
是否有二次确认或手势确认。
```

判断：

```text
如果用户只需点击链接，App 即以用户身份执行敏感操作，且无二次确认，可视为移动端 CSRF / 无感知操作风险。
```

---

## 7. MCP 联动工作流

## 7.1 静态审计工作流

使用：Code Search / Filesystem MCP + JADX / APKTool / MobSF

```text
1. 枚举 Manifest 中 exported + BROWSABLE 组件；
2. 搜索 DeepLink 路由入口；
3. 搜索 WebView.loadUrl；
4. 搜索 addJavascriptInterface / JSBridge；
5. 搜索 Kds.invoke / NativeModules / Linking.openURL；
6. 搜索 eval / new Function / templateUrl / degradeWebUrl；
7. 生成入口清单、能力清单、Source-Sink 清单。
```

输出：

```text
入口清单
Bridge 能力清单
Source → Sink 数据流
疑似链式漏洞列表
误报待验证点
```

---

## 7.2 动态验证工作流

使用：ADB / Android MCP + Burp MCP + Browser / Playwright MCP

```text
1. 使用 Browser 打开测试 H5 / canary 页面；
2. 使用 ADB 启动 DeepLink；
3. 使用 logcat 观察 Activity / Router / Bundle 加载；
4. 使用 Burp 观察请求是否带 Cookie / Token / 公参；
5. 使用测试账号确认是否识别为登录态；
6. 不触发真实敏感动作，只证明调用链可达。
```

输出：

```text
DeepLink 是否外部可达；
参数是否透传；
是否进入 WebView / KRN / TK；
Bridge 是否注入；
请求是否自动携带登录态；
敏感 Sink 是否可达。
```

---

## 7.3 动态 Hook 工作流

使用：Frida MCP，仅限授权测试设备。

Hook 观察点：

```text
WebView.loadUrl
addJavascriptInterface
evaluateJavascript
shouldOverrideUrlLoading
onPermissionRequest
Intent.parseUri
startActivity
Router.parse / open / dispatch
Kds.invoke
NativeModules 调用
Native request 方法
CookieManager.setCookie
```

目标：

```text
1. 观察实际 URL；
2. 观察 Bridge 方法名；
3. 观察调用参数；
4. 观察鉴权结果；
5. 观察是否自动携带登录态；
6. 观察 Source 是否进入 Sink。
```

禁止：

```text
不 Hook 用于绕过风控；
不 Hook 用于窃取真实 Token；
不修改业务逻辑执行敏感操作；
不进行持久化或隐蔽化。
```

---

## 8. 误报排除清单

判定漏洞前必须确认：

```text
1. 目标入口是否真的 exported / BROWSABLE；
2. DeepLink 是否真的能被外部 App / 浏览器唤起；
3. Bridge 是否真的注入到该页面；
4. 当前域名是否满足 Bridge 白名单；
5. iframe 是否真的能调用 Bridge；
6. 目标方法是否在当前版本存在；
7. RN / TK Bundle 是否实际加载；
8. 参数是否被服务端或客户端二次过滤；
9. 敏感操作是否需要用户点击确认；
10. 请求是否真的携带登录态；
11. 测试账号是否具备对应权限；
12. 是否只是理论链路，无法动态触达。
```

如果以上条件不满足，应降级为：

```text
理论风险 / 需要进一步验证 / 暂无法证明 / 当前条件下不构成有效漏洞
```

---

## 9. 风险评级

### 高危

满足任意条件：

```text
可获取 Token / Cookie / serviceToken / sidToken；
可调用 Native 认证请求；
可读取 App 沙盒文件；
可远程执行 RN / TK / JSBridge 特权代码；
可无感知执行关注、评论、支付、授权等用户行为；
可通过 DeepLink 直接触发敏感内部路由；
可将普通服务端漏洞放大为用户身份控制或 App 行为控制。
```

### 中危

```text
可打开任意 WebView 页面但不能调用敏感 Bridge；
可触发 App 崩溃但无法进一步利用；
可跳转内部页面但无敏感操作；
可读取低敏设备信息；
可触发非敏感业务动作。
```

### 低危

```text
仅普通外跳；
仅普通页面参数污染；
仅无敏感信息的 App 崩溃；
无法继承登录态；
无法调用 Native 能力；
无法触达敏感 Sink。
```

---

## 10. 输出报告模板

```md
# 漏洞标题

## 一、结论

存在 / 疑似存在 / 不存在 移动端链式漏洞。

一句话说明：
服务端漏洞可通过 App 的 XXX 能力被放大，导致 XXX 风险。

## 二、漏洞类型

- 服务端原始漏洞：
- 移动端放大器：
- 最终危害：
- 风险等级：

## 三、入口点

- 入口类型：
- 入口路径：
- 是否外部可达：
- 可控参数：

## 四、关键代码 / 关键逻辑

```java
// 粘贴关键代码
```

说明：

```text
外部参数 xxx 未经过校验，直接传入 xxx。
```

## 五、攻击链路

```text
攻击者构造入口
  ↓
App 加载 WebView / RN / TK
  ↓
参数进入 Bridge / Native Sink
  ↓
自动携带用户登录态
  ↓
触发敏感能力
```

## 六、权限缺陷

- 是否缺少域名白名单：
- 是否缺少 path 级权限：
- 是否缺少调用方身份鉴别：
- 是否缺少用户确认：
- 是否缺少参数校验：
- 是否自动携带登录态：

## 七、影响范围

- 影响平台：
- 影响版本：
- 影响用户：
- 可影响能力：
- 是否可远程触发：
- 是否需要用户交互：

## 八、非破坏性复现

只描述安全验证步骤，不外传真实敏感数据。

## 九、误报排除

- 入口是否真实可达：
- Bridge 是否真实注入：
- 参数是否真实可控：
- Sink 是否真实触达：
- 是否有二次确认：
- 是否自动携带登录态：

## 十、修复建议

### 服务端

- 修复 XSS / CORS / URL Redirect / CSRF / 越权；
- 敏感接口强制鉴权和资源归属校验；
- Token 接口禁止被开放平台域名跨域读取；
- URL 跳转禁止跳转 DeepLink / intent / 非白名单域名。

### 移动端

- Bridge 增加方法级权限控制；
- Bridge 校验实际调用 frame，而不是只校验主 WebView URL；
- DeepLink 增加来源、协议、host、path、参数白名单；
- 敏感路由禁止外部 DeepLink 直达；
- WebView 权限申请必须用户确认；
- RN / TK 禁止动态执行不可信代码；
- templateUrl / bundleUrl 禁止外部可控；
- 老协议、老容器及时下线。
```

---

## 11. 自动审计提示词

当用户给出源码或反编译代码时，使用以下提示词驱动代码代理：

```text
请作为移动端链式漏洞审计助手，基于当前代码挖掘服务端漏洞与移动端能力组合后的放大风险。

重点分析：
1. WebView 是否加载外部可控 URL；
2. JSBridge 是否暴露敏感 Native 能力；
3. Bridge 是否有域名、path、frame、方法级鉴权；
4. DeepLink 是否外部可达，参数是否能透传到内部路由；
5. KRN/RN/TK 的 props、bundleId、templateUrl、degradeWebUrl 是否外部可控；
6. 是否存在 eval/new Function/动态 JSON 配置注入；
7. Native 网络请求是否自动携带 Cookie/Token/公参；
8. 是否能从普通 XSS/CORS/URL 跳转升级成 App 行为控制。

请输出：
- 入口清单；
- Bridge 能力清单；
- Source → Sink 数据流；
- 可疑链路；
- 误报排除点；
- 风险等级；
- SRC 风格报告。

要求：
- 只做授权范围内的安全分析；
- 不读取真实用户敏感信息；
- 不触发真实敏感业务操作；
- 所有复现建议必须是非破坏性的。
```

---

## 12. 最终判断句模板

### 12.1 存在漏洞

```text
经审计，该问题不只是单点服务端漏洞。由于页面可在 App WebView / KRN / TK 容器中加载，并且可调用 Native Bridge / 继承用户登录态，攻击者可将原始漏洞进一步放大为移动端链式攻击，造成用户身份凭证泄露或无感知业务操作，风险较高。
```

### 12.2 疑似漏洞

```text
当前代码显示外部参数可进入移动端容器或 Bridge Sink，但尚未确认目标页面是否实际注入 Bridge / 是否自动携带登录态 / 是否可外部触达，因此暂判定为疑似链式风险，需要动态验证。
```

### 12.3 误报

```text
该链路中虽然存在外部可控参数，但在进入敏感 Sink 前已有严格的协议、域名、path、调用方身份或用户确认校验，无法形成 Bridge / DeepLink / RN 容器能力放大，因此暂不构成有效漏洞。
```

---

## 13. 核心记忆点

```text
移动端不是漏洞终点，而是漏洞放大器。

看一个服务端漏洞时，不只问：
“这个漏洞本身能干什么？”

还要问：
“它在 App 里打开后，能不能调用 Bridge？”
“能不能继承登录态？”
“能不能跳 DeepLink？”
“能不能进入 RN / TK？”
“能不能触达 Native Sink？”

只要入口可控性、容器能力、Bridge 权限、登录态继承、敏感 Sink 五个点能串起来，就有高价值链式漏洞线索。
```

