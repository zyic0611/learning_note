浏览器里的凭证方案，要同时考虑两种攻击：**CSRF 借用浏览器自动携带的身份，XSS 则让恶意脚本进入受信任页面执行。**

## CSRF 为什么可能成立

用户已经登录订单系统，浏览器按规则给订单系统自动携带 Cookie。攻击页面可能诱导浏览器发送一个修改请求；即使读不到响应，只要服务端执行了修改，攻击仍可能成功。

所以 Cookie 中放 Session ID 还是 JWT，并不决定有没有 CSRF。关键在于凭证是否被浏览器自动附带，以及服务器能否确认这是可信页面发起的操作。

常见防护包括：

- 状态修改不用 GET，防止链接、预加载等产生副作用。
- 校验与会话绑定的 CSRF Token。同步 Token 或经过正确签名、绑定的 Double-Submit 都要按对应方案实现，不能只判断“有一个字段”。
- 合理使用 SameSite，并检查可信的 Origin、必要时 Referer 等来源信息。

SameSite 按站点语义判断，不等于同源。它是分层防护的一部分，不能覆盖所有部署与同站点攻击情形。

**CORS 主要管理浏览器能否跨源读取响应，不是 CSRF 的通用开关。** 简单请求等可能仍被发送，服务端不能只依赖浏览器是否允许读取结果。

## XSS 怎样影响登录态

恶意脚本进入本网站后，可能读取页面中的 Token，或者直接以用户身份发请求。HttpOnly 可以阻止脚本读取认证 Cookie，但不能阻止脚本让浏览器携带它执行操作。

主要措施是按输出上下文正确编码、对允许的富文本使用可靠清洗、避免危险 DOM 写入，并配合 CSP 等限制脚本执行。单纯删除几个关键词不能形成可靠防护。

XSS 可能绕过许多 CSRF 防护，所以两者要分别处理，不能只选其中一个。

## 凭证放在哪里，各有什么代价

| 位置 | 特点 | 主要边界 |
|---|---|---|
| HttpOnly Cookie | JavaScript 不能直接读取，可由浏览器自动发送 | 仍要处理 CSRF、Cookie 范围和 XSS 发起操作 |
| localStorage | 易持久保存，脚本可读取后加到 Header | XSS 容易读取并带走，退出要清理但旧副本仍需撤销 |
| 页面内存 | 减少长期落盘，刷新后通常丢失 | 当前页面遭 XSS 时仍可被利用 |
| BFF 保存 Token | 后端保管 OAuth 凭证，浏览器通常只持有应用会话 Cookie | 增加服务职责，浏览器会话仍需 CSRF 与安全管理 |

由应用代码添加 Bearer Header，可以减少经典的自动凭证型 CSRF 条件，但不能保证抵御 XSS；如果刷新接口使用 Cookie，该接口仍要分析 CSRF。

没有一个存放位置能替代整体安全设计。Cookie 属性详见 [Cookie](身份凭证/cookie.md)。

参考：[OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)。
