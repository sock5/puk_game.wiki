
h3. 创建房间 POST /game/create_room

* 请求参数
<pre>
merchant_id_any          String        必需    商户 ID_Any
merchant_api_key         String        必需    商户的通信密钥
user_sid                 String        必需    创建房间的用户的唯一标识符，由应用内获得
token                    String        必需    授权令牌，由应用内获得
room_sid                 String        必需    房间唯一标识符，由应用内获得
game_room_name           String        必需    房间名称
seat_count               Number        必需    最大玩家数
expiry_duration          Number        必需    房间开启时间，毫秒数
card_type                String        可选    用于区分好友房间或比赛房间
client_context           String        可选    原样转发给客户端，保存在卡片里
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
</pre>

h3. 关闭房间 POST /game/close_room

* 请求参数
<pre>
merchant_id_any          String        必需    商户 ID_Any
merchant_api_key         String        必需    商户的通信密钥
room_sid                 String        必需    房间唯一标识符，由应用内获得
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
</pre>

h3. 邀请玩家入群 POST /game/invite_player_into_group

* 请求参数
<pre>
merchant_id_any          String        必需    商户 ID_Any
merchant_api_key         String        必需    商户的通信密钥
room_sid                 String        必需    房间唯一标识符，由应用内获得
user_sid                 String        必需    被邀请的用户的唯一标识符，由应用内获得
token                    String        必需    用户授权令牌，由应用内获得
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
</pre>

h3. 向卡片所在群发通知 POST /game/send_room_notification

* 请求参数
<pre>
merchant_id_any          String        必需    商户 ID_Any
merchant_api_key         String        必需    商户的通信密钥
room_sid                 String        必需    房间唯一标识符，由应用内获得
message_text             String        必需    通知内容
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
</pre>

h3. 更新坐下玩家列表 POST /game/update_player_list

* 请求参数
<pre>
merchant_id_any          String        必需    商户 ID_Any
merchant_api_key         String        必需    商户的通信密钥
room_sid                 String        必需    房间唯一标识符，由应用内获得
players                  String        必需    玩家列表（JSON Object 转换为字符串，看下面）
</pre>
players
<pre>
[key]                    String        必需    user_sid
[value]                  Number        可选    玩家状态：0/null/undefined 退出  1 旁观  2 坐下
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
</pre>

h3. 更新战绩列表 POST /game/update_room_statistics

* 请求参数
<pre>
merchant_id_any          String        必需    商户 ID_Any
merchant_api_key         String        必需    商户的通信密钥
room_sid                 String        必需    房间唯一标识符，由应用内获得
players                  String        必需    （JSON Object 转换为字符串，看下面）
</pre>
players
<pre>
[key]                    String        必需    user_sid
[value]                  Object        必需    玩家统计数据
  games_won                Number      必需    赢的游戏局数
  games_lost               Number      必需    输的游戏局数
  chips_brought_in         Number      必需    带入筹码数
  chips_remaining          Number      必需    剩余筹码数
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
</pre>