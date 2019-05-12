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

这里提供一个简单的部署方式，因为SpringBoot内置Tomcat，所以将项目打包为jar即可：

```
mvn package
```

此时项目`target`目录下生成`tumo-0.0.1-SNAPSHOT.jar`（重命名为`tumo.jar`）。将这个jar文件丢到服务器的任意位置，使用如下命令启动项目

```
java -jar tumo.jar &
```

