
[[通用错误码]]

*两端交互均为不对等交互， 不再区分Q_ 和 R_, 所有消息类型均为 CMD_ (C_)*
<pre>
所以：5000-5500 间的消息为客户端发给比赛服务器的消息
      5501-6000 间的消息为比赛服务器发给客户端的消息
</pre>


h3. 报道比赛(仅限通过大厅报名用户) 5001

玩家连接比赛服务器成功后，需要发送该消息进行身份验证，验证成功后，玩家将自动加入先前在大厅中请求的比赛队列
如果玩家未曾通过大厅服务器锁定到当前比赛服务器， 那么该比赛服务器将会拒绝该玩家的的登陆, 并断开该玩家的连接

* CM_EnterMatch
<pre>
pf_id                     vuint         玩家平台ID
pf_acc                    string        玩家帐号ID
token                     string        玩家TOKEN
match_id                  vuint         玩家报道的目标比赛ID
</pre>

h3. 取消比赛报名(限已报道过的玩家，适用于MTT比赛类型) 5002

玩家通过这个消息取消先前的报名，大厅会自动发消息给大厅取消玩家报名状态
如果玩家主动断开了与比赛服务器的连接的话，如果是SNG模式的比赛，服务器也会自动取消比赛报名

* CM_LeaveMatch
<pre>
match_id                  vuint         玩家取消报名的目标比赛ID
</pre>


h3. 关注比赛(限未报名/报道的用户) 5003

如果玩家仅仅想关注某场比赛， 可以通过这条消息进行关注
玩家只要从CARD中取得比赛的IP和端口，直连过来，并发送该消息就可以完成关注比赛流程了
玩家可以同时关注多场比赛（限未报名的比赛）
两种情况下取消关注比赛：
    1. 玩家主动发送了CM_IgnoreMatch消息来主动取消关注
    2. 玩家断开了与比赛服务器的连接，此时服务器会立即取消玩家所有关注过的比赛

* CM_FollowMatch
<pre>
pf_id                     vuint         玩家平台ID(由客户端提供, 并未验证)
pf_acc                    string        玩家帐号ID(由客户端提供, 并未验证)
token                     string        玩家TOKEN (由客户端提供, 并未验证)
nick                      string        玩家的昵称(由客户端提供, 并未验证)
face                      string        玩家的头像(由客户端提供, 并未验证)
match_id                  vuint         玩家想要关注的比赛
</pre>


h3. 取消关注比赛(限已关注比赛的玩家) 5004

取消关注比赛, 玩家通过CM_FollowMatch消息关注比赛以后，通过此消息主动取消先前关注过的比赛

* CM_IgnoreMatch
<pre>
match_id                  vuint         玩家想要取消关注的比赛
</pre>

h3. 开始某场比赛（仅限SNG_GO, MTT_GO类型比赛) 5005

可以通过这个消息开始自己已报道的比赛（必须自已所建立的比赛）
也可能发HTTP请求给大厅， 通过大厅开启自己手动创建的任何限制类型的比赛

* CM_StartMatch
<pre>
空消息
</pre>

h3. 比赛报道或关注比赛的通知（对应5001，5003的返回消息） 5501

* D_Login
<pre>
room_id                   vuint        比赛房间ID
room_name                 string       比赛房间名称
creator_pfid              vuint        房间创建者PFID
creator_pfacc             string       房间创建者PFACC
creator_nick              string       房间创建者昵称
creator_face              string       房间创建者头像
is_blank_flag             vuint        玩家是否轮空状态中，1=轮空，调度中=0
room_sid                  string       先前的游戏房间SID    (断线重连专用)
room_server_ip            string       先前的游戏房间IP     (断线重连专用)
room_server_port          vuint        先前的游戏房间PORT   (断线重连专用)
user_max                  vuint        比赛房间最大人数上限
create_time               vuint        比赛创建时间
start_time                vuint        比赛开始时间 （MTT比赛类型专用）
</pre>


h3. 通知/更新当前比赛的人数 5502

当玩家数量发生变化以后，发送这个消息给所有报名比赛的玩家
注：此消息为MTT比赛类型专用消息

* D_MatchUserCount
<pre>
user_count                vuint         当前比赛最新报名的人数
start_time                vuint         预计开赛时间
</pre>

h3. 通知当前比赛已报名玩家列（仅在报名期间通知此消息） 5503

