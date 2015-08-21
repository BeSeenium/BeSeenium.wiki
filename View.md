The view is made up of the following classes:

**[[HttpServer|HttpServer]]** - This class is contains:
```java
public static void main(String[] args)
```
and is the entry point into the application. It is responsible for setting up and running the embedded jetty http server and servlet container, as well as initialising the necessary servlets.

**[[BeSeeniumServlet|BeSeeniumServlet]]** - configuration of the HttpServlet responsible to grabbing relevant info from the url submitted to `/result`.

**[[URLHandler|URLHandler]]** - This class is responsible for turning the query strings from the request passed to it by the servlet, into calls to the [[Controller|Controller]].