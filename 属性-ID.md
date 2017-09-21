
<pre>
名称                                  attribute_id    公开性      值（以字符串存储）     说明
------------------------------------------------------------------------------------------------------------------------------------
ATTR_USER_LOGIN_PASSWORD_ENCRYPTED           59000                十六进制字符串         用户的登录密码
ATTR_USER_QUERY_PASSWORD_ENCRYPTED           59001                十六进制字符串         公众号的查询密码（对普通用户无意义）
ATTR_USER_LAST_LOGIN_TIME                    59002    完全公开    毫秒时间戳             用户最后登录时间
ATTR_USER_LAST_LOGIN_IP                      59003                字符串                 用户最后登录 IP
ATTR_USER_GENDER                             59005    完全公开    字符串                 性别（M 男 / F 女 / 置空 保密）
ATTR_USER_SIGNATURE                          59006    完全公开    字符串                 个性签名
ATTR_USER_AVATAR_SMALL_CHECKSUM              59007    完全公开    字符串                 用户小头像的校验和（校验缓存用）
ATTR_USER_AVATAR_LARGE_CHECKSUM              59008    完全公开    字符串                 用户大头像的校验和（校验缓存用）
ATTR_USER_BANNED_UNTIL                       59009    完全公开    毫秒时间戳             用户被封禁至时间
ATTR_USER_ACCOUNT_BALANCE                    59010                十进制字符串           平台币（暂定）
ATTR_USER_RADAR_TOKEN                        59011                字符串                 雷达登录后的token
ATTR_USER_RADAR_DEVICEID                     59012                字符串                 设备ID
ATTR_USER_REFERRER_PARAM                     59013                字符串                 注册时的参数
ATTR_USER_AVATAR_MIDDLE_CHECKSUM             59014    完全公开    字符串                 用户中头像的校验和（校验缓存用）

ATTR_MERCHANT_API_KEY                        59020                字符串                 商户或公众号的通信密钥
ATTR_MERCHANT_IMPLICIT_AUTHORIZED            59021                0 或 1                 商户不需要提示用户授权

ATTR_GROUP_ANNOUNCEMENT                      57000    完全公开    字符串                 群公告
ATTR_GROUP_MODERATED_JOIN                    57001    完全公开    0 或 1                 加群是否需要管理员验证
ATTR_GROUP_ENCRYPTED                         57002    完全公开    0 或 1                 群消息是否加密
ATTR_GROUP_ANNOUNCEMENT_UPDATE_TIME          57003    完全公开    毫秒时间戳             群公告最后修改时间
ATTR_GROUP_ANNOUNCEMENT_AUTHOR_UUID          57004    完全公开    字符串                 群公告最后修改者的 UUID
ATTR_GROUP_ANNOUNCEMENT_AUTHOR_NICK          57005    完全公开    字符串                 群公告最后修改者的昵称
</pre>
