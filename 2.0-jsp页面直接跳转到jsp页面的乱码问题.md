## 问题描述：开发中遇到jsp直接跳转到jsp中文乱码。其中两个jsp页面都用了<%@ page contentType="text/html; charset=UTF-8"%>
### 解决方法1：
在server.xml中的Connector标签中加上URIEncoding = "UTF-8"
```
<Connector URIEncoding="UTF-8" />
```

### 解决方法2:
在第一个jsp页面中
```
uri?KEY=encodeURIComponent(encodeURIComponent(DATA))
```

在第二个jsp页面中 
```
<%=URLDecoder.decode(request.getParameter("KEY"), "UTF-8")%>
```