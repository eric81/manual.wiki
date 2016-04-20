1. 创建普通项目

```
mvn archetype:create -DgroupId=com.aaa.bbb -DartifactId=hello-maven -DpackageName=com.aaa.bbb
```

1. 创建WEB应用项目

```
mvn archetype:generate -DgroupId=com.eudemon.taurus -DartifactId=hello-maven-web2 -DarchetypeArtifactId=maven-archetype-webapp -DinteractiveMode=false
```
 
1. 生成Eclipse项目文件

```
mvn eclipse:eclipse -Dwtpversion=2.0
```

1. 添加本地jar包到仓库

```
mvn install:install-file -DgroupId=com.oracle -DartifactId=ojdbc -Dversion=11.2.0.3.0 -Dpackaging=jar -Dfile=ojdbc6.jar
```