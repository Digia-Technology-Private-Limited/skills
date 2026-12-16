# Android

The code for each step. The section with the same heading in [shared.md](shared.md) holds the
behaviour and the version floors: read it first.

## Dependencies

| CEP | Artifacts |
|---|---|
| digia | `tech.digia:engage` |
| clevertap | `tech.digia:engage` `tech.digia:engage-clevertap` |
| moengage | `tech.digia:engage` `tech.digia:engage-moengage` |
| webengage | `tech.digia:engage` `tech.digia:engage-webengage` |

`dmc` uses the artifacts of its CEP.

Read the latest versions from Maven Central:
`https://repo1.maven.org/maven2/tech/digia/<artifact>/maven-metadata.xml` (`<release>`).
Add the artifacts to the app module, in the version catalog if the project has one. The
repositories need `mavenCentral()`.

With a CEP, keep the app's own CEP SDK. Raise `minSdk` to the **Build target** in
[shared.md](shared.md#version-floors) if it is lower; leave a higher `minSdk` as it is.

## Initialize and register

In `Application.onCreate`, in the order in [shared.md](shared.md#call-order): start the CEP SDK,
register the plugin, then initialize.

```kotlin
import com.digia.engage.Digia
import com.digia.engage.DigiaConfig
import com.digia.engage.clevertap.DigiaCleverTapPlugin

class App : Application() {
    override fun onCreate() {
        ActivityLifecycleCallback.register(this) // CleverTap only, before super.onCreate()
        super.onCreate()
        DigiaCleverTapPlugin.prepareCleverTapCustomTemplates() // CleverTap only, before CleverTap starts
        Digia.register(DigiaCleverTapPlugin(applicationContext)) // not for digia
        Digia.initialize(applicationContext, DigiaConfig(apiKey = "digia_xxx"), callback = null)
    }
}
```

`initialize` returns as [shared.md](shared.md#held-before-ready) says. The form above does not
block `onCreate`: the app starts at once and campaigns load in the background. To show campaigns
before the first screen instead, call the `suspend` form from a coroutine, for example in the
first activity:

```kotlin
lifecycleScope.launch {
    Digia.initialize(applicationContext, DigiaConfig(apiKey = "digia_xxx"))
    showHome()
}
```

Never wrap `initialize` in `runBlocking`: it freezes the app.

Optional `DigiaConfig` fields: `logLevel`, `actionHandlers` (handle deep links, web links and
Custom KV commands yourself), `themeMode` (`DigiaThemeMode.AUTO`, `LIGHT` or `DARK`) and
`fontFamily`.

| CEP | Register call |
|---|---|
| clevertap | `Digia.register(DigiaCleverTapPlugin(applicationContext))` (`com.digia.engage.clevertap`) |
| moengage | `Digia.register(MoEngagePlugin(applicationContext))` (`com.digia.moengage`) |
| webengage | `Digia.register(WebEngagePlugin())` (`com.digia.webengage`) |

If the app has no `Application` class, create one and set `android:name` on `<application>` in
`AndroidManifest.xml`.

## CEP native steps

- CleverTap: if the `Application` class does not extend `CleverTapApplication`, call
  `ActivityLifecycleCallback.register(this)` before `super.onCreate()`. After `super.onCreate()`,
  call `DigiaCleverTapPlugin.prepareCleverTapCustomTemplates()` before anything that creates the
  CleverTap instance, such as `CleverTapAPI.getDefaultInstance`. It registers the Digia template,
  which CleverTap accepts only before it starts. The plugin supports
  `com.clevertap.android:clevertap-android-sdk` 7.3.1 or later, below 9.0.0, and Gradle fails to
  resolve 9.0.0 or later: if the app pins one, tell the user. Add `CLEVERTAP_ACCOUNT_ID`
  and `CLEVERTAP_TOKEN` `<meta-data>` to `AndroidManifest.xml`. Ask the user for them. If they skip,
  write `YOUR_CLEVERTAP_ACCOUNT_ID` and `YOUR_CLEVERTAP_TOKEN`. If the account has a region
  (for example `in1`), also add `CLEVERTAP_REGION`.
- MoEngage: `MoEngage.initialiseDefaultInstance(MoEngage.Builder(this, "YOUR_MOENGAGE_APP_ID", DataCenter.DATA_CENTER_1).build())`
  before `register`. Ask the user for the app ID and the account's data center. The plugin
  supports the MoEngage BOM (`com.moengage:android-bom`) 2.0.0 or later, below 2.4.0, and Gradle
  fails to resolve 2.4.0 or later: if the app pins one, tell the user, and change it only with
  their consent.
  Add `com.github.bumptech.glide:glide:4.16.0` to the app module. Without it, MoEngage stops the app
  when an in-app campaign with an image arrives.
- WebEngage: start WebEngage in the `Application` class as its own docs say, then register. The
  plugin sets up the WebEngage in-app callback itself: add no callback. `engage-webengage` brings
  `com.webengage:android-sdk` 5.1.x and rejects 5.2.0 and later, which fail DEX merging with the
  core. If the app pins WebEngage 5.2.0 or later, tell the user that the plugin needs 5.1.x. With
  their consent, change the app's `com.webengage:android-sdk` version to the latest 5.1.x, in the
  Gradle file or the version catalog that declares it. If another library asks for 5.2.0 or later,
  pin it as the docs' dependency-conflicts page shows:
  `implementation("com.webengage:android-sdk") { version { strictly("[5.1.0, 5.2.0[") } }`. Do not
  force it with a `resolutionStrategy`.

## Host

Compose: wrap the root content once.

```kotlin
setContent { AppTheme { DigiaHost { AppNavHost() } } }
```

Views, XML or Fragments: add one line to `Application.onCreate`, before or after
`Digia.initialize`. It adds the host to every Activity, so change no layout. It needs the
**Views host** floor:

```kotlin
override fun onCreate() {
    super.onCreate()
    // Digia Engage: shows campaigns above every Activity.
    Digia.attach(this)
    // ...CEP start, register, Digia.initialize
}
```

If there is no `Application` class, create one and set `android:name` on `<application>` in
`AndroidManifest.xml`. Activities that are not an AndroidX `ComponentActivity` (for example a plain
`android.app.Activity`) get no host and log a warning: tell the user which ones. Remove any
`DigiaHostView` the app added to its layouts by hand, so a screen has one host. An app with both
Compose and Views screens calls `Digia.attach` and keeps its `DigiaHost`: the `DigiaHost` then
renders only the content. Never add `Digia.attach` to a React Native or Flutter app.

## Screen tracking

Compose: call `DigiaScreen("home")` in each screen composable. Views: call `digiaScreen("home")`
in `onResume` of each activity or fragment.

`DigiaScreen` reports when it enters composition. In a `HorizontalPager` or tabs that keep
neighbouring pages composed, it does not report again on a swipe: call
`Digia.setCurrentScreen(name)` from the selected page index instead.

## Anchors and slots

Anchors: wrap the icon of each bottom navigation item. Compose, with a different icon when
selected:

```kotlin
NavigationBarItem(
    icon = {
        DigiaAnchor("nav_home") {
            Icon(if (selected) Icons.Filled.Home else Icons.Outlined.Home, null)
        }
    },
    label = { Text("Home") }, selected = selected, onClick = onClick,
)
```

If the two icons sit in separate `if` branches, wrap each branch in `DigiaAnchor("nav_home")`.

Views: wrap the target as the single child of `com.digia.engage.DigiaAnchorView` with
`app:anchorKey`. `app:anchorKey` and `app:placementKey` need
`xmlns:app="http://schemas.android.com/apk/res-auto"` on the layout's root element: add it if it
is missing. The items of a menu-based `BottomNavigationView` cannot be wrapped.

Slots, Compose:

```kotlin
Column(Modifier.verticalScroll(rememberScrollState())) {
    // Digia Engage: shows inline campaigns here. Takes no space when none is live.
    DigiaSlot("about_top", Modifier.fillMaxWidth())
    Text(aboutText)
}
```

Views: add it as the first child of the screen's content container:
`<com.digia.engage.DigiaSlotView app:placementKey="about_top" android:layout_width="match_parent"
android:layout_height="wrap_content" />`.

## Identity

```kotlin
Digia.setUserId(user.id)        // login
Digia.clearUserId()             // logout
Digia.clearAllInlineContent()   // logout, with a CEP
```

### User hash

```kotlin
Digia.setUserId(user.id, userHash = userHash)
```

## More options

```kotlin
Digia.setCampaignsSuppressed(true)   // the app's popup opens
Digia.setCampaignsSuppressed(false)  // …and closes
```

## Digia-managed campaigns

The screen view comes from **Screen tracking**.

### Events

A typical wrapper is an `AnalyticsTracker.logEvent` around `FirebaseAnalytics.logEvent`. Direct
calls: `firebaseAnalytics.logEvent`, Mixpanel `track` or Amplitude `track`.

```kotlin
fun logEvent(name: String, params: Map<String, Any?> = emptyMap()) {
    firebaseAnalytics.logEvent(name, bundleOf(*params.toList().toTypedArray()))
    // Digia Engage: lets Digia-managed campaigns trigger on this event.
    Digia.trackEvent(name, params)
}
```

Properties are a `Map<String, Any?>`: `mapOf("value" to 650, "currency" to "INR")`.

### User attributes

User properties in analytics: for example `firebaseAnalytics.setUserProperty(name, value)`.

```kotlin
Digia.setUserId(user.id)
// Digia Engage: campaign conditions can compare these attributes.
Digia.setUserAttributes(
    mapOf(
        "name" to user.name,
        "email" to user.email,
        "city" to user.city,
        "signup_date" to user.createdAt.toString(), // ISO 8601
    ),
)
```

Values are `String`, number, `Boolean` or `List<String>`.

## Gamification

Rewards entry:

```kotlin
Digia.openRewards(context)
```

Pass an Activity. Another `Context` opens the page in a new task. The SDK declares the screen in
its own manifest.

Reward links: `actionHandlers` in `DigiaConfig`. For the rewards link, pass it to
`Digia.handleDeepLink(context, uri)` from the Activity that receives it.

## Launch splash

[shared.md](shared.md#launch-splash) holds the behaviour. No code is needed: an `androidx.startup`
initializer in the SDK installs the splash hook at process start. The **Launch splash** floor
applies.

The first Activity the user sees must be a `ComponentActivity` (for example `AppCompatActivity`
or `FragmentActivity`). Find it from the `MAIN`/`LAUNCHER` intent filter in `AndroidManifest.xml`.
If it is a plain `android.app.Activity` that stays on screen, tell the user the splash is skipped
there; do not change its base class without consent.

With the AndroidX `SplashScreen` API, let the system splash go as soon as Digia's shows. Otherwise
it covers the window and Digia's splash never draws. Keep the app's own condition and add
`isSplashShowing`:

```kotlin
val systemSplash = installSplashScreen()
super.onCreate(savedInstanceState)
// Digia Engage: hands the system splash over to Digia's launch splash when one shows.
val loading = Digia.splash.beginAppLoading(maxWait = 5.0)
systemSplash.setKeepOnScreenCondition { !loading.isSplashShowing && !appLoaded }
// where the app's loading ends:
appLoaded = true
loading.finish()
```

`maxWait` is in seconds (default and most 10). A third-party splash library hands over the same
way.

If the app removes the SDK's `SplashInitializer` in its manifest, `Digia.initialize` installs the
hook instead, and only when it runs before the first Activity is created, as in
**Initialize and register**.

## Debug deeplink

No step. The SDK declares the `digia-engage://_digia/debug-settings` link in its own manifest.
It opens in debuggable builds only. Test with
`adb shell am start -a android.intent.action.VIEW -d "digia-engage://_digia/debug-settings" <package>`.

## Build

`./gradlew :app:assembleDebug`

## Check

Floors are the rows in [shared.md](shared.md#version-floors). Below a floor: see **Below the
floor** there.

| ID | Rule | Severity | CEP | Detect | Fix |
|---|---|---|---|---|---|
| AN-01 | Core and CEP plugin added | fail | all | `tech.digia:engage` at the **Core** floor (the **Views host** floor with `Digia.attach(`) in Gradle files or the version catalog, and `tech.digia:engage-<cep>` unless the CEP is `digia` | Missing: add **Dependencies**. Below the floor: raise it with consent. |
| AN-02 | Initialized at app start | fail | all | `Digia.initialize(` in the class named by `android:name`, or the `suspend` form in a coroutine started in `onCreate` of the launcher Activity | Add **Initialize and register**. |
| AN-03 | Real API key | fail | all | `apiKey =` value is not `digia_xxx` | Put the key from the Digia dashboard. |
| AN-04 | One plugin registered, after the CEP SDK start | fail | clevertap, moengage, webengage | exactly one `Digia.register(`, after the CEP start call, either side of `Digia.initialize(` | Add the call from **Initialize and register**. |
| AN-05 | Host present | fail | all | `Digia.attach(` in the class named by `android:name`, or `DigiaHost` in Compose | Add **Host**. |
| AN-06 | Screen tracking | fail | all | `DigiaScreen(` or `digiaScreen(` or `Digia.setCurrentScreen(` | Add **Screen tracking**. |
| AN-07 | Identity | warn | all | `Digia.setUserId(` and `Digia.clearUserId(` | Add **Identity**. |
| AN-08 | CleverTap native setup | fail | clevertap | `ActivityLifecycleCallback.register(this)` before `super.onCreate()`, or the class extends `CleverTapApplication`; `DigiaCleverTapPlugin.prepareCleverTapCustomTemplates()` in `onCreate` before any `CleverTapAPI` call; account ID in `AndroidManifest.xml` | Add the **CleverTap** step. |
| AN-10 | `initialize` does not block | fail | all | `Digia.initialize(` with `callback = null` or a trailing callback, or the `suspend` form inside a coroutine; no `runBlocking` around it | Use the call from **Initialize and register**. |
| AN-11 | MoEngage Glide | warn | moengage | `com.github.bumptech.glide:glide` in the app module or version catalog | Add Glide from the **MoEngage** step. |
| AN-12 | No stray plugin | fail | digia | no `Digia.register(` | Remove the call, or ask the user which CEP to use. |
| AN-13 | App events sent | fail | digia, dmc | `Digia.trackEvent(` in the analytics wrapper or next to each analytics event call; with no analytics, at least one | Add **Events**. |
| AN-14 | User attributes sent | warn | all | `Digia.setUserAttributes(` | Add **User attributes**. |
| AN-15 | Selected tab anchored | warn | all | each Compose navigation item with a `DigiaAnchor` and a different selected icon has the same anchor key on both icons | Wrap both icons as **Anchors and slots** says. |
| AN-16 | WebEngage SDK in range | fail | webengage | no `com.webengage:android-sdk` 5.2.0 or later in Gradle files or the version catalog | Follow the **WebEngage** step. |
| AN-17 | User hash passed | fail | gamification | `Digia.setUserId(` with `userHash =` | Add **User hash**. If the server does not send a hash yet, tell the user. |
| AN-18 | Rewards entry | warn | gamification | `Digia.openRewards(` | Add the rewards entry from **Gamification**. |
| AN-20 | First Activity is a `ComponentActivity` | warn | all | the Activity with the `MAIN`/`LAUNCHER` intent filter extends `ComponentActivity` or a subclass, or calls `finish()` in `onCreate` | Tell the user the launch splash is skipped on that Activity. |
| AN-21 | System splash hands over | warn | all | if `setKeepOnScreenCondition` is called: its condition reads `isSplashShowing` from `Digia.splash.beginAppLoading(` | Add the handover from **Launch splash**. |
| AN-22 | CEP inline content cleared on logout | warn | clevertap, moengage, webengage | `Digia.clearAllInlineContent(` next to `Digia.clearUserId(` | Add it as **Identity** says. |
| AN-23 | MoEngage BOM in range | fail | moengage | `com.moengage:android-bom`, if the app declares it, below 2.4.0 | Follow the **MoEngage** step. |
| AN-24 | CleverTap SDK in range | fail | clevertap | `com.clevertap.android:clevertap-android-sdk`, if the app declares it, below 9.0.0 | Follow the **CleverTap** step. |
| AN-19 | Core has gamification | fail | gamification | `tech.digia:engage` at the **Gamification** floor | Raise it with consent. |
