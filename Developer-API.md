# Developer API
An API for this plugin is written in Java so that anyone can access it! :)

Maven Central will not be used for now, since I'm running into issues due to this being part-plugin and part-api.

However, you can download the API jar from here: https://github.com/dkim19375/Bedwars/actions/workflows/gradle_api.yml, click the latest workflow (will be the first row under "x workflow runs"), then scroll down to "Artifacts".

For gradle (recommended), add this to your `build.gradle`: 
```groovy
dependencies {
    implementation files('Bedwars-API-1.0.0.jar')
    // or implementation fileTree('../libs')
}
```