
断线重连协议中需要增加当前的风圈描述， 写在了这个协议中

// 变更的协议如下：
// 原协议参考: [[WebSocket 接口]]
h3. D_GameStatus 房间基本信息 8006

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
tile_count_remaining    vuint         牌堆剩余麻将数
game_state              vuint         游戏阶段
timeout_total           vuint         当前阶段总共的等待毫秒数（只用于读秒）
timeout_remaining       vuint         到下一个阶段的剩余毫秒数（只用于读秒，注意当前阶段可能会提前结束）
round_tile              vuint         当前阶段参数（看下面的定义）
round_player_index      vuint         同上
game_progress           vuint         游戏当前风圈，  1-16，依次代表东风东，东风南...       (兴化麻将新增)
game_round              vuint         游戏当前连庄数，0-n ，1代表第一坐庄第一局，2才是连庄  (兴化麻将新增)
game_huang_score        vuint         本局游戏是否因上局或者上上局的荒庄影响而分数x2        (兴化麻将新增)
</pre>
