该消息用于房间内玩家间的聊天内容广播

D_Chat 桌内聊天广播 8015

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
chat_type               vuint         聊天类型，保留填0
chat_src_index          string        聊天发起者坐位ID
chat_dst                string        聊天目标昵称，私聊则有此值，为空则为系统广播
chat_content            string        聊天内容
</pre>