玩家登陆比赛服务器成功后， 比赛服务器会自动下发这条消息， 通知玩家现在已报名玩家的数量

* D_MatchUserList
<pre>
list_accs                 array         报名玩家列表
  pf_id                     vuint       报名玩家平台ID
  pf_acc                    string      报名玩家平台帐号
  nick                      string      报名玩家昵称
  faceurl                   string      报名玩家头像URL
</pre>

h3. 通知有新的玩家报名参加了该比赛 5504

玩家登陆比赛服务器成功后， 比赛服务器会自动下发D_MatchUserList消息， 通知玩家现在已报名玩家的数量
从那以后， 有新的玩家， 都会走这条消息通知客户端有新的玩家加入比赛

* D_MatchUserEnter
<pre>
pf_id                     vuint         报名玩家平台ID
pf_acc                    string        报名玩家平台帐号
nick                      string        报名玩家昵称
faceurl                   string        报名玩家头像URL
</pre>

h3. 通知有老的玩家离开了该比赛 5505

玩家登陆比赛服务器成功后， 比赛服务器会自动下发D_MatchUserList消息， 通知玩家现在已报名玩家的数量
从那以后， 如果有老的玩家退出比赛，都会走这条消息到客户端进行通知

* D_MatchUserLeave
<pre>
pf_id                     vuint         报名玩家平台ID
pf_acc                    string        报名玩家平台帐号
</pre>

h3. 通知比赛已正式开始 5506

开始条件：
* SNG模式报名玩家已达到上限
* SNG模式创建者手动点击了开始比赛
* MTT模式时间已到

* D_MatchStart
<pre>
match_id                  vuint         比赛ID
user_count                vuint         当前比赛最新报名的人数
</pre>

h3. 通知玩家前往游戏服务器进行游戏 5507

* D_StageEnter
<pre>
match_id                  vuint         比赛房间ID
card_id                   string        比赛卡片ID
room_sid                  string        游戏房间UUID
stage_id                  vuint         级别ID，预选赛为0，决赛后从1开始，每晋级一次都会淘汰一半玩家
round_id                  vuint         局数ID，预选赛从1开始，决赛后每晋级一级都会清回到1
leave_count               vuint         本局比赛总玩家
score                     vint          我的底分
listen_ip                 string        目标游戏服务器IP
listen_port               vuint         目标游戏服务器端口
</pre>


h3. 通知比赛中途已被淘汰出局 5508

* D_MatchOver
<pre>
match_id                  vuint         比赛房间ID
user_total                vuint         报名总玩家
user_remain               vuint         剩余玩家总数
stage_id                  vuint         淘汰时的级别ID，预选赛为0，决赛后从1开始，每晋级一次都会淘汰一半玩家
round_id                  vuint         淘汰时的局数ID，预选赛从1开始，决赛后每晋级一级都会清回到1
self_rank                 vuint         淘汰时的自己排名
kick_rank                 vuint         淘汰时所需的晋级排名
self_score                vint          淘汰时的自己积分
kick_score                vint          淘汰时所需的晋级积分
</pre>


h3. 通知比赛正式结束 5509

* D_MatchEnd
<pre>
match_id                  vuint         比赛房间ID
stage_id                  vuint         总比赛局数(id)
self_rank                 vuint         结束时的自己排名
user_count                vuint         报名总玩家
</pre>


h3. 通知比赛排名变化 5510

* D_MatchRank
<pre>
match_id                  vuint         比赛房间ID
rank_num                  vuint         玩家名次
list_accs                 array         所有游戏玩家排名列表
  pf_id                     vuint       排名玩家平台ID
  pf_acc                    string      排名玩家平台帐号
  nick                      string      排名玩家的昵称
  score                     vint        排名分数
base_score                vint          本局底分
over_score                vint          本局淘汰分
</pre>


h3. 通知比赛进度信息 5511

每完成一桌比赛，都会下发这个消息，告诉玩家当前比赛进度，前端可以通知玩家当前场次的整体进度
玩家在游戏比赛正始以后进入的话，收到D_LOGIN后，同样会收到这个消息的

* D_MatchProgress
<pre>
match_id                  vuint         比赛房间ID
stage_id                  vuint         比赛场次
finish_table              vuint         本场已完成的比赛数量
total_table               vuint         本场总共有多少比赛数量
remain_user_count         vuint         截至目前，还剩多少玩家正在比赛
user_count                vuint         整场比赛报名玩家总数
</pre>



