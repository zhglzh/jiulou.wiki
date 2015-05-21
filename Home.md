## 1. 目标
* 主要考虑的因素：安全、性能、简便。
* 轻量级 (Lighter may faster).
* 不要大黑盒NO B3（Big Black Box）. 
* 可定制

## 2. 特性
### 2.1 安全
安全是九楼考虑的第一因素。 
URL资源 使用shiro控制所有url资源。
所有的sql语句应该“绝对”写到mybatis的mapper中，并尽可能使用默认的statementType。（Any one of STATEMENT, PREPARED or CALLABLE. This causes MyBatis to use Statement, PreparedStatement or CallableStatement respectively. Default: PREPARED.）如果有任何例外的情况，应该对特殊字符进行转义。参考：http://en.wikipedia.org/wiki/SQL_injection<br> 
九楼默认实现了防sql注入工具类，参考：https://www.owasp.org/index.php/ESAPI#tab=Java_EE 参考http://josephoconnell.com/java/xss-html-filter/的实现。<br>
<br>
http://owasp-esapi-java.googlecode.com/svn/trunk_doc/1.4.4/site/dependencies.html<br>

[登录](wiki/login)

[国际化](wiki/国际化)

### 2.2 性能

缓存页面静态化搜索使用solr进行搜索，启动时自动建立索引；自动发现表中被更新的数据并增量式重建索引。<br>
### 2.3 简便

编码辅助工具类单元测试<br>

## 3. 实践 

### 3.1 数据库和CRUD

以下列出的方法使用的sql均可以生成，但建议在生成的sql上进一步优化。<br> 约束：<br> a. （每条）数据都有且仅有一个bigint类型主键（mysql bigint -- java Long）<br> b. （每条）数据都有个uuid char(36)，并建立唯一约束<br> c. 每条数据有且仅有一个last_modified(TIMESTAMP)字段<br>

* 数据insert与唯一标识

add 返回行数 addBatch 返回行数 addAndGetUuid 返回uuid

* 搜索

findByKey findByUuid<br>

find 操作支持分页：start行数，从1开始；limit 每次查询行数 find 字符类型：支持like、in 日期、数值类型：支持>= <= in findByPage findCount<br>

其他查询： like 属性名_LK<br>

in 属性名_IN 大于等于、小于等于 属性名_FR ，属性名_TO<br>

其他sql查询条件，均可以使用类似的方式实现 NOT in 属性名_NIN<br>

NULL 属性名_NL NOT null 属性名_NNL<br>

* 更新（update）

updateByKey

* 删除（delete）

deleteByKey

<script type="text/javascript">
var _bdhmProtocol = (("https:" == document.location.protocol) ? " https://" : " http://");
document.write(unescape("%3Cscript src='" + _bdhmProtocol + "hm.baidu.com/h.js%3F32a346667679fe6b80ba150bb3efc616' type='text/javascript'%3E%3C/script%3E"));
</script>
