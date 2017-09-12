
h2. 测试地址

ws://192.168.1.201:10953/?player_pfid=123&player_sid=abc&player_token=xyz

请求参数
<pre>
player_pfid             Number        指定账号的来源平台（微信，Puk 等）
player_sid              String        指定玩家的授权 ID，作为账号的唯一标识符使用（从第三方 SDK 获取）
player_token            String        指定玩家账号的授权令牌（从第三方 SDK 获取）
</pre>

登录失败的结果以 WebSocket_消息格式 [[WebSocket_消息格式#Z-|Z 下行关闭链接消息]] 的形式返回。

h2. 接口说明： Q 上行请求消息

[[通用错误码]]

h3. Q_CreateRoom 创建房间 6000

room_sid 从平台服务器获得，这个需要发回平台服务器校验。

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
serial_number           string        要使用的房卡的序列号
room_name               string        创建的房间名字
expiry_duration         vuint         房间开启时长，单位毫秒
</pre>

h3. Q_CloseRoom 关闭房间 6001

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
</pre>

h3. Q_EnterRoom 进入房间 6002

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
</pre>

h3. Q_LeaveRoom 退出房间 6003

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
</pre>

h3. Q_SitDown 从旁观模式坐到座位上或切换座位 6004

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         座位号（0-3）
</pre>

h3. Q_StandUp 从座位上站起变成旁观模式 6005

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
</pre>

h3. Q_ChoiceDiscard 打出指定的牌 6006

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
tile                    vuint         指定一张手牌（废弃参数）
ting_hint               vuint         置非零表示打出该牌后听牌（如果手牌不构成听牌，否则被忽略）
subscript_hint          vuint         打出的是第几张牌
</pre>

h3. Q_ChoiceChi 吃 6007

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
tile_one                vuint         指定相邻的一张手牌
tile_two                vuint         指定相邻的另一张手牌
</pre>

h3. Q_ChoicePeng 碰 6008

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
</pre>

h3. Q_ChoiceGang 明杠 6009

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
</pre>

h3. Q_ChoiceAddGang_Open 加杠 6010

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
tile                    vuint         指定三张一样的明牌和一张手牌
</pre>

h3. Q_ChoiceAddGang_Closed 暗杠 6011

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
tile                    vuint         指定四张一样的手牌
</pre>

h3. Q_ChoiceHu_Dianpao 和（点炮） 6012

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
</pre>

h3. Q_ChoiceHu_Zimo 和（自摸） 6013

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
</pre>

h3. Q_ChoicePass 放弃吃/碰/明杠/和 6014

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
</pre>

h3. Q_SetSuitExcluded 设定缺门 6015

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
suit_excluded           vuint         指定一种花色缺门（参考 8007）
</pre>

h3. Q_Exchange3 换三张 6016

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
tile_one                vuint         指定用于交换的第一张牌
tile_two                vuint         指定用于交换的第二张牌
tile_three              vuint         指定用于交换的第三张牌
</pre>

h3. Q_PrepareForNextGame 准备开始下局 6017

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
</pre>

h3. Q_SendInteraction 房间内表情和语音 6018

语音可以先上传到 PUK 然后在这里转发相应的 URL。
type 和 data 客户端自己区分即可，在 7028 里会原样返回。

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
type                    vuint         纯转发的参数
target                  vuint         纯转发的参数
data                    string        纯转发的参数
</pre>

h3. Q_SetNextTile 做下一张牌（测试用） 6019

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
magic                   vuint         固定值 152864960801922
tile                    vuint         下一张牌是什么（牌墙上没有这张牌会返回错误）
</pre>

h2. 接口说明： C 下行控制消息

h3. C_RoomEntered 当前玩家进入房间（当前玩家进入房间的最后一条消息） 7000

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
</pre>

h3. C_RoomLeft 当前玩家退出房间（当前玩家退出房间的第一条消息） 7001

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
quit_reason             vuint         退出房间的原因
</pre>

quit_reason
<pre>
0         正常退出
1         房间关闭
2         被踢出
3         内部错误
4         掉线
5         本轮比赛结束
</pre>

h3. C_ObserverEnteredRoom 玩家进入房间（更新旁观位置之后） 7002

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
new_observer_index      vuint         加入到旁观位置（和座位不一样）
</pre>                             

h3. C_ObserverSatDown 玩家坐下（更新玩家位置之后，更新旁观位置之前） 7003

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
old_observer_index      vuint         从旁观位置离开（和座位不一样）
new_player_index        vuint         加入到座位（和旁观位置不一样）
</pre>

h3. C_PlayerSwitchedSeat 切换座位（更新新的玩家位置之后，更新旧的玩家位置之前） 7004

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
old_player_index        vuint         从座位离开
new_player_index        vuint         加入到座位
</pre>

h3. C_PlayerStoodUp 玩家站起（更新旁观位置之后，更新玩家位置之前） 7005

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
old_player_index        vuint         从座位离开（和旁观位置不一样）
new_observer_index      vuint         加入到旁观位置（和座位不一样）
</pre>

h3. C_ObserverLeftRoom 玩家退出房间（更新旁观位置之前） 7006

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
old_observer_index      vuint         从旁观位置离开（和座位不一样）
quit_reason             vuint         退出房间的原因，参见 7001
</pre>

h3. C_PlayerChoiceQuestion 询问当前玩家操作（更新所有牌局相关数据之后） 7007

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         待操作玩家座位号
choices                 vuint         该回合可选择的操作，是一个位掩码
</pre>

choices
<pre>
0x0001       需要打出一张牌
0x0002       可吃
0x0004       可碰
0x0008       可明杠
0x0010       可加杠
0x0020       可暗杠
0x0040       可和（点炮）
0x0080       可和（自摸）
0x0100       可放弃吃/碰/明杠/和
0x0200       需要选定缺门（没有缺门和跳过）
0x0400       选三张牌交换
</pre>

h3. C_PlayerGotNewTile 玩家摸牌（更新所有牌局相关数据之后） 7008

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         待操作玩家座位号
</pre>

h3. C_PlayerGotNewGangTile 玩家补杠牌（更新所有牌局相关数据之后） 7009

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         待操作玩家座位号
</pre>

h3. C_PlayerMadeChoiceDiscard 玩家选择打出指定的牌（更新所有牌局相关数据之后） 7010

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         玩家的座位号
tile                    vuint         一张手牌
ting                    vuint         打出该牌后是否已听牌
subscript_out           vuint         玩家打出的牌是第几张（0-13）
subscript_in            vuint         如果玩家有新摸的手牌，插入到第几张的位置（0-13）；如果玩家没有新摸的手牌，这个值是 127
</pre>

h3. C_PlayerMadeChoiceChi 玩家选择吃（更新所有牌局相关数据之后） 7011

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         玩家的座位号
round_tile              vuint         从桌上拿走的牌
round_player_index      vuint         从谁那里拿走的
tile_one                vuint         相邻的一张手牌
tile_two                vuint         相邻的另一张手牌
</pre>

h3. C_PlayerMadeChoicePeng 玩家选择碰（更新所有牌局相关数据之后） 7012

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         玩家的座位号
round_tile              vuint         从桌上拿走的牌
round_player_index      vuint         从谁那里拿走的
</pre>

h3. C_PlayerMadeChoiceGang 玩家选择明杠（更新所有牌局相关数据之后） 7013

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         玩家的座位号
round_tile              vuint         从桌上拿走的牌
round_player_index      vuint         从谁那里拿走的
</pre>

h3. C_PlayerMadeChoiceAddGang_Open 玩家选择加杠（更新所有牌局相关数据之后） 7014

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         玩家的座位号
reserved                vuint         始终为零
</pre>

h3. C_PlayerMadeChoiceAddGang_Closed 玩家选择暗杠（更新所有牌局相关数据之后） 7015

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         玩家的座位号
reserved                vuint         始终为零
</pre>

h3. C_PlayerMadeChoiceHu_Dianpao 玩家被其他人点炮（更新所有牌局相关数据之后） 7016

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
players                 array         （注意处理一炮多响的情况）
  player_index            vuint       玩家的座位号
round_tile              vuint         从桌上拿走的牌
round_player_index      vuint         从谁那里拿走的
type                    vuint         看 8013
flags                   vuint         同上
</pre>

h3. C_PlayerMadeChoiceHu_Zimo 玩家自摸（更新所有牌局相关数据之后） 7017

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         玩家的座位号
tile                    vuint         摸到的牌
type                    vuint         看 8013
flags                   vuint         同上
</pre>

h3. C_PlayerSetSuitExcluded 其他玩家设定缺门（更新所有牌局相关数据之后） 7019

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         玩家的座位号
suit                    vuint         设定的花色
</pre>

h3. C_GameStarted 本局游戏开始（发初始手牌之后） 7020

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
</pre>

h3. C_GameEnded 本局游戏结束（更新牌局数据之后） 7021

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
</pre>

h3. C_ChipsUpdated 结算筹码（更新玩家统计信息之后） 7022

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
score_results           array
  player_index            vuint       玩家座位号
  type                    vuint       看 8013
  flags                   vuint       同上
  chips_delta             vint        同上
</pre>

h3. C_GameAborted 流局（更新所有牌局相关数据之后） 7023

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
pigs                    array         花猪
  player_index            vuint       玩家座位号
mutes                   array         没有叫的玩家
  player_index            vuint       玩家座位号
  type                    vuint       看 8013
  flags                   vuint       同上
refunds                 array         刮风下雨退税
  player_index            vuint       玩家座位号
</pre>

h3. C_GameStatusUpdated 更新桌面倒计时，回合玩家等等（更新所有牌局相关数据之后） 7024

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
</pre>

h3. C_GameStartDelay 所有座位都坐满，准备开始的延迟（更新所有牌局相关数据之后） 7025

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
delay_remaining         vuint         倒计时的剩余时间
</pre>

h3. C_TileExchangeDice 换牌掷色子 7026

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
dice_points             vuint         模拟色子点数（1-6）
</pre>

h3. C_TilesExchanged 开局换牌 7027

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         待操作玩家座位号
tile_one                vuint         换得的第一张牌
tile_two                vuint         换得的第二张牌
tile_three              vuint         换得的第三张牌
</pre>

h3. C_Interaction 房间内表情和语音 7028

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         哪个座位号上的玩家发的
type                    vuint         纯转发的参数，和 6018 一样
target                  vuint         纯转发的参数
data                    string        纯转发的参数，和 6018 一样
</pre>

h2. 接口说明： D 下行数据消息

h3. D_RoomEntered 当前玩家进入房间（当前玩家进入房间的第一条消息） 8000

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
</pre>

h3. D_RoomLeft 当前玩家退出房间（当前玩家退出房间的最后一条消息） 8001

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
</pre>

h3. D_RoomBasicInfo 房间基本信息 8002

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
room_name               string        房间名称
expiry_time_remaining   vuint         房间将在多少毫秒后超时
options                 vuint         游戏参数（掩码）
max_round_score         vuint         封顶底分倍数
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

h3. D_ObserverBasicInfo 房间内旁观者信息 8003

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
observer_index          vuint         旁观者位置（0..*）
player_pfid             vuint         该座位上玩家的平台，零表示没有玩家
player_sid              string        该座位上玩家的标识符（player_pfid×player_sid 唯一确定一个玩家）
player_nick             string        玩家的昵称
player_avatar           string        玩家头像的 URL
</pre>

h3. D_PlayerBasicInfo 房间内桌上玩家信息 8004

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         座位号（0-3）
player_pfid             vuint         该座位上玩家的平台，零表示没有玩家
player_sid              string        该座位上玩家的标识符（player_pfid×player_sid 唯一确定一个玩家）
player_nick             string        玩家的昵称
player_avatar           string        玩家头像的 URL
deferred_to_stand_up    vuint         当前局结束后自动站起
ready                   vuint         准备开始下一局
</pre>

h3. D_GameInitParams 游戏开局状态 8005

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
banker_index            vuint         庄家座位号
dice_points_one         vuint         第一个色子点数（1-6）
dice_points_two         vuint         第二个色子点数（1-6）
</pre>

h3. D_GameStatus 游戏状态 8006

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
tile_count_remaining    vuint         牌堆剩余麻将数
game_state              vuint         游戏阶段
timeout_total           vuint         当前阶段总共的等待毫秒数（只用于读秒）
timeout_remaining       vuint         到下一个阶段的剩余毫秒数（只用于读秒，注意当前阶段可能会提前结束）
round_tile              vuint         当前阶段参数（看下面的定义）
round_player_index      vuint         同上
</pre>

game_state
<pre>
 0       游戏不在进行。
 1       掷色子、发初始手牌。
 3       换三张。没有换牌则跳过。
 4       换三张结束，确认手牌。
 2       缺门定张全体读秒。没有缺门和跳过此步。
10       等待玩家打出或杠一张牌。此时 round_player_index 表示正在读秒的玩家。
11       玩家摸一张牌，等待其打出或杠一张牌。其余同上。
12       玩家杠一张牌，等待其打出或杠一张牌。其余同上。
13       玩家已打出一张牌，等待其他玩家选择吃/碰/明杠/和。此时 round_tile 表示当前被打出的牌，round_player_index 表示打出牌的玩家。全体读秒。如果没有玩家可进行这些操作，直接跳过。
14       判定抢杠和。
30       本局结束，显示计分。
32       查花猪大叫。
31       准备下一局。
</pre>

h3. D_PlayerStatus 玩家状态 8007

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         玩家的座位号
player_state            vuint         玩家状态
reserved                vuint         （废弃）
tile_count_closed       vuint         手牌数（如果在 13 张或 17 张后余 1 张，最后那张牌就是新摸的）
suit_excluded           vuint         指定缺门和时确定的花色
separated_new_tile      vuint         如果为非零，表示该玩家刚刚新摸了一张牌
exchange_3_finish       vuint         已选换三张
exclude_suit_finish     vuint         已选定缺
</pre>

player_state
<pre>
0         正常
1         听
2         和
</pre>

suit_excluded
<pre>
0         没有缺门和的规则
1         万
2         饼
3         条
</pre>

h3. D_PlayerTilesDiscarded 玩家打出的牌 8008

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         玩家的座位号
tiles_discarded         array         打出过的牌
  tile                    vuint       
</pre>

tile
<pre>
11 - 19    一万到九万×4
21 - 29    一饼到九饼×4
31 - 39    幺鸡到九条×4
41 - 47    东南西北中发白×4
51 - 58    梅兰竹菊春夏秋冬×1
</pre>

h3. D_PlayerTilesHu 玩家和过的牌 8009

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         玩家的座位号
tiles_hu                array         和过的牌
  tile                    vuint       花色和点数
  times                   vuint       一炮几响
  src_player_index        vuint       谁点炮（等于上面的 player_index 也就是自己的时候表示自摸）
</pre>

h3. D_PlayerTileSetsOpen 玩家门前的明牌 8010

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         玩家的座位号
tile_sets_open          array         门前牌
  type                    vuint       这几张牌的类型
  tiles                   array       
    tile                    vuint     
tile_sets_closed        array         暗杠
  type                    vuint       这几张牌的类型（参考 8010）
</pre>

type
<pre>
0         吃（三张数字连续的数牌）
1         碰（三张一样的数牌或字牌）
2         杠（四张一样的数牌或字牌）
</pre>

h3. D_PlayerTilesClosed 8011 玩家的手牌

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         玩家的座位号
tile_sets_closed        array         暗杠
  type                    vuint       这几张牌的类型
  tiles                   array       
    tile                    vuint 
tiles_closed            array         手牌（如果手牌数除以 3 余 2，最后那张牌就是新摸的）
  tile                    vuint       
</pre>

h3. D_PlayerStatisticRoom 8012 玩家房间统计信息

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_pfid             vuint         某玩家的平台
player_sid              string        某玩家的标识符（player_pfid×player_sid 唯一确定一个玩家）
player_nick             string        玩家的昵称
player_avatar           string        玩家头像的 URL
game_count_won          vuint         该玩家获胜游戏场数
game_count_lost         vuint         该玩家失败游戏场数
chips_initial           vint          该玩家合计带入房间的筹码数
chips_final             vint          该玩家离开房间时的筹码数
</pre>

h3. D_PlayerStatisticCurrent 8013 玩家本局统计信息

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         玩家座位号
score_results           array
  target_tile             vuint       导致该结果的牌
  type                    vuint       牌型，看下面
  flags                   vuint       额外的番，看下面
  chips_delta             vint        筹码数，负数表示输掉，正数表示赢得
  times                   vuint       一炮几响
  src_player_index        vuint       谁点炮（等于上面的 player_index 也就是自己的时候表示自摸）
  auto_index              vuint       表示时间顺序的自增 ID
</pre>

type
<pre>
1                       刮风下雨
2                       查花猪
3                       查大叫
4                       和牌
5                       呼叫转移
6                       退税
</pre>

flags
<pre>
0x00000001              自摸（刮风下雨会用到）
0x00000002              碰碰和
0x00000004              清一色
0x00000008              带幺九
0x00000010              七对
0x00000020              金钩
0x00000040              将对
0x00000080              明杠（刮风下雨会用到）
0x00000100              断幺九
0x00000200              门清
0x00000400              杠上花/炮（如果有自摸标记是杠上花，否则是杠上炮）
0x00000800              点杠花（注意和自摸杠上花区分）
0x01000000              +1 根（龙七对也会用到）
0x02000000              +2 根（龙七对也会用到）
0x04000000              +4 根（十八罗汉）
0x40000000              天和
0x80000000              地和
</pre>

h3. D_RoomObserverHistory 8014 历史旁观玩家

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_pfid             vuint         该座位上玩家的平台，零表示没有玩家
player_sid              string        该座位上玩家的标识符（player_pfid×player_sid 唯一确定一个玩家）
player_nick             string        玩家的昵称
player_avatar           string        玩家头像的 URL
</pre>