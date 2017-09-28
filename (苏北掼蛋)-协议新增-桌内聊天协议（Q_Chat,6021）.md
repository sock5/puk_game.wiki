该消息用于房间内玩家间的聊天请求

D_PlayerStatus 玩家状态 8007

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
chat_type               vuint         聊天类型，保留填0
chat_target             string        私聊目标，保留填""
chat_content            string        聊天内容，指定内容，目前仅用于桌内聊天
</pre>