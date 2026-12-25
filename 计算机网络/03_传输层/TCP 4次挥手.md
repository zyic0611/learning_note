# TCP 四次挥手

## 一句话定位

TCP 是全双工的，两个方向要**分别关闭**：客户端说“我不发了”，服务端说“好”；服务端说“我也不发了”，客户端说“好”。每个方向各一次 FIN + ACK，所以正常关闭是四次挥手。

## 先记住两条

- **FIN 只关一个方向**：FIN 表示“我这个方向的数据发完了”，不是整条连接马上没了。
- **收到 FIN 的一方还能继续发**：它先回 ACK，等自己的应用也 close 了再发 FIN。这段“一边已关、另一边还能发”的状态就是**半关闭**。

## 四次挥手：谁、发什么、进什么状态、关了哪条通道

以**客户端主动关闭**为例（客户端先调用 `close()`）：

| 步骤 | 谁 → 谁 | 报文 | 发送方发出后进入 | 这一步关闭的通道 | 接收方收到后进入 |
|---|---|---|---|---|---|
| 1 | 客户端 → 服务端 | FIN，seq=u | 客户端 **FIN_WAIT_1** | 客户端关闭自己的**发送通道**（客户端 → 服务端） | 服务端 **CLOSE_WAIT** |
| 2 | 服务端 → 客户端 | ACK，ack=u+1 | 服务端 **CLOSE_WAIT** | 确认客户端的 FIN：客户端 → 服务端方向彻底关闭，也就是服务端的**接收通道**关了 | 客户端 **FIN_WAIT_2** |
| 3 | 服务端 → 客户端 | FIN，seq=v | 服务端 **LAST_ACK** | 服务端关闭自己的**发送通道**（服务端 → 客户端） | 客户端收到后回 ACK |
| 4 | 客户端 → 服务端 | ACK，ack=v+1 | 客户端 **TIME_WAIT** | 确认服务端的 FIN：服务端 → 客户端方向彻底关闭，也就是客户端的**接收通道**关了 | 服务端 **CLOSED** |

```text
1. 客户端 --FIN（seq=u）--------> 服务端
   客户端进入 FIN_WAIT_1（关自己的发送通道）；服务端收到后进入 CLOSE_WAIT
2. 服务端 --ACK（ack=u+1）------> 客户端
   客户端收到后进入 FIN_WAIT_2；客户端→服务端方向关闭
3. 服务端 --FIN（seq=v）--------> 客户端
   服务端进入 LAST_ACK（关自己的发送通道）；客户端收到后回 ACK
4. 客户端 --ACK（ack=v+1）------> 服务端
   客户端进入 TIME_WAIT（服务端→客户端方向关闭）；服务端收到后进入 CLOSED
   客户端等 2MSL 后进入 CLOSED
```

- 客户端在 TIME_WAIT 等 **2MSL** 后才进入 CLOSED。
- 服务端发完 ACK 后仍能继续发数据，等应用 close 才发 FIN。
- FIN 也消耗一个序列号，所以确认号是 u+1、v+1。
- ACK 表示 TCP 收到了 FIN，不代表应用已经处理完数据。

## 为什么是四次，不是三次

- 建连时，服务端收到 SYN 可以立刻把 SYN 和 ACK 合在一个报文里。
- 关闭时，服务端收到客户端的 FIN，只说明客户端发完了；**服务端自己可能还有数据没发完**，所以先回 ACK 进 CLOSE_WAIT，等应用也关闭再发 FIN。ACK 和 FIN 分开发，就是四次。
- 如果服务端恰好也没数据要发，ACK 和 FIN 可以合并，抓包可能只看到三次。
- 双方同时关闭：都发 FIN 进 FIN_WAIT_1，收到对方 FIN 进 CLOSING，再收到 ACK 进 TIME_WAIT。

## 主动关闭方与被动关闭方

