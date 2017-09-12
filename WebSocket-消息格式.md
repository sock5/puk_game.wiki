
h2. 数据类型

参阅 http://192.168.1.252/redmine/news/2

h2. 帧格式

所有帧数据都是 *二进制* 类型（WebSocket opcode = 2）。
帧分为以下几种：
# Q 上行请求消息（客户端到服务端）
# P 上行 PING 消息（客户端到服务端）
# R 下行响应消息（服务端到客户端）
# O 下行 PONG 消息（服务端到客户端）
# C 下行控制消息（服务端到客户端）
# D 下行数据消息（服务端到客户端）
# Z 下行关闭链接消息（双向）

h3. Q 上行请求消息（客户端到服务端）

<pre>
magic_number      vuint        // 固定值 0x51
serial_number     vuint        // 客户端生成的序列号，服务端会原样返回之
message_id        vuint        // 请求的消息号
...               ...          // 根据消息号不同接下来的字段会不同，参阅各个消息号的文档
</pre>

h3. P 上行 PING 消息（客户端到服务端）

<pre>
magic_number      vuint        // 固定值 0x50
serial_number     vuint        // 客户端自定义，服务端会原样返回之
opaque            vuint        // 客户端自定义，服务端会原样返回之
</pre>

h3. R 下行响应消息（服务端到客户端）

<pre>
magic_number      vuint        // 固定值 0x52
serial_number     vuint        // 原样返回上行请求消息中的序列号
message_id        vuint        // 原样返回上行请求消息中的消息号
err_code          vint         // 本次操作的结果：零表示成功，正数表示业务错误，负数表示非业务错误
err_msg           string       // 用于调试的错误描述
</pre>

h3. O 下行 PONG 消息（服务端到客户端）

<pre>
magic_number      vuint        // 固定值 0x4F
serial_number     vuint        // 原样返回上行 PING 消息中的 serial_number
opaque            vuint        // 原样返回上行 PING 消息中的 opaque
</pre>

h3. C 下行控制消息（服务端到客户端）

<pre>
magic_number      vuint        // 固定值 0x43
message_id        vuint        // 消息号
...               ...          // 根据消息号不同接下来的字段会不同，参阅各个消息号的文档
</pre>

h3. D 下行数据消息（服务端到客户端）

<pre>
magic_number      vuint        // 固定值 0x44
message_id        vuint        // 消息号
...               ...          // 根据消息号不同接下来的字段会不同，参阅各个消息号的文档
</pre>

h3. Z 下行关闭链接消息（双向）

<pre>
magic_number      vuint        // 固定值 0x5A
err_code          vint         // 零表示正常关闭，正数表示业务错误，负数表示非业务错误
err_msg           string       // 用于调试的错误描述
</pre>