
h3. 获得注册验证码 POST /user/new_ver_code_sign_up

* 请求参数
<pre>
phone_number             String        必需    注册手机号
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
params                   Object        可选
  expiry_duration          Number      必需    验证码有效期（毫秒）
</pre>

h3. 注册普通用户并设定头像和性别 POST /user/sign_up_ex

* 请求参数
<pre>
login_name               String        必需    新账号的名字，必须唯一
login_password           String        必需    新账号的登录密码明文
phone_number             String        必需    新账号的绑定手机号码，如果非空就必须唯一
email                    String        可选    新账号的绑定邮箱，如果非空就必须唯一
nick                     String        可选    新账号的初始昵称
referrer_id_any          String        可选    指定新账号的推荐人的 ID_Any （参见术语表）
referrer_param           String        可选    用户注册来源什么的，会原样发给前端
gender                   String        可选    M 男 / F 女 / 置空 保密
avatar_small             Blob          可选    指定小头像
avatar_large             Blob          可选    指定大头像
avatar_middle            Blob          可选    指定中头像
ver_code                 String        必需    短信验证码
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
</pre>

h3. 修改注册来源 POST /user/set_referrer_param

* 请求参数
<pre>
login_name               String        必需    新账号的名字，必须唯一
referrer_param           String        可选    用户注册来源什么的，会原样发给前端
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
</pre>

h3. 获得重置密码验证码 POST /user/new_ver_code_reset_password

* 请求参数
<pre>
login_name               String        必需    用于登录的名字（不一定是账号名字，例如可以是邮箱）
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
params                   Object        可选
  expiry_duration          Number      必需    验证码有效期（毫秒）
</pre>

h3. 修改密码 POST /user/change_login_password

* 请求参数
<pre>
login_name               String        必需    用于登录的名字（不一定是账号名字，例如可以是邮箱）
login_password           String        可选    旧登录密码明文（二选一）
ver_code                 String        可选    重置密码验证码（二选一）
new_login_password       String        必需    新登录密码明文
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
</pre>

h3. 获取头像 GET /user/avatar

* 请求参数
<pre>
user_id_any              String        必需    指定一个用户的 ID_Any
wants_large              Boolean       可选    指定获取大图，默认是获取小图
wants_middle             Boolean       可选    指定获取中图，默认是获取小图
</pre>

* 直接返回图像数据。如果出错返回 HTTP 错误。

h3. 设置头像 POST /user/avatar

*请使用 @multipart/form-data@ 上传参数。*

* 请求参数
<pre>
user_id_any              String        必需    指定一个用户的 ID_Any
user_session_uuid        String        必需    指定当前登录用户的会话 UUID
data_small               Blob          可选    指定小头像
data_large               Blob          可选    指定大头像
data_middle              Blob          可选    指定中头像
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
</pre>