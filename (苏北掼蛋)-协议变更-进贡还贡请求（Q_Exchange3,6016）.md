
先前麻将的换三张功能，改成了掼蛋游戏中的进贡与还贡功能

// 变更的协议如下：
// 原协议参考: [[WebSocket 接口]]
h3. Q_Exchange3 打出指定的牌 6016

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
tile_one                vuint         换得的第一张牌                    <------------------------------删除
tile_two                vuint         换得的第二张牌                    <------------------------------删除
tile_three              vuint         换得的第三张牌                    <------------------------------删除
is_ret_tribute          vuint         是否还贡标志，1=还贡，0=进贡      <--------------------------掼蛋新增
tile_tribute            vuint         进贡或者还贡的值(牌面值)          <--------------------------掼蛋新增
</pre>
