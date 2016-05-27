Welcome to the wiki wiki!

# HikariCP 连接池理解
1. dataSource初始化时，会建立minimumIdle个连接数
2. 这些连接数会通过ConcurrentBag管理
3. 程序如果使用Connection，就从not_in_use状态的连接中取出一个使用。
4. 程序A如果没有连接可以使用，就需要等待connectionTimeout时间；同时HourceKeeping会每隔30ms检查minimumIdle连接数是否足够，如果不够，就会补充，但是不会超过maximumPoolSize。补充连接后，连接池就会把连接返回给程序A。
说明：关于第4步，当连接数不足时，如果程序A请求连接，并不会主动出发连接池获取连接，仍然需要等待HourceKeeping获取连接，这种获取方式类似于“轮询”的方式。如果始终获取不到，就会发生超时异常。

[HikariCP](HikariCP)
[spring-boot doc](spring-boot)