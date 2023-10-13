[![Maven Central](https://maven-badges.herokuapp.com/maven-central/io.github.trueangle/blackbox/badge.svg)](https://maven-badges.herokuapp.com/maven-central/io.github.trueangle/blackbox/badge.svg)

Add the dependency in your common module's commonMain sourceSet

```implementation("io.github.trueangle:blackbox:LATEST_VERSION")```

## Android
Blackbox framework is built on top of [PreCompose library fork](https://github.com/trueangle/PreCompose). So, it uses the original entry points supplied by PreCompose package.

For androidMain target simply extend your app's activity with PreComposeActivity from the framework's package.

```kotlin
class MainActivity : PreComposeActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            // call your app @Composable entry point here
        }
    }
}

```
## iOS

For iosMain target there is PreComposeAppController. You can call the controller wherever you want in your existing iOS app navigation or set it up as window.rootViewController in your AppDelegate or SceneDelegate.

```kotlin
val appController = PreComposeAppController() {
  // call your app @Composable entry point here
}

window = UIWindow(frame = UIScreen.mainScreen.bounds)
window?.windowScene = windowScene
window?.rootViewController = appController
window?.makeKeyAndVisible()  
```

[Full example of Scene Delegate app setup that is completely written in Kotlin.](https://github.com/trueangle/Blackbox/blob/master/sample/movie/sharedApp/src/iosMain/kotlin/io/github/trueangle/blackbox/sample/movie/shared/MovieAppSceneDelegate.kt)

PreComposeAppController provides API methods for saving app state using NsUserActivity. To learn more about it, please refer [Navigation: State save](https://github.com/trueangle/Blackbox/wiki/Navigation%3A-Save-state) wiki page.



## Desktop (JVM)
Use PreComposeWindow for jvmMain target
```kotlin
fun main() = application {
    PreComposeWindow(
        title = "Blackbox App",
        onCloseRequest = {
            exitApplication()
        },
    ) {
         // call your app @Composable entry point here
    }
}
```