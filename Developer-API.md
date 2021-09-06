# Developer API
An API for this plugin is written in Java so that anyone can access it! :)
## Importing into your project
Maven Central will not be used for now, since I'm running into issues due to this being part-plugin and part-api.

However, you can download the API jar from here: https://github.com/dkim19375/Bedwars/actions/workflows/gradle_api.yml, click the latest workflow (will be the first row under "x workflow runs"), then scroll down to "Artifacts".

For gradle (recommended), add this to your `build.gradle`: 
```groovy
dependencies {
    implementation files('Bedwars-API-1.0.0.jar')
    // or implementation fileTree('../libs')
}
```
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