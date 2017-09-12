
先前麻将的协议每次出牌只能打出一张牌，断线后的游戏状态消息里的这个字段需要改成数组类型

// 变更的协议如下：
// 原协议参考: [[WebSocket 接口]]

D_GameStatus 游戏状态 8006

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
tile_count_remaining    vuint         牌堆剩余麻将数
game_state              vuint         游戏阶段
timeout_total           vuint         当前阶段总共的等待毫秒数（只用于读秒）
timeout_remaining       vuint         到下一个阶段的剩余毫秒数（只用于读秒，注意当前阶段可能会提前结束）
round_tile              vuint         当前阶段参数（看下面的定义）                                 <-------------删除该字段
round_player_index      vuint         同上
round_tiles             array         新的出牌数组                                                 <-------------新增加的出牌数组
  tile_pos                vuint       手牌位置(1-28)                                               <-------------新增加的手牌位置
  tile_value              vuint       手牌内容(0x11, 0x12...)                                      <-------------新增加的手牌内容
</pre>