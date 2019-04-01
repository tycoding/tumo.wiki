# 如何启动Tumo Blog

由于Tumo Blog基于SpringBoot2开发，完全依照SpringBoot2项目的启动和部署方式即可。

* 1.下载项目

```
git clone https://github.com/TyCoding/tumo.git
```

* 2.使用IDEA打开，并更新maven依赖

```
mvn clean install
```

* 3.创建数据库，并执行位于项目根目录的`db/sys_schema.sql`表结构(注意本人使用的MySQL5.7版本)

```sql
CREATE DATABASE IF NOT EXISTS tumo DEFAULT CHARSET utf8 COLLATE utf8_general_ci; 
```

* 4.启动项目

直接运行项目`/src/main/java/cn/tycoding/TumoBlogApplication.java`的main函数即可启动项目。

* 5.访问项目

当项目启动完成，且IDE控制台无任何报错后，打开浏览器访问：
1. `localhost:8084`: 项目主页
2. `localhost:8084/login`: 后台登录页

# 如何部署Tumo Blog

想要把Tumo Blog项目部署到云服务器上，我这里暂时先提供一种通俗的方式：把Tumo Blog项目打包成war包，然后丢到tomcat服务器下。

运行：

```
mvn clean package -Dmaven.test.skip=true
```


