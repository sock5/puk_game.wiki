
h3. Q_CreateMatch（50001） 请求创建比赛 

<pre>
match_name             string        比赛名称
match_type             vuint         比赛类型，保留
game_type              vuint         游戏类型 [麻将-血战到底=1001]
create_pfid            vuint         创建者平台ID
create_acc             string        创建者帐号名
limit_acc s            array         限制只能这些帐号进入牌桌进行游戏，为空则不限制
  pf_id                  vuint       限制玩家平台ID
  pf_acc                 string      限制玩家帐号名称
limit_password         string        房间密码，为空则不需要密码
limit_coin             vuint         游戏筹码限制

</pre>
返回值：R_CreateMatch
<pre>
match_index            vuint         比赛服务器中的比赛流水号(唯一ID)
</pre>

h3. Q_EnterMatch（50002） 报名比赛

<pre>
match_uid              string        比赛服务器中的赛场ID
join_pfid              vuint         加入者平台ID
join_acc               string        加入者帐号名
join_nick              string        加入者昵称
join_faceurl           string        加入者头像URL

</pre>

返回值：R_EnterMatch
<pre>
match_index            vuint         比赛服务器中的比赛流水号(唯一ID)
</pre>


h3. Q_LeaveMatch（50003） 取消报名比赛

在SNG中断开与比赛的TCP连接会自动取消报名， MTT中必须发这个消息才能取消报名

<pre>
match_uid              string        比赛服务器中的赛场ID
join_pfid              vuint         加入者平台ID
join_acc               string        加入者帐号名
join_nick              string        加入者昵称

</pre>

返回值：R_LeaveMatch
<pre>
match_index            vuint         比赛服务器中的比赛流水号(唯一ID)
</pre>

h3. Q_StartMatch（50004） 立即开始比赛(必须是本玩家创建的SNG_GO比赛)

<pre>
operator_pfid          vuint         开赛者平台ID
operator_acc           string        开赛者帐号名
match_id               vuint         比赛RoomID

</pre>
返回值：R_StartMatch
<pre>
空
</pre>

---

h3. CM_KICKUSER_CMD（5601） 提示玩家已被服务器踢掉（服务器不会关闭socket）

<pre>
reason                 string         被踢掉的原因，重复登陆，服务器原因等

</pre>
返回值：无
<pre>
空
</pre>
