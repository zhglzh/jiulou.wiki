## 1. 目标
主要考虑的因素：安全、性能、简便。轻量级 (Lighter may faster). 不要大黑盒NO B3（Big Black Box）. 可定制
## 2. 特性
2.1 安全
安全是九楼考虑的第一因素。 URL资源 使用shiro控制所有url资源。所有的sql语句应该“绝对”写到mybatis的mapper中，并尽可能使用默认的statementType。（Any one of STATEMENT, PREPARED or CALLABLE. This causes MyBatis to use Statement, PreparedStatement or CallableStatement respectively. Default: PREPARED.）如果有任何例外的情况，应该对特殊字符进行转义。参考：http://en.wikipedia.org/wiki/SQL_injection<br> 九楼默认实现了防sql注入工具类，参考：https://www.owasp.org/index.php/ESAPI#tab=Java_EE <h4>2.1.3.2 XSS</h4> 参考http://josephoconnell.com/java/xss-html-filter/的实现。

http://owasp-esapi-java.googlecode.com/svn/trunk_doc/1.4.4/site/dependencies.html
2.2 性能

缓存页面静态化搜索使用solr进行搜索，启动时自动建立索引；自动发现表中被更新的数据并增量式重建索引。
2.3 简便

编码辅助工具类单元测试
## 3. 实践 