
h2. 测试地址

http://192.168.1.222:10952/[接口名称]?pfid=[平台ID]&acc=[帐号ID]&token=[令牌] & [协议附加内容]

请求参数
<pre>
pfid             Number        指定账号的来源平台（微信，Puk 等） [Puk=1]
acc              String        指定玩家的授权 ID，作为账号的唯一标识符使用（从第三方 SDK 获取）
token            String        指定玩家账号的授权令牌（从第三方 SDK 获取）
</pre>

*备注：以下所有HTTP请求必须带有上述3个共用参数，缺一不可*


h2. 接口说明：

[[通用错误码]]


h3. table_list 获得大厅中所有现存游戏列表

<pre>
table_type              vuint         桌子类型 [-1=所有桌子， 1=标准游戏,2=比赛中的游戏,4=匹配好的游戏]， 可按位组合请求
game_type               vuint         游戏类型 参考GAME_TYPE, 如需获得所有游戏列表，则此参数填0
table_id                vuint         如果为0或空则返回所有游戏桌子列表，如果非0，则返回这一局游戏的详细信息

例：
http://192.168.1.222:10952/table_list?pfid=1&acc=user005&token=ABCDEFG&table_type=-1&game_type=0
</pre>


返回值：
<pre>
server_id             vuint          游戏服务器ID
table_id              vuint          游戏桌子ID
card_id               vuint          游戏卡片ID
user_count            vuint          游戏桌子当前人数
table_name            string         游戏桌子名称
table_desc            string         游戏桌子描述
table_type            vuint          桌子类型[1=标准游戏,2=比赛中的游戏,4=匹配好的游戏]
game_type             vuint          游戏类型[狼人杀=101，麻将-血战到底=1001,麻将-血流成河=1002]
create_time           vuint          游戏桌子的创建时间
expire_time           vuint          游戏桌子的到期时间
close_time            vuint          游戏桌子的关闭时间
create_pfid           vuint          创建玩家PFID
create_acc            string         创建玩家ACC
state                 vuint          比赛服务器当前状态, 0=空闲，1=开始，2=结束

例：
{
    "err_code":0,"params":
    {
        "Table1":
        {
"card_id":"3001","close_time":0,"create_pfacc":"user001","create_pfid":1,"create_time":1499759315,"expire_time":1499759315,"game_type":"101","server_id":"10001","state":"0","table_id":"3001","table_name":"鎴戠殑鐙间汉鏉€鎴块棿","table_type":"1","user_count":"12"},
        "Table2":
        {
"card_id":"3002","close_time":0,"create_pfacc":"user001","create_pfid":1,"create_time":1499759325,"expire_time":1499759325,"game_type":"101","server_id":"10001","state":"0","table_id":"3002","table_name":"鎴戠殑鐙间汉鏉€鎴块棿","table_type":"1","user_count":"12"
        }
    }
}
</pre>



h3. match_list 获得大厅中所有现存比赛列表

<pre>
match_type              vuint         比赛类型 [-1=所有房间， 1=SNG,2=SNG_GO,3=MTT,4=MTT_GO]
game_type               vuint         游戏类型 [0=所有游戏，麻将-血战到底=1001,麻将-血流成河=1002]
match_id                vuint         如果为0或空则返回所有MTT列表，如果非0，则返回这一场比赛的详细信息

例：
http://192.168.1.222:10952/match_list?pfid=1&acc=user005&token=ABCDEFG&match_type=-1&game_type=0
</pre>


返回值：
<pre>
server_id             vuint          比赛服务器ID
match_id              vuint          比赛房间ID
card_id               vuint          比赛卡片ID
need_gem              vuint          比赛报名费用
enter_count           vuint          本场比赛已报名的人数
user_count            vuint          比赛房间最大可容纳人数
match_name            string         比赛房间名称
match_desc            string         比赛房间描述
match_type            vuint          比赛类型[1=SNG,2=SNG_GO,3=MTT,4=MTT_GO]
game_type             vuint          游戏类型[麻将-血战到底=1001,麻将-血流成河=1002]
game_param            string         游戏规则字符串
create_time           vuint          比赛的创建时间
start_time            vuint          比赛的开始时间（MTT专用）
create_pfid           vuint          创建玩家PFID
create_acc            string         创建玩家ACC
create_nick           string         创建玩家昵称
create_face           string         创建玩家头像
state                 vuint          比赛服务器当前状态, 0=空闲，1=开始，2=结束
banner_url1           string         比赛大广告的URL
banner_url2           string         比赛小广告的URL       
reward_json           string         比赛奖励配置
server_ip             string         比赛所在服务器IP地址
server_port           vuint          比赛所在服务器端口地址

