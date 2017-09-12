
[[通用错误码]]

h3. back_match_info_list 获得大厅中所有现存比赛列表, 该列表不含已结束的比赛

<pre>
key                     string        口令[xxgame]
match_type              vuint         比赛类型 [-1=所有房间， 1=SNG,2=SNG_GO,3=MTT,4=MTT_GO]
game_type               vuint         游戏类型 [0=所有游戏，麻将-血战到底=1001,麻将-血流成河=1002]

例：
http://192.168.1.222:10952/back_match_info_list?key=xxgame&match_type=-1&game_type=0
</pre>


返回值：
<pre>
server_id             vuint          比赛服务器ID
match_id              vuint          比赛房间ID
card_id               vuint          比赛卡片ID
match_name            string         比赛房间名称
match_desc            string         比赛相关说明或描述
match_type            vuint          比赛类型[1=SNG,2=SNG_GO,3=MTT,4=MTT_GO]
game_type             vuint          游戏类型[麻将-血战到底=1001,麻将-血流成河=1002]
create_pfid           vuint          创建玩家PFID
create_acc            string         创建玩家ACC
user_min              vuint          本场比赛最小人数限制，小于这个人数则直接结束比赛
user_count            vuint          比赛房间最大可容纳人数
state                 vuint          比赛服务器当前状态, 0=空闲，1=开始，2=结束
banner_url1           string         比赛大广告的URL
banner_url2           string         比赛小广告的URL       
reward_json           string         比赛奖励配置

例：
{"err_code":0,"params":
    {
        "Match1":{"card_id":"Card53013","create_acc":"CM53013","create_time":1494672929,"game_type":"1001","match_id":"1001","match_name":"CreatorMake(8)","match_type":"2","server_id":"10001","state":"0","user_count":"8"},
        "Match2":{"card_id":"Card26727","create_acc":"CM26727","create_time":1494672930,"game_type":"1001","match_id":"1002","match_name":"CreatorMake(8)","match_type":"2","server_id":"10001","state":"1","user_count":"8"},
        "Match3":{"card_id":"Card73557","create_acc":"CM73557","create_time":1494672937,"game_type":"1001","match_id":"1003","match_name":"CreatorMake(8)","match_type":"2","server_id":"10001","state":"0","user_count":"8"},
        "Match4":{"card_id":"Card13189","create_acc":"CM13189","create_time":1494672937,"game_type":"1001","match_id":"1004","match_name":"CreatorMake(8)","match_type":"2","server_id":"10001","state":"0","user_count":"8"}
    }
}
</pre>

---

h3. back_match_schema_create 通过后台创建新的可循环比赛


<pre>
key                    string        口令
match_name             string        比赛名称，PUK聊天卡片中显示这个名字
match_desc             string        比赛相关说明或描述
user_min               vuint         本场比赛最小人数限制，小于这个人数则直接结束比赛
match_user             vuint         比赛玩家数量，这个数量会显示在卡片上，创建时生成， 比赛最大支持玩家数量，这个数量会显示在卡片上，创建时生成

match_type             vuint         比赛类型，SNG=1, SNG_GO=2, MTT=3, MTT_GO=4 (这里仅支持1和3类型)
game_type              vuint         比赛游戏类型 [麻将-血战到底=1001， 麻将-血流成河=1002]
need_gem               vuint         报名费用(所需钻石)
schema_start_time      vuint         比赛开始时间，时间戳(MTT_GO类型专用)
schema_end_time        vuint         比赛结束时间，时间戳，仅在这个时间段内，才循环开赛
match_start_time       vuint         比赛开始时间，时间戳
interval_time          vuint         每场比赛绝对的偏移时间（单位：S）
valid                  vuint         该计划是否生效状态
banner_url1            string        比赛大广告的URL
banner_url2            string        比赛小广告的URL       
reward_json            string        比赛奖励配置

game_param             string        游戏玩法规则，直接转发给RoomServer进行解析, 多选项时使用空格拆分
    血流成河专用游戏选项
        3              strcat        允许换三张
        t              strcat        允许呼叫转移
        z              strcat        允许自摸加底
        k              strcat        允许自摸翻倍
        d              strcat        允许点杠后杠上花算放杠的人点炮（否则算自摸）
        y              strcat        允许全幺九
        x              strcat        允许断幺九
        j              strcat        允许将对（全二五八）
        q              strcat        允许门清
        r              strcat        允许天地和
        b              strcat        封顶 8x
        c              strcat        封顶 16x
        e              strcat        封顶 32x
        (将以上所有选项拼成一个字符串项目，如:3tz，所传的字符串内容就为(选项=内容)：3tz)：

