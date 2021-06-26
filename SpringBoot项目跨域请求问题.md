在搭建项目初期写完配置类后，前端请求后端时，后端不相应。
后台报错
java.lang.IllegalArgumentException: When allowCredentials is true, allowedOrigins cannot contain the special value "*" since that cannot be set on the "Access-Control-Allow-Origin" response header. To allow credentials to a set of origins, list them explicitly or consider using "allowedOriginPatterns" instead.

经排查发现与SpringBoot版本有关。
修改配置类由
        configuration.addAllowedOrigin("*");
改为
        //允许跨域请求的地址，*表示所有
        configuration.addAllowedOriginPattern("*"); 解决问题。

具体原因可能与SpringBoot源码有关，需要看下springboot自动装配原理知识