例：
{"err_code":0,"params":
    {
        "Match1":{"banner_url1":"","banner_url2":"","card_id":"Card82164","create_acc":"CM82164","create_pfid":1,"create_time":1498199701,"enter_count":0,"game_param":"","game_type":"1001","match_desc":"","match_id":"1001","match_name":"鎴戠殑姣旇
            禌","match_type":"2","need_gem":0,"reward_json":"","server_id":"10001","server_ip":"192.168.1.225","server_port":5001,"start_time":0,"state":0,"user_count":8},
        "Match2":{"banner_url1":"","banner_url2":"","card_id":"Card21504","create_acc":"CM21504","create_pfid":1,"create_time":1498199703,"enter_count":0,"game_param":"","game_type":"1001","match_desc":"","match_id":"1002","match_name":"鎴戠殑姣旇
            禌","match_type":"2","need_gem":0,"reward_json":"","server_id":"10001","server_ip":"192.168.1.225","server_port":5001,"start_time":0,"state":0,"user_count":8}
    }
}
</pre>


h3. roomlist 获得房间服务器列表

<pre>
roomtype               vuint         房间类型 [0=所有房间]
gametype               vuint         游戏类型 [麻将-血战到底=1001]

例：
http://192.168.1.222:10952/roomlist?pfid=1&acc=user001&token=ABCDEFG&roomtype=0&gametype=1001
</pre>

返回值：
<pre>
id                    vuint          房间ID
name                  string         房间名字
lsip                  string         房间服务客户端的IP
lsport                string         房间服务客户端的端口

例：
{"err_code":0,"err_msg":"err_msg","params":
    {
        "Room1":
        {
            "id":10001,
            "lsip":"192.168.1.222",
            "lsport":10953,
            "name":"local server (222)"
        }
        "Room2":
        {
            "id":10002,
            "lsip":"192.168.1.222",
            "lsport":10953,
            "name":"local server (333)"
        }

    }
}
</pre>

h3. enter_list 获得自己当前已加入的房间， 比赛列表

<pre>

例：
http://192.168.1.222:10952/enter_list?pfid=1&acc=user001&token=ABCDEFG
</pre>

返回值：
<pre>
Room[N]               array          玩家已报名的群内局列表
    Server            string         服务器ID
    Room              string         房间ID
Match[N]              array          玩家已报名的比赛局列表
    Server            string         服务器ID
    Match             string         比赛ID
    Status            vuint          玩家在这个房间的状态，0=进行中，1=已淘汰
start_time            vuint          服务器的启动时间

例：
{"err_code":0,"err_msg":"err_msg","params":
    {
        "Match1":{"Match":"1001","Server":"10001", "Status":0},
        "Room1":{"Room":"1","Server":"10001"},
        "start_time":1498033721
    }
}
</pre>

h3. createtable 创建新牌局游戏（调用这个接口后，并不会加入牌局，需要调用jointable进入牌局）

<pre>
card_id                string        卡片UUID（原room_sid）
card_name              string        卡片名称，PUK聊天卡片中显示这个名字
card_user              vuint         卡片玩家数量，这个数量会显示在卡片上，创建时生成
card_time              vuint         卡片有效时间（单位：毫秒）, 这里指的是桌子有效时间

game_type              vuint         游戏类型 [麻将-血战到底=1001] (暂定)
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

debug_param            string        调试选项
        --nocard                     开房间时是否创建卡片，如果指定这个参数，则不去PUK创建卡片，URL通过这个参数可以方便的创建出游戏房间出来
        --guest                      如果指定guest参数，则加入的玩家不需要通过大厅报名，便可直接进入房间，仅供方便网页测试方便，大厅统计列表将会显示异常
        --autoseat                   正常点击卡片进入房间后（默认是旁观状太态）的玩家进入游戏后，立即找空位置坐下

URL示例：
http://192.168.1.222:10952/createtable?pfid=1&acc=user001&token=ABCDEFG&card_id=XXXXXXXXXXXXXX&card_name=我的房间&card_user=4&card_time=540000&game_type=1001&coin=0&game_param=3tz
</pre>

返回值：
<pre>
server_id              vuint         桌子所在的服务器ID
table_id               vuint         桌子的唯一ID

例：
{"err_code":0,"err_msg":"err_msg","params":
    {
        "server_id":1001,
        "table_id":1,
    }
}
</pre>


h3. jointable 加入牌局游戏

<pre>
server_id              vuint           服务器ID
table_id               vuint           桌子ID，RoomServer创建桌子成功后返回的桌子ID
card_id                string          卡片ID，RoomServer需要这个ID 定位桌子， 而不是上面的那个唯一ID(不传的话HALL找不到这个ID)

例：
http://192.168.1.222:10952/jointable?pfid=1&acc=user001&token=ABCDEFG&server_id=1&table_id=1&card_id=AAA
</pre>

返回值：
<pre>
table_id               vuint           房间服务器中的桌子ID
table_ip               string          房间服务客户端的IP
table_port             vuint           房间服务客户端的端口

例：
{"err_code":0,"err_msg":"err_msg","params":
    {
        "table_id": 1,
        "table_ip":"202.98.1.1",
        "table_port":5505,
    }
}
</pre>

h3. creatematch 创建比赛游戏

<pre>
card_id                string        卡片UUID（原room_sid）
card_name              string        卡片名称，PUK聊天卡片中显示这个名字
card_user              vuint         卡片玩家数量，这个数量会显示在卡片上，创建时生成， 比赛最大支持玩家数量，这个数量会显示在卡片上，创建时生成
need_gem               vuint         其它玩家报名所需要的平台钻石（可选）
game_type              vuint         比赛游戏类型 [麻将-血战到底=1001] (暂定)
match_type             vuint         比赛类型，SNG=1, SNG_GO=2, MTT=3, MTT_GO=4
enter_coin             vuint         报名费用
start_time             vuint         比赛开始时间，时间戳(MTT_GO类型专用)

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
http://192.168.1.222:10952/creatematch?pfid=1&acc=user001&token=ABCDEFG&card_id=ABC&card_name=我的比赛&card_user=128&match_type=2&game_type=1001&enter_coin=10&start_time=147037277272727&game_param=3tz
</pre>

返回值：
<pre>
server_id             vuint          比赛场所所在的比赛服务器ID
match_id              vuint          比赛场所的唯一ID
server_ip             string         比赛所在服务器IP地址
server_port           vuint          比赛所在服务器端口地址

例：
{"err_code":0,"err_msg":"err_msg","params":
    {
        "server_id":1,
        "match_id" :"10001",
        "server_ip" : "192.168.1.222",
        "server_port" : 10940,
    }
}
</pre>


h3. entermatch 报名参加比赛

玩家创建比赛成功以后，并不会自动加入目标比赛，而是同大家一样，通过发送这个加入比赛消息才能加入目标比赛中

<pre>
server_id             vuint           服务器ID
match_id              vuint           比赛场所ID
debug_enter           vuint           [可选]如果为1的话，则直接前往比赛服务器进行报道， 比赛服务器无视玩家连接，调试专用，外部勿用

例：
http://192.168.1.222:10952/entermatch?pfid=1&acc=user001&token=ABCDEFG&server_id=1&match_id=1
</pre>

返回值：
<pre>
match_ip              string          比赛服务客户端的IP
match_port            string          比赛服务客户端的端口

例：
{"err_code":0,"err_msg":"err_msg","params":
    {
        "match_ip":"202.98.1.1",
        "match_port":5505,
    }
}

玩家报名成功后， 便会收到目标比赛服务器的地址， 
此时玩家需要发送Q_Login消息到目标比赛服务器中进行身份验证，验证成功后便会自动加入比赛队列。（详情查看比赛服务器流程）
此外，如果玩家收到该消息后，并且5秒内没有连接过去或者未验证成功，则自动从目标比赛服务器中除名比赛

</pre>

h3. leavematch 取消某场报名中的比赛

如果比赛类型是SNG，则并不需要发送这个消息给目标服务器， 只要与比赛服务器断开连接， 便会自动除名SNG比赛（或者5秒内发送该消息）
如果比赛类型是MTT，则需要发送这个消息取消报名中的比赛。

<pre>
server_id              vuint         比赛所在的服务器ID
match_id               vuint         比赛ID
</pre>

<pre>

例：
http://192.168.1.222:10952/leavematch?pfid=1&acc=user001&token=ABCDEFG&server_id=10001&match_id=1001
</pre>

返回值：
<pre>
无
</pre>


h3. startmatch 立即开始自己所组办的某场比赛

如果玩家自己主办了SNG_GO类型的比赛，人数未满时， 可以调用此接口立即开启这场比赛

<pre>
match_id              vuint           要立即开始的比赛ID

例：
http://192.168.1.222:10952/startmatch?pfid=1&acc=user001&token=ABCDEFG&match_id=1
</pre>

返回值：
<pre>
无
</pre>


h3. killmatch 立即杀掉某场比赛

杀掉后，房间就没有了， 房间内玩家回到了未报名状态

<pre>
match_server_id             vuint           比赛所在的服务器ID
match_room_id               vuint           要立即杀掉的比赛ID

例：
http://192.168.1.222:10952/killmatch?pfid=1&acc=user001&token=ABCDEFG&match_server_id=10001&match_room_id=1001
</pre>

返回值：
<pre>
无
</pre>



h3. start_matching 开始匹配游戏玩家

狼人杀游戏专用，报名匹配服务器，参与匹配
客户端发这个URL给大厅以后，如果返回0，则说明报名成功，这时玩家还需要连接大厅返回的匹配服务器IP地址，并进行CG_Login_SYN操作。

<pre>
game_type                   vuint           匹配的游戏类型

例：
http://192.168.1.222:10952/start_matching?pfid=1&acc=user001&token=ABCDEFG&game_type=2001
</pre>

返回值：
<pre>
group_ip                   string          匹配服务器的IP地址
group_port                 vuint           匹配服务器的端口地址

例：
{"err_code":0,"err_msg":"err_msg","params":
    {
        "group_ip":"202.98.1.1",
        "group_port":5505,
    }
}
</pre>



h3. create_room_wolfkill 创建狼人杀游戏房间

<pre>
狼人杀游戏专用，创建房间
创建房间分为主播房与非主播房2种，URL给定的 group_id 参数非空的话，则创建的房间为主播房
主播房：
    房间内多一个主播小视频窗口，聊天功能，关注功能等
非主播房：

加入玩家：
    是否为主播房，需要玩家到游戏服务器加入游戏后才会知道
    主播加入自己创建的主播房间时，会额外收到推流地址，用于自己的视频上传
    普通玩家加入主播房，则收到主播视频播放地址，如加入非主播房，则这个播房地址为空，不需要播放主播视频

大厅暂时的做法是报名时是无状态的，所以join_table这个参数暂时是无效的，保留，固定填1就可以了
</pre>

<pre>
table_name                  string         房间名称

group_id                    string         TLS聊天群ID（可为空，如非空，则创建的房间为主播房间）
cover_url                   string         主播封面URL（可为空）
anchor_addr                 string         主播当前GPS地址（可为空）
join_table                  vuint          创建房间时是否自动加入房间，1为加入，0为不加入，选1加入的话，自己可以不用发join_room_wolfkill请求，直接去GameServer报道就可以了

例：
http://192.168.1.222:10952/create_room_wolfkill?pfid=1&acc=user001&token=ABCDEFG&table_name=我的狼人杀房间
</pre>

返回值：
<pre>
server_id                 vuint            狼人杀游戏服务器ID
table_id                  vuint            狼人杀游戏服务器中的房间ID，报道时需要使用
room_server_ip            string           狼人杀游戏服务器的IP地址（参数join_table为1的话才有此值）
room_server_port          vuint            狼人杀游戏服务器的端口地址（参数join_table为1的话才有此值）

例：
{"err_code":0,"err_msg":"err_msg","params":
    {
         "server_id":301,
         "table_id":3001,
         "room_server_ip":"202.98.1.1",
         "room_server_port":5505,
    }
}
</pre>


h3. join_room_wolfkill 加入狼人杀游戏房间

这个URL请求相当于玩家报名这个房间功能，大厅服务器判断玩家是否可以加入这个房间
如果玩家可以加入这个房间，则返回这个房间的IP地址和端口地址
同时，玩家将这个玩家的Token交给对应的RoomServer，让玩家能正常的进行报道
详细的房间信息需要前往RoomServer报道以后才能拿到

<pre>
server_id                   vuint          游戏服务器ID
table_id                    vuint          房间ID

例：
http://192.168.1.222:10952/join_room_wolfkill?pfid=1&acc=user001&token=ABCDEFG&table_id=3001
</pre>

返回值：
<pre>
room_server_ip            string           狼人杀游戏服务器的IP地址
room_server_port          vuint            狼人杀游戏服务器的端口地址

例：
{"err_code":0,"err_msg":"err_msg","params":
    {
        "room_server_ip":"202.98.1.1",
        "room_server_port":5505,
    }
}
</pre>
