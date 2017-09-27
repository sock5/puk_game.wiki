
玩家状态变更通知消息，稍有变更， 原来的换三张换成了新的进贡与还贡

// 变更的协议如下：
// 原协议参考: [[WebSocket 接口]]

D_PlayerStatus 玩家状态 8007

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         玩家的座位号
player_state            vuint         玩家状态
reserved                vuint         （废弃）                                    <-------------删除该字段
tile_count_closed       vuint         手牌数27张，进完贡后是28张                  <---------------数据更新
suit_excluded           vuint         指定缺门和时确定的花色                      <-------------删除该字段
separated_new_tile      vuint         如果为非零，表示该玩家刚刚新摸了一张牌      <-------------删除该字段
exchange_3_finish       vuint         已选换三张                                  <-------------删除该字段
exclude_suit_finish     vuint         已选定缺                                    <-------------删除该字段
tribute_pay_finish      vuint         已选进贡                                    <-----------新增流程标志
tribute_ret_finish      vuint         已选还贡                                    <-----------新增流程标志
</pre>
