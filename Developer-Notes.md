Don't auto-format using IntelliJ IDEA.(Optimized Imports and Rearrange entries occur the errors.) After reformatting there would be JSP errors due to references. Also SessionFactoryGenerator will fail to initialize. In any case, if you auto-formatted the code please check below files.



Check the order of variables sessionFactory show mention after Logging variables.


```
src/main/java/com/poornama/api/db/SessionFactoryGenerator.java
```






Check whether below file contains lines which are mentined after file name.






```
src/main/webapp/WEB-INF/views/template/include.jsp
    <%@ page import="com.poornama.api.security.RoleValidator" %>
    <%@ page import="java.util.ArrayList" %>
    <%@ page import="java.util.List" %>
```

