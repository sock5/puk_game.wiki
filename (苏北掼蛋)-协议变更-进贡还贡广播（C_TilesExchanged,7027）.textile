
游戏开始的消息中，非第一局外，至少需要上贡1-2张牌，这个协议来通知玩家间的上贡状态
（该消息会通知所有桌面游戏玩家）
详情如下

// 变更的协议如下：
// 原协议参考: [[WebSocket 接口]]
h3. C_TilesExchanged 开局换牌 7027

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         待操作玩家座位号
tile_one                vuint         换得的第一张牌                              <--------------------删除
tile_two                vuint         换得的第二张牌                              <--------------------删除
tile_three              vuint         换得的第三张牌                              <--------------------删除
is_ret_tribute          vuint         是否还贡标志，1=还贡，0=进贡                <----------------掼蛋新增
tile_tribute            vuint         进贡或者还贡的牌                            <----------------掼蛋新增
tile_target             vuint         进贡或者还贡的目标玩家                      <----------------掼蛋新增
</pre>