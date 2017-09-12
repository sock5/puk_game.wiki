
[[通用错误码]]


h3. *** 登陆游戏服务器

玩家连接游戏服务器成功后，需要发送该消息进行身份验证，验证成功后，玩家才可以进行后续操作
玩家不报名，也可以直接登陆到本游戏服务器中，此时游戏服务器会反向向大厅查询玩家的TOKEN是否合法

请求消息：CR_Login_REQ(40001)
<pre>
pf_id                     vuint         玩家平台ID
pf_acc                    string        玩家帐号ID
token                     string        玩家TOKEN
</pre>


返回消息：CR_Login_REP(40002)
<pre>
空
</pre>

---

h3. *** 加入某桌游戏


请求消息：CR_EnterTable_REQ(40003)
<pre>
table_id                  vuint         游戏桌子ID
</pre>


返回消息：CR_EnterTable_REP(40004)
<pre>
anchor_group_id           string        主播聊天群ID（如有此ID，则说明是主播房间）
anchor_cover_url          string        房间的封面ID
anchor_gps_addr           string        主播的GPS地址
anchor_push_url           string        主播的推流地址
anchor_pull_url           string        主播的拉流地址
anchor_play_url           string        主播的播放地址
gamers_push_url           string        玩家的推流地址
gamers_pull_url           string        玩家的拉流地址
gamers_play_url           string        玩家的播放地址
</pre>



返回消息：RC_PlayerReady_NTF(40001)
<pre>
list_accs                 array         玩家列表（12个）
  pf_id                     vuint       玩家平台ID
  pf_acc                    string      玩家帐号ID
  nick                      string      玩家昵称
  faceurl                   string      玩家头像URL
  is_ready                  vuint       准备状态，0=未准备，1=准备好了
</pre>


---

h3. *** 本桌游戏的举手准备

举手准备游戏，仅限有房主的房间（玩家创建的房间）

请求消息：CR_ReadyGame_REQ(4005)
<pre>
table_id                  vuint         游戏桌子ID
</pre>


返回消息：CR_ReadyGame_REP(4006)
<pre>
空
</pre>

返回消息：RC_PlayerReady_NTF(40001)
<pre>
list_accs                 array         玩家列表（12个）
  pf_id                     vuint       玩家平台ID
  pf_acc                    string      玩家帐号ID
  nick                      string      玩家昵称
  faceurl                   string      玩家头像URL
  is_ready                  vuint       准备状态，0=未准备，1=准备好了
</pre>

---

h3. *** 取消本桌游戏中的举手准备

取消本桌游戏中的举手准备，仅限有房主的房间（玩家创建的房间）

请求消息：CR_UnReadyGame_REQ(4007)
<pre>
table_id                  vuint         游戏桌子ID
</pre>


返回消息：CR_UnReadyGame_REP(4008)
<pre>
空
</pre>


返回消息：RC_PlayerReady_NTF(40001)
<pre>
list_accs                 array         玩家列表（12个）
  pf_id                     vuint       玩家平台ID
  pf_acc                    string      玩家帐号ID
  nick                      string      玩家昵称
  faceurl                   string      玩家头像URL
  is_ready                  vuint       准备状态，0=未准备，1=准备好了
</pre>

---

h3. *** 开始本桌游戏

必须是房主创建的游戏才会使用这个消息，自动匹配到的房间无此流程
如果本房间的人数满员（到达12人）以后，便可以发送这个消息开始游戏

请求消息：CR_StartGame_REQ(40009)
<pre>
table_id                  vuint         游戏桌子ID
</pre>


返回消息：CR_StartGame_REP(40010)
<pre>
空
</pre>

返回消息：RC_GameStart_NTF(40002)
收到这个消息，说明游戏已经正式开始了。
<pre>
list_accs                 array         玩家列表（12个）
  pf_id                     vuint       玩家平台ID
  pf_acc                    string      玩家帐号ID
  nick                      string      玩家昵称
  faceurl                   string      玩家头像URL
</pre>


---