URL示例：
http://192.168.1.222:10952/back_match_schema_create?key=xxgame&match_name=我的比赛&match_user=128&match_type=3&game_type=1001&need_gem=0&valid=1&schema_start_time=1495518287&schema_end_time=1496518287&match_start_time=1495519287&interval_time=3600&banner_url1=&banner_url2=&reward_json=
</pre>

返回值：
<pre>
    无
</pre>

---

h3. back_match_schema_modify 通过后台创建新的可循环比赛


<pre>
key                    string        口令
dbid                   vuint         要修改计划的唯一ID （DBID）
match_name             string        比赛名称，PUK聊天卡片中显示这个名字
match_desc             string        比赛相关说明或描述
user_min               vuint         本场比赛最小人数限制，小于这个人数则直接结束比赛
match_user             vuint         比赛玩家数量，这个数量会显示在卡片上，创建时生成， 比赛最大支持玩家数量，这个数量会显示在卡片上，创建时生成

match_type             vuint         比赛类型，SNG=1, SNG_GO=2, MTT=3, MTT_GO=4
game_type              vuint         比赛游戏类型 [麻将-血战到底=1001， 麻将-血流成河=1002]
need_gem               vuint         报名费用(所需钻石)
schema_start_time      vuint         比赛开始时间，时间戳(MTT_GO类型专用)
schema_end_time        vuint         比赛结束时间，时间戳，仅在这个时间段内，才循环开赛
match_start_time       vuint         比赛开始时间，时间戳
interval_time          vuint         每场比赛绝对的偏移时间（单位：S）
valid                  vuint         该计划是否生效状态
banner_url1            string        比赛大广告的URL
banner_url2            string        比赛小广告的URL       
reward_json            string        比赛奖励配置
game_param             string        游戏玩法规则，直接转发给RoomServer进行解析, 多选项时使用空格拆分

URL示例：
http://192.168.1.222:10952/back_match_schema_create?key=xxgame&dbid=1&match_name=我的比赛&match_user=128&match_type=2&game_type=1001&need_gem=0&valid=1&schema_start_time=1495518287&schema_end_time=1496518287&match_start_time=1495519287&interval_time=3600&banner_url1=&banner_url2=&reward_json=
</pre>

返回值：
<pre>
    无
</pre>

---

h3. back_match_schema_delete 删除某个定时开赛计划


<pre>
key                    string        口令
dbid                   string        该计划的唯一ID

URL示例：
http://192.168.1.222:10952/back_match_schema_delete?key=xxgame&dbid=1
</pre>
返回值：
<pre>
    无
</pre>



---

h3. back_match_schema_list 返回所有定时开赛计划列表

<pre>
key                     string        口令

例：
http://192.168.1.222:10952/back_match_schema_list?key="xxgame"&match_type=-1&game_type=0
</pre>



返回值：
<pre>
db_id                 vuint          计划唯一ID
match_name            string         比赛房间名称
match_desc            string         比赛相关说明或描述
match_type            vuint          比赛类型[1=SNG,2=SNG_GO,3=MTT,4=MTT_GO]
game_type             vuint          游戏类型[麻将-血战到底=1001,麻将-血流成河=1002]
need_gem              vuint          报名费用(所需钻石)
schema_start_time     vuint          比赛开始时间，时间戳(MTT_GO类型专用)
schema_end_time       vuint          比赛结束时间，时间戳，仅在这个时间段内，才循环开赛
match_start_time      vuint          比赛开始时间，时间戳
interval_time         vuint          每场比赛绝对的偏移时间（单位：S）
user_min              vuint          本场比赛最小人数限制，小于这个人数则直接结束比赛
user_count            vuint          比赛房间最大可容纳人数
game_param            string         游戏玩法规则，直接转发给RoomServer进行解析, 多选项时使用空格拆分
banner_url1           string         比赛大广告的URL
banner_url2           string         比赛小广告的URL       
reward_json           string         比赛奖励配置

例：
{"err_code":0,"params":
    {
    "Schema1":{"game_param":"","game_type":"1001","interval_time":"3600","match_name":"官方比赛","match_type":"2","schema_end_time":0,"schema_start_time":147037277272727,"user_count":"128"},
    "Schema2":{"game_param":"","game_type":"1001","interval_time":"3600","match_name":"官方比赛","match_type":"2","schema_end_time":0,"schema_start_time":147037277272727,"user_count":"128"},
    "Schema3":{"game_param":"","game_type":"1001","interval_time":"3600","match_name":"官方比赛","match_type":"2","schema_end_time":0,"schema_start_time":147037277272727,"user_count":"128"}
    }
}
</pre>