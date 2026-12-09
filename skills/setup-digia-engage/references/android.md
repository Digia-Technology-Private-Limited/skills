# Android

Docs: `https://www.digia.tech/docs/developer/<setup>` (`digia-cep` for `digia`, `clevertap`,
`moengage`, `webengage`). For `dmc`, follow the CEP page, then the events and attributes from `digia-cep`.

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
`tech.digia:engage` must meet the floor in [shared.md](shared.md#version-floors).
Add the artifacts to the app module, in the version catalog if the project has one. The
repositories need `mavenCentral()`.

With a CEP, keep the app's own CEP SDK. Set `minSdk` as [shared.md](shared.md#version-floors)
says.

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
Custom KV commands yourself), `themeMode` (`auto`, `light` or `dark`) and `fontFamily`. Add one
only when the user asks.

| CEP | Register call |
|---|---|
| clevertap | `Digia.register(DigiaCleverTapPlugin(applicationContext))` (`com.digia.engage.clevertap`) |
| moengage | `Digia.register(MoEngagePlugin(applicationContext))` (`com.digia.moengage`) |
| webengage | `Digia.register(WebEngagePlugin())` (`com.digia.webengage`) |

Start the CEP SDK before `register`, as its own docs say. Register one plugin. With `dmc`,
register the plugin of its CEP. With `digia`, register no plugin: `initialize` is the whole
setup.

If the app has no `Application` class, create one and set `android:name` on `<application>` in
`AndroidManifest.xml`.

## CEP native steps

- CleverTap: if the `Application` class does not extend `CleverTapApplication`, call
  `ActivityLifecycleCallback.register(this)` before `super.onCreate()`. After `super.onCreate()`,
  call `DigiaCleverTapPlugin.prepareCleverTapCustomTemplates()` before anything that creates the
  CleverTap instance, such as `CleverTapAPI.getDefaultInstance`. It registers the Digia template,
  which CleverTap accepts only before it starts. Add `CLEVERTAP_ACCOUNT_ID`
  and `CLEVERTAP_TOKEN` `<meta-data>` to `AndroidManifest.xml`. Ask the user for them. If they skip,
  write `YOUR_CLEVERTAP_ACCOUNT_ID` and `YOUR_CLEVERTAP_TOKEN`. If the account has a region
  (for example `in1`), also add `CLEVERTAP_REGION`.
- MoEngage: `MoEngage.initialiseDefaultInstance(MoEngage.Builder(this, "YOUR_MOENGAGE_APP_ID").build())`
  before `register`.
  Add `com.github.bumptech.glide:glide:4.16.0` to the app module. Without it, MoEngage stops the app
  when an in-app campaign with an image arrives.
- WebEngage: start WebEngage in the `Application` class as its own docs say, then register. The
  plugin sets up the WebEngage in-app callback itself: add no callback. `engage-webengage` brings
  `com.webengage:android-sdk` 5.1.x and rejects 5.2.0 and later, which fail DEX merging with the
  core. If the app pins WebEngage 5.2.0 or later, tell the user that the plugin needs 5.1.x. With
  their consent, change the app's `com.webengage:android-sdk` version to the latest 5.1.x, in the
  Gradle file or the version catalog that declares it. Do not force it with a
  `resolutionStrategy`.

## Host

Compose: wrap the root content once.

```kotlin
setContent { AppTheme { DigiaHost { AppNavHost() } } }
```

Views, XML or Fragments: add one line to `Application.onCreate`, before or after
`Digia.initialize`. It adds the host to every Activity, so change no layout:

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
in `onResume` of each activity or fragment. The names must match the screen names in the Digia
dashboard, case included.

## Anchors and slots

An anchor marks the view that a tooltip or spotlight points at. A slot shows inline content
(banner, card, story).

Anchors: by default, wrap the icon of each bottom navigation item. Make the key from the item
label, in snake_case. Compose: if the item shows a different icon when selected, wrap both
branches with the same key. Otherwise the selected tab has no anchor:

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
`app:anchorKey`. The items of a menu-based `BottomNavigationView` cannot be wrapped: tell the user,
and propose anchors on the main buttons instead.

Slots: add them yourself, one per screen, on the home screen and on each screen with static
content, for example offers, profile, about, terms, FAQ or order success. Name the key after the
screen, in snake_case: `home_top`, `about_top`. Put the slot at the top of the screen's content,
below the app bar or header. A slot takes no space when no campaign is live. Compose:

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

Ask the user before you add a slot inside a list, a grid or a form.

Give the user the list of keys. The marketer selects the same keys in the Digia dashboard.

## Identity

Next to the app's login and logout code: `Digia.setUserId(user.id)` after login, and
`Digia.clearUserId()` on logout. Keep the CEP's own login call. The user ID is remembered across
launches. Logout clears everything about the previous user, inline content included.

### User hash

Only if the team connects data (PostHog, Segment, Google Analytics) or turns on **Project settings → User
verification** in the Digia Engage Dashboard. Otherwise skip it. The app's server signs the user
ID with the secret from **Project settings → User verification** (HMAC-SHA256, as lowercase hex) and sends
it to the app, for example in the login response. Never put the secret in the app. Pass it with
the user ID:

```kotlin
Digia.setUserId(user.id, userHash = userHash)
```

If the server does not send a hash yet, tell the user. Do not compute it in the app.

## More options

If the app shows its own popup or a payment flow, stop campaigns from covering it:

```kotlin
Digia.setCampaignsSuppressed(true)   // the app's popup opens
Digia.setCampaignsSuppressed(false)  // …and closes
```

