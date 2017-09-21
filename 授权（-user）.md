
h3. 检测授权状态 GET /user/get_authorization_options

* 请求参数
<pre>
merchant_id_any          String        必需    商户 ID_Any
user_sid                 String        必需    用户的唯一标识符，由应用内获得
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
params                   Object        可选    err_code 为零时候才返回
  options                  String      必需    权限列表
  login_name               String      必需    用户登录名
  nick                     String      必需    用户昵称
  phone_number             String      可选    用户手机号（需要授权）
  email                    String      可选    用户邮箱（需要授权）
</pre>

h3. 获取用户头像 GET /user/get_avatar

* 请求参数
<pre>
merchant_id_any          String        必需    商户 ID_Any
user_sid                 String        必需    用户的唯一标识符，由应用内获得
wants_large              Boolean       可选    指定获取大图，默认是获取小图
wants_middle             Boolean       可选    指定获取中图，默认是获取小图
</pre>

* 直接返回图像数据。如果出错返回 HTTP 错误。