谁先调用 close，谁就是**主动关闭方**，走 `FIN_WAIT_1 → FIN_WAIT_2 → TIME_WAIT`；另一方是**被动关闭方**，走 `CLOSE_WAIT → LAST_ACK → CLOSED`。

- **TIME_WAIT 出现在主动关闭方**。
- 客户端先 close，TIME_WAIT 在客户端；服务端先 close，TIME_WAIT 就在服务端。

## 为什么 TIME_WAIT 要等 2MSL

1. **最后 ACK 可能丢**：服务端收不到 ACK 会重传 FIN，客户端还在 TIME_WAIT 才能再回 ACK。
2. **让旧报文消失**：等 2MSL，本连接残留在网络里的延迟、重复报文消失，避免相同四元组的新连接收到旧数据。

2MSL 后主动关闭方进入 CLOSED。具体时长由实现决定（Linux 是 60 秒）。

## 常见追问

- **四次挥手每一步的状态？** 客户端 FIN（FIN_WAIT_1）→ 服务端 ACK（CLOSE_WAIT，客户端收到进 FIN_WAIT_2）→ 服务端 FIN（LAST_ACK）→ 客户端 ACK（TIME_WAIT，2MSL 后 CLOSED；服务端收到 ACK 后 CLOSED）。
- **每一步关的是什么通道？** 第 1 步客户端关发送；第 2 步确认后客户端→服务端方向关闭（服务端接收关）；第 3 步服务端关发送；第 4 步确认后服务端→客户端方向关闭（客户端接收关）。
- **为什么不是三次？** 服务端收到 FIN 时可能还有数据没发完，ACK 和 FIN 要分开；没数据要发时也能合并成三次。
- **什么是半关闭？** 一方已经 FIN 不再发，但另一方还能继续发；CLOSE_WAIT 就是服务端处在半关闭。
- **为什么 TIME_WAIT 要等 2MSL？** 防止最后 ACK 丢失后无法重发；让旧连接的延迟报文消失。
- **TIME_WAIT 在客户端还是服务端？** 在主动关闭方，谁先 close 谁 TIME_WAIT。
- **CLOSE_WAIT 大量堆积说明什么？** 被动关闭方的应用没有及时 close，查代码和连接池。
- **TIME_WAIT 很多是故障吗？** 不是，是正常状态；客户端短连接多会耗临时端口，服务端主动关闭时占内核状态。
- **FIN 丢了会怎样？** 会重传；主动关闭方等不到 ACK 会重传 FIN。
- **最后一次 ACK 丢了会怎样？** 服务端重传 FIN，TIME_WAIT 里的客户端能再回 ACK。
- **同时关闭？** FIN_WAIT_1 → CLOSING → TIME_WAIT。

## 面试怎么答

1. **前提**：TCP 全双工，两个方向要分别关闭。
2. **四步**：客户端 FIN（FIN_WAIT_1，关自己的发送通道）→ 服务端 ACK（CLOSE_WAIT，客户端进 FIN_WAIT_2）→ 服务端 FIN（LAST_ACK，关自己的发送通道）→ 客户端 ACK（TIME_WAIT，2MSL 后 CLOSED；服务端收到 ACK 进 CLOSED）。
3. **为什么四次**：服务端 ACK 和 FIN 可能分开发，中间是半关闭。
4. **TIME_WAIT**：在主动关闭方，等 2MSL，处理最后 ACK 丢失和旧报文。
5. **排障**：CLOSE_WAIT 看应用有没有 close，TIME_WAIT 是正常状态。

**一句话记住：** 四次挥手 = 两个方向各一次 FIN + ACK：客户端 FIN（关发送，FIN_WAIT_1）→ 服务端 ACK（CLOSE_WAIT）→ 服务端 FIN（关发送，LAST_ACK）→ 客户端 ACK（TIME_WAIT，等 2MSL）；谁主动关闭谁 TIME_WAIT。

参考：[RFC 9293：TCP 连接终止](https://www.rfc-editor.org/rfc/rfc9293.html#section-3.6)。
