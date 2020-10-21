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
Dependency:
```xml
<dependency>  
  <groupId>dev.simplix.cirrus</groupId>
  <artifactId>cirrus-common</artifactId>
  <version>1.0-SNAPSHOT</version>
  <scope>provided</scope>
</dependency>
```

## SimplixCore
Repository: Same as Cirrus

Dependency:
```xml
<dependency>  
  <groupId>dev.simplix.core</groupId>  
  <artifactId>simplixcore-common-api</artifactId>  
  <version>1.0.0-SNAPSHOT</version>  
  <scope>provided</scope>  
</dependency>
```

## Protocolize
Repository:
```xml
<repository>
  <id>exceptionflug</id>
  <url>https://mvn.exceptionflug.de/repository/exceptionflug-public/</url>
</repository>
```
Dependencies:
```xml
<dependency>
  <groupId>de.exceptionflug</groupId>
  <artifactId>protocolize-api</artifactId>
  <version>1.6.6-SNAPSHOT</version>
  <scope>provided</scope>
</dependency>
<dependency>
  <groupId>de.exceptionflug</groupId>
  <artifactId>protocolize-items</artifactId>
  <version>1.6.6-SNAPSHOT</version>
  <scope>provided</scope>
</dependency>
<dependency>
  <groupId>de.exceptionflug</groupId>
  <artifactId>protocolize-inventory</artifactId>
  <version>1.6.6-SNAPSHOT</version>
  <scope>provided</scope>
</dependency>
```
**Notice:** You also need Protocolize on Spigot since the Cirrus api is completely built on top of Protocolize.

# SimplixApplication setup

In order to use the features of Cirrus in your SimplixApplication, you have to add Cirrus to the dependencies in your @SimplixApplication. For example:
```java
@SimplixApplication(name = "CirrusExample", authors = "Exceptionflug", dependencies = {"SimplixCore", "Cirrus"})
```

## Automatic installation using dependencies.json
If you wish to use the automatic dependency installer, you can add the following to the `dependencies` of your `dependencies.json`:
```json
{
  "groupId": "dev.simplix.cirrus",  
  "artifactId": "cirrus-bungeecord", 
  "version": "1.0-SNAPSHOT",
  "platform": "BUNGEECORD",
  "type": "shared-library"  
},
{
  "groupId": "dev.simplix.cirrus",  
  "artifactId": "cirrus-spigot", 
  "version": "1.0-SNAPSHOT",
  "platform": "SPIGOT",
  "type": "shared-library"  
}
```
SimplixCore will automatically choose the correct dependency for your platform. Please be sure that you have the `simplixsoft-public` repository inside your `repositories` section of `dependencies.json`:
```json
{
  "id": "simplixsoftworks-public",  
  "url": "https://repo.simplix.dev/repository/simplixsoft-public/"  
}
```
For more information about the dependency installer, check out the wiki of SimplixCore: https://github.com/Simplix-Softworks/SimplixCore/wiki/LibLoader
