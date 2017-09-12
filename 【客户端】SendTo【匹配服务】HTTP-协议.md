
[[通用错误码]]


h3. *** 登陆匹配服务器(仅限通过大厅进入匹配的用户)

玩家连接匹配服务器成功后，需要发送该消息进行身份验证，验证成功后，玩家才可以进行后续操作
如果玩家未曾通过大厅服务器锁定到当前比赛服务器， 那么该比赛服务器将会拒绝该玩家的的登陆, 并断开该玩家的连接
参考客户端到大厅URL协议中的 start_matching 协议项

请求消息：CG_Login_REQ(20001)
<pre>
pf_id                     vuint         玩家平台ID
pf_acc                    string        玩家帐号ID
token                     string        玩家TOKEN
</pre>


返回消息：CG_Login_REP(20002)
<pre>
空
</pre>

---

h3. *** 登出匹配服务器

用于离开报道及取消匹配， 玩家断开SESSION会自动移除玩家的报道， 或者发送这个消息离开报道

请求消息：CG_Logout_REQ(20003)
<pre>
空
</pre>


返回消息：CG_Logout_REP(20004)
<pre>
空
</pre>

---

h3. *** 开始匹配游戏请求 

玩家登陆成功以后，通过这个消息进行开始匹配操作，一旦开始成功，
服务器在匹配到人以后，会下发CG_Matched_CMD告诉玩家匹配成功了。

请求消息：CG_Matching_REQ(20005)
<pre>
game_type                 vuint         匹配游戏的类型
</pre>


返回消息：CG_Matching_REP(20006)
<pre>
need_time_sec             vuint         匹配游戏大概所需要的时间(秒)
</pre>


---


h3. *** 匹配游戏成功 

当玩家收到CG_Matched_CMD消息以后，说明成功匹配到了狼人杀12人局
该消息里包含了所有玩家的帐号，昵称，头像等信息。

通知消息：GC_Matched_CMD(20101)
<pre>
mates_room_id             vuint         匹配游戏的房间ID
list_accs                 array         匹配游戏的类型
  pf_id                     vuint       玩家平台ID
  pf_acc                    string      玩家帐号ID
  nick                      string      玩家昵称
  faceurl                   string      玩家头像URL
cd_sec                    vuint         倒计时，多少秒后开始进入游戏，到时会收到GC_GotoGame_NTF消息
</pre>


---

h3. *** 成功匹配后的举手准备

服务器的匹配成功有两种匹配方式，一种默认不举手，一种默认举手， 这里说的是前者
当玩家收到CG_Matched_CMD消息以后，玩家会收到一个12人举手状态的列表
当然，玩家也需要发送CG_Ready_REQ这个消息告诉服务器自己准备就绪

请求消息：CG_Ready_REQ(20007)
<pre>
mates_room_id             vuint         先前为我分配的匹配房间ID
</pre>


返回消息：CG_Ready_REP(20008)
<pre>
空
</pre>

---

h3. *** 退出本次匹配

服务器的匹配成功有两种匹配方式，一种默认不举手，一种默认举手， 这里说的是后者
当玩家收到CG_Matched_CMD消息以后，玩家会收到一个12人举手状态的列表
如果成功匹配后的默认状态为举手状态，
则发可以使用下面的消息退出本次匹配，服务器会取消本次12人所有匹配，所有人重新进行匹配

请求消息：CG_UnReady_REQ(20009)
<pre>
mates_room_id             vuint         先前为我分配的匹配房间ID
</pre>


返回消息：CG_UnReady_REP(20010)
<pre>
空
</pre>

广播消息：GC_MatchClosed_NTF(20201)
<pre>
mates_room_id             vuint         自己关联的这个匹配房间已被服务器关闭
</pre>

---

广播消息：GC_Ready_NTF(20202)
    一旦有玩家成功举手以后，服务器会下发这个通知消息给匹配12人，更新有人举手状态
<pre>
list_accs                 array         匹配玩家数组
  status                    vuint       匹配玩家状态，0=未举手，1=已举手
</pre>

---

h3. *** 所有玩家举手成功，通知进入游戏服务器进行游戏 

当所有玩家都举手就绪以后，会下发这个通知消息，告诉玩家前往游戏服务器进行游戏
玩家前往目标游戏服务器进行游戏后， 就可以与匹配服务器断开连接了。

广播消息：GC_GotoGame_NTF(20203)
<pre>
room_id                   vuint             已开好游戏房间的ID
room_ip                   string            已开好游戏房间的服务器IP地址
room_port                 vuint             已开好游戏房间的服务器端口地址
</pre>

