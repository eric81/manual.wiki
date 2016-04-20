## Maven发布项目时不发布Maven依赖的Jar包  

Maven管理的项目，在发布时如果将项目依赖的Jar包全部包含的话，可能会与tomcat或weblogic自带的Jar包冲突，此时可以使用
<scope>provided</scope>解决。

```
<dependency>
	<groupId>javax.servlet</groupId>
	<artifactId>servlet-api</artifactId>
	<version>2.5</version>
	<scope>provided</scope>
</dependency>
```