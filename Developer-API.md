![Maven Central](https://img.shields.io/maven-central/v/io.github.dkim19375/bedwars?label=maven%20central)
![Dev Builds (Sonatype Snapshots)](https://img.shields.io/nexus/s/io.github.dkim19375/bedwars?label=sonatype%20%28snapshots%29&server=https%3A%2F%2Fs01.oss.sonatype.org)
# Developer API
An API for this plugin is written in Java so that anyone can access it! :)
## Importing into your project
There are multiple ways to import the API into your project.

The recommended method is with maven central/sonatype snapshots.
### Maven central/Sonatype snapshots

Note: The versions are listed at the top of the page.

With gradle:
```groovy
repositories {
    mavenCentral() // for releases
    maven { url = 'https://s01.oss.sonatype.org/content/repositories/snapshots/' } // for snapshots
}
dependencies {
    compileOnly 'io.github.dkim19375:bedwars:VERSION' // ex: compileOnly 'io.github.dkim19375:bedwars:1.0-SNAPSHOT'
}
```
Or with maven: 
```xml
<repositories>
    <repository>
        <id>repo</id>
        <url>https://s01.oss.sonatype.org/content/repositories/snapshots/</url> <!-- for snapshots -->
    </repository>
</repositories>

<dependency>
    <groupId>io.github.dkim19375</groupId>
    <artifactId>bedwars</artifactId>
    <version>VERSION</version> <!-- ex: 1.0-SNAPSHOT -->
</dependency>
```

### Manual JAR Importing
If you do not use maven or gradle, you can download the API jar from here: 
https://github.com/dkim19375/Bedwars/actions/workflows/gradle_api.yml, 
click the latest workflow (will be the first row under "x workflow runs"), then scroll down to "Artifacts".
## Using the API
The API is found here: [me.dkim19375.bedwars.api](https://github.com/dkim19375/Bedwars/tree/master/api/src/main/java/me/dkim19375/bedwars/api)

To use it, first add Bedwars to your `plugin.yml`:
```yml
depend: 
  - Bedwars # use this if you want to require Bedwars
softdepend:
  - Bedwars # use this if you want Bedwars to be optional
```
To use it, first get the API:
```java
final BedwarsAPI api = BedwarsAPIProvider.getAPI(); // This will error if the plugin is not installed/enabled or if you didn't follow the step above!
```
Then, you can look at [BedwarsAPI.java](https://github.com/dkim19375/Bedwars/blob/master/api/src/main/java/me/dkim19375/bedwars/api/BedwarsAPI.java) to view the main API.

There are also events you can listen to: [me.dkim19375.bedwars.api.event](https://github.com/dkim19375/Bedwars/tree/master/api/src/main/java/me/dkim19375/bedwars/api/event)

Example usage of the API:
```java
final BedwarsAPI api = BedwarsAPIProvider.getAPI();
for (final BedwarsGameAPI game : api.getGames().values()) {
    game.broadcast("Hello!");
}
```

Remember to look at the API package: [me.dkim19375.bedwars.api](https://github.com/dkim19375/Bedwars/tree/master/api/src/main/java/me/dkim19375/bedwars/api)! I've tried my best to include everything that you'd need 😄