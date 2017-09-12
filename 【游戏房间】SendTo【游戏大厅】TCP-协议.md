
h3. Q_RegisterRoomServer(20001) 注册房间服务器 

<pre>
server_id              vuint         游戏服务器ＩＤ，仅作标识用，可重复
server_name            string        游戏服务器名称，仅作标识用，可重复
room_id                vuint         房间ID，新房间请填0，如果大厅服务器连接中断(大厅挂了)，并且先前成功连接并已有房间ID，则指定先前房间ID
roomtype               vuint         房间类型 [0=所有房间]
gametype               vuint         游戏类型 [麻将-血战到底=1001]
listen_client_ip       string        服务于客户端的监听ＩＰ
listen_client_port     vuint         服务于客房端的监听端口


</pre>

返回值：R_RegisterRoomServer
<pre>
room_id                vuint         大厅分配的新房间ID
resume_mode            vuint         如果这个参数非0，则房间服务器须将全部牌局列表发送给大厅，通过Q_ResumeRoom

注：通过这个房间ID，大厅挂了以后， 便可恢复房间ID和场景
</pre>


h3. Q_VerifyUser(20002) 验证玩家是否是已经通过验证的合法玩家 

<pre>
pf_id                  vuint         玩家所在平台ID
pf_acc                 string        玩家所在平台中的帐号ID

</pre>

返回值：R_VerifyUser 
<pre>
is_valid               vuint         返回玩家身份是否有效，有效则为非0，无效则为0

</pre>


h3. Q_GameStart(20004) 通知大厅服务器游戏已经开始

大厅服务器收到这个消息后会把开始游戏的玩家状态锁定住，禁止去玩其它游戏 

<pre>
table_id               vuint         开始游戏的桌子ID
table_sid              string        开始游戏的桌子SID 或者说是 CARD_ID
table_accinfos         array         桌子中现有玩家信息
  pf_id                  vuint       玩家所在平台ID
  pf_acc                 string      玩家平台帐号名称
  coin                   vint        本次游戏玩家带进来了多少筹码（走房间配置，房间没配置就带全部筹码）
  seat_id                vuint       玩家所在牌桌中的坐位ID

</pre>

返回值：R_GameStart 
<pre>
</pre>

h3. Q_GameEnd(20005) 通知大厅服务器游戏已经结束

大厅服务器收到这个消息后会把结束游戏的玩家状态解除锁定，并可以去玩其它游戏了
如果是比赛服务器ID（match_server_id）不为空，则直接将该消息转发给比赛服务器中，继续调度本场比赛

# 重置玩家状态，为空闲状态
# 将本局比赛结果记录到游戏历史记录数据库中
# 更新玩家筹码信息，并保存到游戏数据库中

<pre>
table_id               vuint         结束游戏的桌子ID
table_sid              string        结束游戏的桌子SID 或者说是 CARD_ID
table_type             vuint         桌子类型，参考TABLE_TYPE
match_server_id        vuint         比赛服务器ID
match_room_id          vuint         比赛服务器中的比赛ID
match_group_id         vuint         比赛服务器中的分组ID
match_stage_id         vuint         比赛服务器中的段位ID
match_round_id         vuint         比赛服务器中的次数ID
table_accinfos         array         桌子中现有玩家信息
  pf_id                  vuint       玩家所在平台ID
  pf_acc                 string      玩家平台帐号名称
  is_win                 vuint       本场比赛是否胜利或者是胜利类型
  coin                   vint        本场比赛结果后的筹码变化，基于带进来的筹码数量， 最多不能输超过带进来的值
</pre>

返回值：R_GameEnd
<pre>
</pre>

h3. Q_GameScoreUpdate(20006) 通知大厅服务器玩家分数更新（比赛专用，转发给比赛服务器）

大厅服务器收到这个消息后会把消息直接转发给比赛服务器中， 更新动态排名

<pre>
table_id               vuint         游戏的桌子ID
table_sid              string        游戏的桌子SID 或者说是 CARD_ID
table_type             vuint         桌子类型，参考TABLE_TYPE
match_server_id        vuint         比赛服务器ID
match_room_id          vuint         比赛服务器中的比赛ID
match_group_id         vuint         比赛服务器中的分组ID
match_stage_id         vuint         比赛服务器中的段位ID
match_round_id         vuint         比赛服务器中的次数ID
table_accinfos         array         桌子中现有玩家信息
  pf_id                  vuint       玩家所在平台ID
  pf_acc                 string      玩家平台帐号名称
  coin                   vint        本场比赛结果后的筹码变化，基于带进来的筹码数量， 最多不能输超过带进来的值
</pre>

返回值：R_GameScoreUpdate
<pre>
</pre>
