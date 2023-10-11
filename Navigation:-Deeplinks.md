
## Deeplinks

The deeplink implementation is pretty straightforward. Deeplinks are just plain black-box config parameters. To make the app handle them, let’s define top level-config for the App entry point and pass it to app’s root coordinator.

```kotlin
@Immutable
data class AppConfig(val deeplink: String? = null)

//...

@Composable
fun App(appDependencies: AppDependencies, config: AppConfig) {
    val appScope = rememberScope { AppScope(appDependencies, config) }

    //...
}
```

In the coordinator’s init method call navigator with corresponding deeplink param. 

```kotlin
class AppCoordinator(
    //..
) : Coordinator() {

    init {
        if (config.deeplink != null) {
            navigator.navigateTo(config.deeplink)
        }

        //..
    }
}
```

Let’s define a deeplink that will refer to MovieApp ticket buy flow. Since all the scene routes are defined as URI, they can be used as deeplinks with no additional costs.

```kotlin
const val RoutePattern: String = "movie://app/ticketing/{movieName}"
```

That’s it, now the common code is ready to perform a scene by a deeplink. 

### Android

To make it work on Android. Specify the corresponding intent filter into AndroidManifest.xml

```kotlin
<intent-filter
                android:autoVerify="true"
                android:label="Deeplink">

                <action android:name="android.intent.action.VIEW" />

                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />

                <data
                    android:host="app"
                    android:scheme="movie" />
            </intent-filter>
```

In MainActivity.kt, pass the intent param to the AppConfig()

```kotlin
class MainActivity : PreComposeActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        WindowCompat.setDecorFitsSystemWindows(window, false)

        // You can add additional checks to filter out the deeplink data
        val action: String? = intent?.action
        val deeplinkUri = intent?.data?.toString()

        setContent {
            CreateMovieApp(AppConfig(deeplink = deeplinkUri))
        }
    }
}
```

Test the deeplink via terminal command:

```kotlin
adb shell am start -a android.intent.action.VIEW -c android.intent.category.BROWSABLE -d "movie://app/ticketing/Barbie"
```

### iOS

Define corresponding scheme in Target’s Info, e.g movie://

![Screenshot 2023-10-09 at 12.57.32.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/25418a04-1115-4524-8eee-7bcc6720468c/b3d9c0ab-bf39-4912-874f-6afc70428502/Screenshot_2023-10-09_at_12.57.32.png)

In your AppSceneDelegate retrieve urlContext and pass the deeplink in app controller like so:

```kotlin
// Will be called when app is not running	
	override fun scene(
        scene: UIScene,
        willConnectToSession: UISceneSession,
        options: UISceneConnectionOptions
    ) {
				//...

				val urlContexts = options.URLContexts as? Set<UIOpenURLContext>
        val deeplink = urlContexts?.firstOrNull()?.URL?.absoluteString

        val appController = createMovieAppController(
            nsUserActivity = activity,
            config = AppConfig(deeplink = deeplink)
        )

				//..
}

// Will be called when app is in runtime
override fun scene(scene: UIScene, openURLContexts: Set<*>) {
        val urlContexts = openURLContexts as? Set<UIOpenURLContext>
        val deeplink = urlContexts?.firstOrNull()?.URL?.absoluteString

        window?.rootViewController = createMovieAppController(
            nsUserActivity = null,
            config = AppConfig(deeplink = deeplink)
        )
    }
```

Test the deeplink via terminal command: 

```kotlin
xcrun simctl openurl booted "movie://app/ticketing/Barbie"
```