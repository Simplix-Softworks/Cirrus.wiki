# Maven dependencies
You need to add some dependencies in order to work with Cirrus. Please ensure you are using the latest version of the dependencies. This article may not contain up to date version numbers of dependencies.
## Cirrus
Repository:
```xml
<repository>
  <id>simplixsoft-public</id>
  <url>https://repo.simplix.dev/repository/simplixsoft-public/</url>
</repository>
```
For Spigot also add:
```xml
<repository>
  <id>exceptionflug</id>
  <url>https://mvn.exceptionflug.de/repository/exceptionflug-public/</url>
</repository>
```
Dependency:
```xml
<dependency>  
  <groupId>dev.simplix.cirrus</groupId>
  <artifactId>cirrus-common</artifactId>
  <version>1.0-SNAPSHOT</version>
  <scope>provided</scope>
</dependency>
```

Dependency:
```xml
<dependency>  
  <groupId>dev.simplix.core</groupId>  
  <artifactId>simplixcore-common</artifactId>  
  <version>VERSION</version>  
  <scope>provided</scope>  
</dependency>
```
Spigot
```xml
<dependency>  
  <groupId>dev.simplix.core</groupId>  
  <artifactId>simplixcore-spigot</artifactId>  
  <version>VERSION</version>  
  <scope>provided</scope>  
</dependency>
<dependency>  
  <groupId>dev.simplix</groupId>  
  <artifactId>protocolize-api</artifactId>  
  <version>2.1.0</version>  
  <scope>provided</scope>  
</dependency>
```

BungeeCord
```xml
<dependency>  
  <groupId>dev.simplix.core</groupId>  
  <artifactId>simplixcore-bungeecord</artifactId>  
  <version>VERSION</version>  
  <scope>provided</scope>  
</dependency>
```

Velocity
```xml
<dependency>  
  <groupId>dev.simplix.core</groupId>  
  <artifactId>simplixcore-bungeecord</artifactId>  
  <version>VERSION</version>  
  <scope>provided</scope>  
</dependency>
```




```
**Notice:** You also need Protocolize on Spigot since the Cirrus api is completely built on top of Protocolize.

# Setup

