
h3. D_PlayerStatisticCurrent 8013 玩家本局统计信息

<pre>
room_pfid               vuint         房间所属平台
room_sid                string        指定房间标识符（room_pfid×room_sid 唯一确定一个房间）
player_index            vuint         玩家座位号
score_results           array
  target_tile             vuint       导致该结果的牌
  type                    vuint       牌型，看下面                             <------------本字段延用，但是内容为当前玩家的软花+硬花总数
  flags                   vuint       额外的番，看下面
  chips_delta             vint        筹码数，负数表示输掉，正数表示赢得
  times                   vuint       一炮几响
  src_player_index        vuint       谁点炮（等于上面的 player_index 也就是自己的时候表示自摸）
  auto_index              vuint       表示时间顺序的自增 ID
</pre>

type                                   <-----------------本字段已弃用，改成了软硬花数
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
