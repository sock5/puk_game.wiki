
游戏开始的消息中，增加了几个参数，表示风圈，局数，分数是否x2
详情如下

// 变更的协议如下：
// 原协议参考: [[WebSocket 接口]]
h3.C_GameStarted 本局游戏开始（发初始手牌之后） 7020
<pre>
    room_pfid               vuint         房间所属平台
    room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
    game_progress           vuint         游戏当前风圈，  1-16，依次代表东风东，东风南...       (兴化麻将新增)
    game_round              vuint         游戏当前连庄数，0-n ，1代表第一坐庄第一局，2才是连庄  (兴化麻将新增)
    game_huang_score        vuint         本局游戏是否因上局或者上上局的荒庄影响而分数x2        (兴化麻将新增)
</pre>