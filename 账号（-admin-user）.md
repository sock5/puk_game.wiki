
h3. 查询用户信息 GET /admin/user/get_information

* 请求参数
<pre>
user_id_any              String        必需    待查询的用户 UUID
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
params                   Object        可选
  basic                    Object      必需    账号基本信息
    creation_ip              String    必需    注册 IP
    creation_time            Number    必需    注册时间，UNIX 毫秒时间戳
    email                    String    必需    绑定邮箱
    login_name               String    必需    账号名称
    nick                     String    必需    账号昵称
    phone_number             String    必需    绑定手机号
    user_type                Number    必需    账号类型
    user_uuid                String    必需    账号唯一标识符（不可修改）
  attributes             Object        必需    该账号的所有属性
    [attribute_id]*        String      可选    该属性的值
  item                   Object        可选    账号所拥有的道具（平台币等，如果有）
    [item_id]*             Number      可选    该道具的数量
  referrer               Object        可选    推荐人的基本信息（如果有）
    *                                          同 basic
</pre>

h3. 设定用户基本信息 POST /admin/user/set_basic_information

* 请求参数
<pre>
user_id_any              String        必需    待查询的用户 UUID
login_name               String        可选    设定新的账号名称
user_type                Number        可选    设定新的账号类型
phone_number             String        可选    设定新的账号手机号
email                    String        可选    设定新的账号邮箱
nick                     String        可选    设定新的账号昵称
creation_time            Number        可选    设定新的账号注册时间
creation_ip              String        可选    设定新的账号注册 IP 
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
</pre>

h3. 设定用户属性 POST /admin/user/set_attributes

* 请求参数
<pre>
user_id_any              String        必需    待查询的用户 UUID
attributes               String        必需    JSON Object 转换为字符串，格式和 get_information 返回的 params.attributes 相同
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
</pre>