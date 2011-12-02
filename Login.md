applicationContext-security.xml<br>
<br>
shiro默认的登陆校验过滤器：authc=org.apache.shiro.web.filter.authc.FormAuthenticationFilter<br>
如

> /admin/**.jsp = accessLoggerFilter,authc

表示admin下的所有jsp要求登录<br>
