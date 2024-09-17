Welcome to the restaurant wiki!

# Stack

- IntelJIdea Community
- JDK 21 Corretto

![image](https://github.com/user-attachments/assets/ff697cac-a6b9-40c2-ac03-4681a6d2ca8c)

![image](https://github.com/user-attachments/assets/2c16d483-b643-4c15-a675-30474b8667d7)
 

# Project structure

![image](https://github.com/user-attachments/assets/1d5ad536-e8f5-46bf-964b-bc75a1da7f20)

![image](https://github.com/user-attachments/assets/098f3f7b-1d5d-4c30-b807-2e5fc44812d4)


@ POM

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>org.example</groupId>
  <artifactId>RestaurantJava</artifactId>
  <version>1.0-SNAPSHOT</version>
  <packaging>jar</packaging>

  <name>RestaurantJava</name>
  <url>http://maven.apache.org</url>

  <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>

  <dependencies>
    <!-- https://mvnrepository.com/artifact/org.projectlombok/lombok -->
    <dependency>
      <groupId>org.projectlombok</groupId>
      <artifactId>lombok</artifactId>
      <version>1.18.34</version>

    </dependency>

    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>3.8.1</version>
      <scope>test</scope>
    </dependency>
  </dependencies>
</project>
```

# Data and Operations Flux

![image](https://github.com/user-attachments/assets/4d6a458e-1430-44bf-bc80-3028a4de40c2)

![image](https://github.com/user-attachments/assets/bc8c9a50-ee5f-486a-9367-e0de98edf304)

# Commits

[Commits master](https://github.com/AlbertProfe/restaurant/commits/master/)

# Output

```
/home/albert/.jdks/corretto-21.0.4/bin/java -javaagent:/app/IDEA-C/lib/idea_rt.jar=43929:/app/IDEA-C/bin -Dfile.encoding=UTF-8 -Dsun.stdout.encoding=UTF-8 -Dsun.stderr.encoding=UTF-8 -classpath /home/albert/MyProjects/Sandbox/RestaurantJava/target/classes:/home/albert/.m2/repository/org/projectlombok/lombok/1.18.34/lombok-1.18.34.jar org.example.App
table from o2: Table(name=Table 01, description=Table type Modern, qty=4, busy=false)
Hello world!

Process finished with exit code 0

```