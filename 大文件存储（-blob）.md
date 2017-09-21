
h3. 下载 GET /blob/get

* 请求参数
<pre>
uploaded_file_uuid       String        必需    上传文件时返回的 UUID
</pre>

* 直接返回文件数据。如果出错返回 HTTP 错误。

h3. 一次性上传 POST /blob/put_simple

*请使用 @multipart/form-data@ 上传参数。*

* 请求参数
<pre>
user_id_any              String        必需    指定上传文件的用户的 ID_Any
user_session_uuid        String        必需    指定当前登录用户的会话 UUID
data                     Blob          必需    指定要上传的数据（可以有 filename 参数）
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
params                   Object        可选    若 err_code 为零才存在
  uploaded_file_uuid       String      必需    返回上传的文件的 UUID
</pre>