While it is on, new popups are skipped, not saved for later. Inline content keeps showing. Add it
only where the app has such a popup or flow.

## Digia-managed campaigns

Only for `digia` and `dmc`. With only a CEP, do not add `trackEvent` or `setUserAttributes`: the
CEP receives the app's events and user data.

A campaign triggers on app open, app foreground, a screen view (from **Screen tracking**), an
anchor or slot becoming visible, or an event that the app sends. Add the events and user
attributes yourself. Do not ask the user which ones.

### Events

Send Digia the events the app already tracks, with the same names and properties, so the
marketer sees the same event names in their analytics tool and in the Digia dashboard:

1. The app has an analytics wrapper that every event goes through, for example an
   `AnalyticsTracker.logEvent` around `FirebaseAnalytics.logEvent`: add one `Digia.trackEvent`
   line inside it.
2. No wrapper: add `Digia.trackEvent` next to each direct analytics call, such as
   `firebaseAnalytics.logEvent`, Mixpanel `track` or Amplitude `track`.
3. No analytics: add it at the app's key actions, such as sign up, login, search, add to cart,
   checkout and purchase. Use snake_case names, and pass the values already in scope.

```kotlin
fun logEvent(name: String, params: Map<String, Any?> = emptyMap()) {
    firebaseAnalytics.logEvent(name, bundleOf(*params.toList().toTypedArray()))
    // Digia Engage: lets Digia-managed campaigns trigger on this event.
    Digia.trackEvent(name, params)
}
```

`trackEvent` takes the event name (1 to 120 characters) and a `Map<String, Any?>` of
properties. Use `String`, number or `Boolean` values, or lists of them: rules compare these. Put
an amount in the properties, for example `mapOf("value" to 650, "currency" to "INR")`. The event
and property names appear in the dashboard after the first event arrives.

### User attributes

Campaign conditions compare these:

1. The app sets user properties in its analytics tool, for example
   `firebaseAnalytics.setUserProperty(name, value)`: send the same name and value with
   `Digia.setUserAttributes`, next to each call or inside the wrapper.
2. Otherwise, right after `Digia.setUserId`, send the profile fields the app already has on the
   user, such as name, email, phone, city, plan and sign-up date.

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

Values are `String`, number, `Boolean` or `List<String>`. Send dates as ISO 8601 strings. Leave
out fields that are null. Calls merge. `setUserAttributes` needs `setUserId` first.
`Digia.clearUserId()` clears them.

## Gamification

Only if the user chose gamification in step 2. The facts behind these steps, the version floor and
the OS floor are in [shared.md](shared.md#gamification). The floating entry and the teaser need no
code. Games and the rewards page show on Android 8.0 (API 26) and later; below that, they do
nothing. `minSdk` stays 24.

**Identity is required.** Add **Identity** and **User hash**, even if neither was needed before.
With **Project settings → User verification** on, a call without the right hash gets no games
and an empty rewards page.

**Rewards entry.** Where the app has a profile or account menu, add a "My rewards" item that opens
the rewards page:

```kotlin
Digia.openRewards(context)
```

Pass an Activity. Another `Context` opens the page in a new task. The SDK declares the screen in
its own manifest. Ask the user where the entry goes if the app has no such menu.

**Reward links.** A reward's button follows its link. To route those links through the app's own
navigation, add `actionHandlers` to `DigiaConfig` (deep links and web links). Add it only when the
user asks. To open the rewards page from a link, see **Rewards page** in
[shared.md](shared.md#gamification): pass the link to `Digia.handleDeepLink(context, uri)` from
the Activity that receives it. Add it only when the user asks.

## Debug deeplink

No step. The SDK declares the `digia-engage://_digia/debug-settings` link in its own manifest.
It opens in debuggable builds only. Test with
`adb shell am start -a android.intent.action.VIEW -d "digia-engage://_digia/debug-settings" <package>`.

## Build

`./gradlew :app:assembleDebug`

## Check

| ID | Rule | Severity | CEP | Detect | Fix |
|---|---|---|---|---|---|
| AN-01 | Core and CEP plugin added | fail | all | `tech.digia:engage` 3.4.1 or later (3.5.0 or later with `Digia.attach(`) in Gradle files or the version catalog, and `tech.digia:engage-<cep>` unless the CEP is `digia` | Missing: add **Dependencies**. Below the floor: see **Versions** in step 6 of SKILL.md. |
| AN-02 | Initialized in `Application.onCreate` | fail | all | `Digia.initialize(` in the class named by `android:name` | Add **Initialize and register**. |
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
| AN-14 | User attributes sent | warn | digia, dmc | `Digia.setUserAttributes(` | Add **User attributes**. |
| AN-15 | Selected tab anchored | warn | all | each Compose navigation item with a `DigiaAnchor` and a different selected icon has the same anchor key on both icons | Wrap both icons as **Anchors and slots** says. |
| AN-16 | WebEngage SDK in range | fail | webengage | no `com.webengage:android-sdk` 5.2.0 or later in Gradle files or the version catalog | Follow the **WebEngage** step. |
| AN-17 | User hash passed | fail | gamification | `Digia.setUserId(` with `userHash =` | Add **User hash**. If the server does not send a hash yet, tell the user. |
| AN-18 | Rewards entry | warn | gamification | `Digia.openRewards(` | Add the rewards entry from **Gamification**. |
| AN-19 | Core has gamification | fail | gamification | `tech.digia:engage` at 3.6.0 or later | See **Versions** in step 6 of SKILL.md. |
