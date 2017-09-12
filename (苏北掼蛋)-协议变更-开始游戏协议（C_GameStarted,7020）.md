
游戏开始的消息中，增加了几个参数，表示本局谁是赢家，赢家打几，输家打几
详情如下

// 变更的协议如下：
// 原协议参考: [[WebSocket 接口]]
h3.C_GameStarted 本局游戏开始（发初始手牌之后） 7020
<pre>
    room_pfid               vuint         房间所属平台
    room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
    tribute_count           vuint         进贡玩家数量，如果为0则表示抗贡(第一局除外)         (苏北掼蛋新增)
    banker_index            vuint         谁是赢家(上局跑的最快的玩家)                        (苏北掼蛋新增)
    banker_wincount         vuint         赢家已打通关次数，从0开始                           (苏北掼蛋新增)
    banker_progress         vuint         赢家打几? 2-14，14=A                                (苏北掼蛋新增)
    loser_wincount          vuint         输家已打通关次数，从0开始                           (苏北掼蛋新增)
    loser_progress          vuint         输家打几? 2-14，14=A                                (苏北掼蛋新增)
</pre>