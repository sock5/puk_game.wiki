
h3. HR_CreateTable_SYN（24001） 请求创建牌局 

<pre>
table_name             string        牌局名称
game_type              vuint         游戏类型 [麻将-血战到底=1001]
table_type             vuint         桌子类型，参考TABLE_TYPE, 是游戏桌子还是比赛桌子
match_server_id        vuint         比赛桌子专用，记录了比赛服务器ID
match_room_id          vuint         比赛桌子专用，记录了比赛服务器中的比赛房间ID
match_group_id         vuint         比赛桌子专用，记录了比赛服务器中的比赛房间中的分组ID，1->playercount/4
match_stage_id         vuint         比赛桌子专用，记录了本次比赛是第几轮比赛
match_round_id         vuint         比赛桌子专用，记录了本次比赛是第几局比赛
create_pfid            vuint         创建者平台ID
create_acc             string        创建者帐号名
limit_acc s            array         限制只能这些帐号进入牌桌进行游戏，为空则不限制
  pf_id                  vuint       限制玩家平台ID
  pf_acc                 string      限制玩家帐号名称
  nick                   string      比赛房间专用，固定进入玩家的昵称
  faceurl                string      比赛房间专用，固定进入玩家的头像
  coin                   vint        比赛房间专用，固定进入玩家的当前积分
limit_password         string        房间密码，为空则不需要密码
limit_look             vuint         旁观限制，是否允许其它人进行旁观
limit_coin             vuint         游戏筹码限制
game_param             string        游戏详细规则配置
debug_param            string        调试专用参数，仅DEBUG版本中生效

</pre>
返回值：HR_CreateTable_ACK
<pre>
table_index            vuint         房间服务器中的桌子流水号(唯一ID)
</pre>


h3. HR_KillTable_SYN（24002） 结束某个牌局 

<pre>
table_id               vuint         房间服务器中的桌子ID
table_sid              string        房间服务器中的桌子SID
</pre>

返回值：HR_KillTable_ACK
<pre>

</pre>




h3. HR_JoinTable_SYN（24003） 请求加入牌局 

<pre>
table_id               string        房间服务器中的桌子ID
join_pfid              vuint         加入者平台ID
join_acc               string        加入者帐号名
join_nick              string        加入者昵称
join_faceurl           string        加入者头像URL
join_coin              vint          加入者携带筹码数量
join_type              vuint         加入方式，0=旁观模式，1=游戏模式
</pre>

返回值：HR_JoinTable_ACK
<pre>

注：房间服务器只维护玩家的平台ID，帐号名称信息，其它详细信息数据一律不需要关心
    任何游戏中的人断线重连的话，同样走这条消息恢复牌局
</pre>







