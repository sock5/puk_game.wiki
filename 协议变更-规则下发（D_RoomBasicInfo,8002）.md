
应前端要求，把每个规则对应的分数发送给前端，由后端写死，前端显示

// 变更的协议如下：
// 原协议参考: [[WebSocket 接口]]
h3. D_RoomBasicInfo 房间基本信息 8002

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
room_name               string        房间名称
expiry_time_remaining   vuint         房间将在多少毫秒后超时
options                 vuint         游戏参数（掩码）
max_round_score         vuint         封顶底分倍数
base_score              vint          游戏的底分                               <-------------新增加的基础分
score_rules             array         规则分数列表                             <-------------新增加的规则列表
  rule_id                 vuint       规则ID，参考游戏flag                     <-------------新增加的规则ID
  rule_score              vuint       规则分数，低16位=番数，高16位=倍数       <-------------新增加的规则分数
</pre>

options
<pre>
0x0001         强制定缺
0x0002         换三张
0x0004         呼叫转移
0x0008         自摸加底
0x0010         自摸翻倍
0x0020         点杠后杠上花算放杠的人点炮（否则算自摸）
0x0040         带幺九
0x0080         断幺九
0x0100         将对（全二五八）
0x0200         门清
0x0400         天地和
</pre>