# Getting started with emerald-extension
* Gradle
* Maven
* Bintray
# Gradle
You have to add the [repository and dependencies](https://docs.gradle.org/current/userguide/declaring_dependencies.html)
```groovy
repositories {
    jcenter()
}
dependencies {
    compile "cn.berberman:emerald-extension:1.2"
}
```
# Maven
```xml
<repositories>
   <repository>
     <id>jcenter</id>
     <name>JCenter</name>
     <url>https://jcenter.bintray.com/</url>
   </repository>
</repositories>

<dependency>
  <groupId>cn.berberman</groupId>
  <artifactId>emerald-extension</artifactId>
  <version>1.2</version>
  <type>pom</type>
</dependency>
```
# Bintray
You can always download jars directly from bintray:
[![Download](https://api.bintray.com/packages/berberman/maven/emerald-extension/images/download.svg)](https://bintray.com/berberman/maven/emerald-extension/_latestVersion)
