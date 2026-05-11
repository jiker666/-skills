# -skills

CodeFlicker 技能集合 - 移动端链式漏洞挖掘

## 技能列表

### mobile-chain-vuln-skill

**移动端链式漏洞挖掘（服务端漏洞 × JSBridge / DeepLink / KRN / TK）**

用于挖掘和复核服务端漏洞在移动端 App 环境中被 JSBridge、DeepLink、WebView、KRN/RN、TK 动态容器等能力进一步放大的链式漏洞。

#### 核心流程

```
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

#### 适用场景

- Android / iOS 客户端源码审计
- APK / IPA 反编译代码分析
- WebView 容器安全审计
- JSBridge / Native Bridge 安全审计
- DeepLink / URL Scheme / App Links 路由审计
- KRN / RN / TK Bundle 安全审计
- SRC 漏洞复核与链式利用分析

#### 安全边界

仅用于授权范围内的安全测试、代码审计、SRC 合规验证和企业内部安全建设。