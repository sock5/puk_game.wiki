
h3. Q_RegisterMatchServer(30001) 注册比赛服务器 

<pre>
server_id              vuint         游戏服务器ＩＤ，仅作标识用，可重复
server_name            string        游戏服务器名称，仅作标识用，可重复
match_id               vuint         比赛服务器ID，新房间请填0，如果大厅服务器连接中断(大厅挂了)，并且先前成功连接并已有房间ID，则指定先前比赛ID
match_type             vuint         比赛类型 [0=所有房间]
gametype               vuint         游戏类型 [麻将-血战到底=1001]
listen_client_ip       string        服务于客户端的监听ＩＰ
listen_client_port     vuint         服务于客房端的监听端口


</pre>

返回值：R_RegisterMatchServer
<pre>
match_id               vuint         大厅分配的新比赛服务器ID
resume_mode            vuint         如果这个参数非0，则房间服务器须将全部牌局列表发送给大厅，通过Q_ResumeRoom

注：通过这个房间ID，大厅挂了以后， 便可恢复比赛服务器ID和场景
</pre>

