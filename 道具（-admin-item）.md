
h3. 增减道具 POST /admin/item/commit_transaction

* 请求参数
<pre>
transaction_id           String        必需    订单号
elements                 String        必需    JSON Array 转换为字符串，格式为：
                                               [{"user_uuid":"USR:1593062D-8B30-001D-EF43-F311D463000A", // String  待操作的用户 UUID，注意前缀
                                                 "item_id":123,                                          // Number  道具 ID
                                                 "count_delta":456,                                      // Number  正数增加，负数扣减
                                                 "saturated":false,                                      // Boolean 如果扣减的数量不够，是否扣减到零而不返回错误
                                                 "remarks":"test"                                        // String  写日志用
                                                },
                                                ...]
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
</pre>

h3. 查询日志 GET /admin/item/get_logs

* 请求参数
<pre>
user_id_any              String        可选    只查询该用户，默认查询所有用户
item_id                  Number        可选    只查询该道具，默认查询所有道具
time_begin               Number        可选    只查询该时间之后的（含），默认查询所有时间
time_end                 Number        可选    只查询该时间之前的（不含），默认查询所有时间
count_skip               Number        可选    返回这个索引之后的记录，默认从第一条开始返回
count_limit              Number        可选    最多返回这么多条记录，最大 1000，默认返回 1000 条数据
</pre>

* 返回参数
<pre>
err_code                 Number        必需
err_msg                  String        可选
params                   Object        可选
  count_total              Number      必需    符合条件的记录总数（即没有 count_skip 和 count_limit 的限制时返回的数据总数）
  elements                 Array       必需    所有记录
    [0...*]                  Object    可选
      timestamp                Number  必需    记录时间
      count_old                Number  必需    变动之前的数量
      count_delta              Number  必需    变动的数量，正数增加，负数扣减
      count_new                Number  必需    变动之后的数量
      transaction_id           String  必需    操作标识符
      remarks                  String  必需    操作备注
</pre>