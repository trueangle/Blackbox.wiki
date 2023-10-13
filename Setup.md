[![Maven Central](https://maven-badges.herokuapp.com/maven-central/io.github.trueangle/blackbox/badge.svg)](https://maven-badges.herokuapp.com/maven-central/io.github.trueangle/blackbox/badge.svg)

Add the dependency in your common module's commonMain sourceSet

```implementation("io.github.trueangle:blackbox:LATEST_VERSION")```


## Android
Simply extend your app's activity with BlackboxActivity from the framework's package.

```kotlin
class MainActivity : BlackboxActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            // call your app @Composable entry point here
        }
    }
}

```
## iOS