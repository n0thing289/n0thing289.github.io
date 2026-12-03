# Java打包那些事

## 打包分两步

1. 先有jar包
2. 由jar包变exe可执行文件

## 生成jar包的三种方式

### Spring Boot项目自带方便好用的打包插件

优点：无需改什么配置，点击打包就能生成带第三方依赖的jar包

缺点：要引入spring boot脚手架，非springboot项目打包后会显得很笨重

### maven-assembly-plugin插件

1. 引入这个插件（如果出现某个或多个插件爆红说not found，手动当成依赖引入一下）

   ```xml
   <dependencies>
       <!-- maven-assembly-plugin -->
       <dependency>
           <groupId>org.apache.maven.plugins</groupId>
           <artifactId>maven-assembly-plugin</artifactId>
           <version>3.7.1</version>
       </dependency>
   </dependencies>
   ```

2. 然后在`<build>...</build>`内使用插件, 配置好参数`mainClass`声明主类即可

   ```xml
   <build>
       <plugins>
           <plugin>
               <artifactId>maven-assembly-plugin</artifactId>
               <configuration>
                   <descriptorRefs>
                       <descriptorRef>jar-with-dependencies</descriptorRef>
                   </descriptorRefs>
                   <archive>
                       <manifest>
                           <mainClass>com.hwk.poi.App</mainClass>
                       </manifest>
                   </archive>
               </configuration>
               <executions>
                   <execution>
                       <id>make-assembly</id>
                       <phase>package</phase>
                       <goals>
                           <goal>single</goal>
                       </goals>
                   </execution>
               </executions>
           </plugin>
       </plugins>
   </build>
   ```

3. 直接运行`package`指令, 会生成带有`jar-with-dependency`后缀和不带后缀的两个jar包

注意事项

- 如果项目出现了`maven-jar-plugin`这个插件就把他删去, 只保留`maven-assembly-plugin`插件



### idea的build artifact

>【【教程】IDEA java项目如何导出为Jar包（含依赖）】 https://www.bilibili.com/video/BV1de411w79P/?share_source=copy_web&vd_source=48f956a0a6ea4bed5cae7da2e77bbea6

看上面这个视频操作即可, 

缺点:  不方便指定依赖, maven依赖需要自己决定包含不够自动



## 由jar包生成exe

### 使用jpackage

>优点:  生成的exe自带运行时, 安装后直接就能运行
>
>缺点：开发者前期安装jpackage的环境繁琐

具体使用方式如下:

原文链接: https://blog.csdn.net/weixin_42722953/article/details/135494784



安装好后直接使用指令

```bash
C:
cd C:\Program Files\Java\jdk-17\bin
jpackage --type exe --name 4u --input D:\编程文件\IMissU\target --main-jar IMissU-1.0-SNAPSHOT.jar --main-class com.gdpt.App --dest D:\dist --win-dir-chooser --win-shortcut-prompt --win-shortcut
```



### 使用exe4j

缺点:  不自带运行时, 需要自己准备运行时一起发给别人才行, 很不方便



具体使用方法如下: 

视频：[JAVA开发必会小技巧1——导出exe文件_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1ds4y1G7Eu?spm_id_from=333.788.recommend_more_video.1&vd_source=d179dd0d9ece5a3d72eb7942bd195cb8) 

文章：[超详细的maven项目打包成jar包并生成exe安装文件运行_maven项目打成exe包-CSDN博客](https://blog.csdn.net/qingfan_714/article/details/116234363) 