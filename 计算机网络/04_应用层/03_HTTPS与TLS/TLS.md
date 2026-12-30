# TLS 1.3 握手流程

**TLS 1.3 完整握手通常只需要 1-RTT**：先用 ECDHE 协商会话密钥，再验证服务器身份，最后用对称密钥保护 HTTP 数据。

## 1. ClientHello：客户端发起握手

客户端发送：

- 支持的 TLS 1.3 参数；
- 支持的密码套件；
- 支持的签名算法；
- ECDHE 的临时公开参数 `key_share`。

ClientHello 是明文。客户端在第一条消息里就把 ECDHE 公开参数发出去，省掉单独协商的一轮，所以 TLS 1.3 通常 1-RTT 完成握手。

## 2. ServerHello：服务器选择参数

服务器选择 TLS 1.3、密码套件和 ECDHE 参数，并返回自己的 `key_share`。

双方根据交换的公开参数，各自算出相同的 ECDHE 共享秘密，再派生握手阶段的密钥。**ServerHello 仍是明文，它后面的握手消息开始加密。**

## 3. 服务器发送加密的握手消息

| 消息 | 作用 |
|---|---|
| EncryptedExtensions | 协商扩展参数 |
| Certificate | 发送服务器证书链，客户端可以验证服务器身份和公钥 |
| CertificateVerify | 服务器用证书私钥给本次握手签名，客户端用证书公钥验签，证明服务器确实持有私钥 |
| Finished | 用握手阶段的密钥校验前面的握手记录，确认双方握手内容和派生密钥一致 |

这里要分清：`CertificateVerify` 用的是**证书私钥**，是身份证明；`Finished` 用的是**本次握手派生出的临时密钥**，是握手完整性校验。

## 4. 客户端验证并发送 Finished

客户端依次检查：

1. 服务器证书链是否可信；
2. 证书域名、有效期等是否匹配；
3. `CertificateVerify` 签名是否合法；
4. 服务器的 `Finished` 是否正确。

验证通过后，客户端发送自己的 `Finished`，完成握手确认。

## 5. 派生应用密钥并传输 HTTP

双方从 ECDHE 共享秘密继续派生应用流量密钥，之后 HTTP 数据用对称密钥加密传输。客户端和服务器使用各自方向的密钥。

ECDHE 只负责协商共享秘密；服务器身份由**证书 + CertificateVerify**确认。

**一条线记住：ClientHello 发 ECDHE 参数 → ServerHello 交换参数并算出共享秘密 → 服务器发送证书、CertificateVerify、Finished → 客户端验证并发送 Finished → 双方用对称密钥传输 HTTP 数据。**
