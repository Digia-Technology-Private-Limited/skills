# Flutter

Docs: `https://www.digia.tech/docs/developer/<setup>`: `digia-cep` for `digia`, `clevertap`,
`moengage` or `webengage`. For `dmc`, follow the CEP's page, plus the events and user attributes
from `digia-cep`.

## Dependencies

| CEP | Command |
|---|---|
| digia | `flutter pub add digia_engage:^2.4.1` |
| clevertap | `flutter pub add digia_engage:^2.4.1 digia_engage_clevertap:^2.0.0 clevertap_plugin:^3.8.1` |
| moengage | `flutter pub add digia_engage:^2.4.1 digia_moengage_plugin:^2.0.0 moengage_flutter:^10.5.0` |
| webengage | `flutter pub add digia_engage:^2.4.1 digia_webengage_plugin:^2.0.0 webengage_flutter:^1.7.0` |

`dmc` uses its CEP's packages.

If pub cannot find `digia_engage_clevertap` 2.0.0, stop and tell the user. Do not use 1.x: it
needs `digia_engage` 1.x.

Do not change the version of a package that is already in the app's `pubspec.yaml`. `digia_engage`
2.4.1 needs these major versions: `flutter_svg` 2, `share_plus` 11, `package_info_plus` 8,
`carousel_slider` 5, `lottie` 3, `uuid` 4, `connectivity_plus` 6 or 7, `sqflite` 2, `http` 1,
`flutter_cache_manager` 3, `webview_flutter` 4, `webview_flutter_android` 3 or 4,
`webview_flutter_wkwebview` 3 (not 4), and dio 5.9.1 or later. `connectivity_plus` adds the Android `ACCESS_NETWORK_STATE` permission. If `pub add` fails on one of them, it adds nothing. Then add the Digia lines to
`dependencies` by hand, and add a `dependency_overrides` entry with the version Digia needs, with
a comment:

```yaml
dependency_overrides:
  # Digia Engage needs flutter_svg 2. The app declares ^1.1.6.
  flutter_svg: ^2.0.17
```

App code that uses the old API can then fail, for example `precachePicture` in `flutter_svg` 1.
Do not change that code. Tell the user each override and each error it causes.

`digia_engage`, Dart and Flutter must meet the floors in [shared.md](shared.md#version-floors).

iOS: set the deployment target to 15.0 or later, as [shared.md](shared.md#version-floors) says. Xcode 27 rejects the `flutter create`
default of 13.0. In `ios/Podfile`, set `platform :ios, '15.0'`, and set
`IPHONEOS_DEPLOYMENT_TARGET = 15.0` in `ios/Runner.xcodeproj/project.pbxproj`. If pods still
report 13.0, add this inside the Podfile's `post_install` loop, after
`flutter_additional_ios_build_settings(target)`:

```ruby
target.build_configurations.each do |config|
  config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.0'
end
```

`flutter build ios` shows the deployment target error only as a warning. It then prints
"Encountered error while building for simulator".

Campaigns show from iOS 15. Games and the rewards page need iOS 17: see
[shared.md](shared.md#gamification).

If the app already has the CEP SDK, leave it out of the command, so its version stays. The Digia
plugins do not support the next major CEP SDK version (`clevertap_plugin` 4, `moengage_flutter` 11,
`webengage_flutter` 2). If the app uses one, tell the user that the plugin needs the range in the
command, and ask before you add an override for it.

Imports:

| CEP | Import |
|---|---|
| all | `package:digia_engage/digia_engage.dart` |
| clevertap | `package:digia_engage_clevertap/digia_engage_clevertap.dart` |
| moengage | `package:digia_moengage_plugin/digia_moengage_plugin.dart`, `package:moengage_flutter/moengage_flutter.dart` |
| webengage | `package:digia_webengage_plugin/digia_webengage_plugin.dart` |

## Initialize and register

In `main`, before `runApp`. Start the CEP first. Then start Digia and register the plugin on the
next line. `register` works on either side of `initialize` (see
[shared.md](shared.md#call-order)), but before it the SDK logs a misleading
`register() ignored` error:

```dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  final digiaReady = Digia.initialize(DigiaConfig(apiKey: 'digia_xxx'));
  Digia.register(DigiaCleverTapPlugin());
  await digiaReady;
  runApp(const MyApp());
}
```

With `digia`, call only `await Digia.initialize(DigiaConfig(apiKey: 'digia_xxx'));`.

Awaiting `initialize` delays startup until it returns: see
[shared.md](shared.md#held-before-ready) for when, and what is held until then. To not wait, use
`unawaited(digiaReady);` with `import 'dart:async';`.

| CEP | Register call |
|---|---|
| digia | none |
| clevertap | `Digia.register(DigiaCleverTapPlugin())` |
| moengage | `Digia.register(MoEngagePlugin(instance: moEngage))` |
| webengage | `Digia.register(DigiaWebEngagePlugin())` |

MoEngage: create the Dart `MoEngageFlutter` instance, call `initialise()`, and pass the same
instance to the plugin. You also start MoEngage natively (**CEP native steps**). Both are needed.

```dart
final moEngage = MoEngageFlutter('YOUR_MOENGAGE_APP_ID');
moEngage.initialise();
final digiaReady = Digia.initialize(DigiaConfig(apiKey: 'digia_xxx'));
Digia.register(MoEngagePlugin(instance: moEngage));
await digiaReady;
```

Register one plugin. A second `register` replaces the first. With `dmc`, register its CEP's
plugin. With `digia`, register no plugin.

## Host and screen tracking

```dart
MaterialApp(
  navigatorObservers: [DigiaNavigatorObserver()],
  builder: (context, child) => DigiaHost(child: child!),
)
```

The observer gives the SDK the app's navigator. Do not add a navigator key. If the app already
passes a `navigatorKey` to `MaterialApp`, also pass it: `DigiaHost(navigatorKey: navigatorKey, ...)`.

GoRouter: `GoRouter(observers: [DigiaNavigatorObserver()])` and `MaterialApp.router(builder: ...)`
with the same `DigiaHost`. Each `ShellRoute` needs its own observer. With shell routes, pass the
root navigator key to `DigiaHost` too, so the SDK shows nudges above the shell.

The observer reports `route.settings.name`. Give each route a `name`. For tabs in one route, call
`Digia.setCurrentScreen('tab_name')` on tab change. The names must match the screen names in the
Digia dashboard, case included.

Mount one `DigiaHost`. Two hosts show each nudge twice.

## Anchors and slots

An anchor marks the widget that a tooltip or spotlight points at. A slot shows inline content
(banner, card, story) and takes no space when no campaign is live.

Anchors: by default, wrap the icon of each bottom navigation item. Make the key from the item
label, in snake_case. The selected tab shows `activeIcon` in place of `icon`, so if the item has
an `activeIcon`, wrap it too, with the same key. Otherwise the selected tab has no anchor:

```dart
BottomNavigationBarItem(
  icon: DigiaAnchor(anchorKey: 'nav_home', child: const Icon(Icons.home_outlined)),
  activeIcon: DigiaAnchor(anchorKey: 'nav_home', child: const Icon(Icons.home)),
  label: 'Home',
)
```

Material 3: `NavigationDestination` has `icon` and `selectedIcon`. Wrap both the same way.

Slots: add them yourself, one per screen, on the home screen and on each screen with static
content, for example offers, profile, about, terms, FAQ or order success. Name the key after the
screen, in snake_case: `home_top`, `about_top`. Put the slot at the top of the screen's content,
below the app bar or header. If the content is one widget, such as a `Text` in a scroll view,
put it and the slot in a `Column`:

```dart
SingleChildScrollView(
  child: Column(
    crossAxisAlignment: CrossAxisAlignment.stretch,
    children: [
      // Digia Engage: shows inline campaigns here. Takes no space when none is live.
      const DigiaSlot('about_top'),
      Text(aboutText),
    ],
  ),
)
```

Ask the user before you add a slot inside a list, a grid or a form.

Give the user the list of keys. The marketer selects the same keys in the Digia dashboard.

## Identity

Next to the app's existing login and logout code:

```dart
await Digia.setUserId(user.id);   // login
await Digia.clearUserId();        // logout
```

Call `setUserId` after every login and on app start when a user is already logged in. Keep the
CEP's own login call. It does not reach Digia. MoEngage: `moEngage.identifyUser(user.id)`
on login, `moEngage.logout()` on logout.

Put the API key where the app keeps its other keys, for example `--dart-define`. If the app has no
such place, write it in `main`.

### User hash

Optional. Add it when the team connects data or turns on **Project settings → User verification** in the
Digia Engage Dashboard. The app's backend computes the hash. Pass it with the user ID:

```dart
await Digia.setUserId(user.id, userHash: userHash);
```

## More options

If the app shows its own popups, onboarding or a payment flow, hold Digia campaigns while it does:

```dart
Digia.setCampaignsSuppressed(true);   // before the app's own flow
Digia.setCampaignsSuppressed(false);  // after it
```

## Digia-managed campaigns

Only for `digia` and `dmc`. With only a CEP, do not add `trackEvent` or `setUserAttributes`: the CEP receives
the app's events and user data.

A campaign triggers on app open, app foreground, a screen view (from **Host and screen
tracking**), an anchor or slot becoming visible, or an event that the app sends. Add the events
and user attributes yourself. Do not ask the user which ones.

### Events

Send Digia the events the app already tracks, with the same names and properties, so the
marketer sees the same event names in their analytics tool and in the Digia dashboard:

1. The app has an analytics wrapper that every event goes through, for example an
   `AnalyticsService.logEvent` around `FirebaseAnalytics.instance.logEvent`: add one
   `Digia.trackEvent` line inside it.
2. No wrapper: add `Digia.trackEvent` next to each direct analytics call, such as
   `FirebaseAnalytics.instance.logEvent`, Mixpanel `track` or Amplitude `logEvent`.
3. No analytics: add it at the app's key actions, such as sign up, login, search, add to cart,
   checkout and purchase. Use snake_case names, and pass the values already in scope.

```dart
Future<void> logEvent(String name, {Map<String, Object>? parameters}) async {
  await FirebaseAnalytics.instance.logEvent(name: name, parameters: parameters);
  // Digia Engage: lets Digia-managed campaigns trigger on this event.
  Digia.trackEvent(name, properties: parameters ?? const {});
}
```

`trackEvent` takes the event name and `properties` only. 2.3.0 removed `value` and `currency`:
put an amount in `properties`, for example `{'value': 650, 'currency': 'INR'}`. Use `String`,
`num` or `bool` property values: rules compare these. The event and property names appear in the
dashboard after the first event arrives.

### User attributes

Campaign conditions compare these:

1. The app sets user properties in its analytics tool, for example
   `FirebaseAnalytics.instance.setUserProperty(name: ..., value: ...)`: send the same name and
   value with `Digia.setUserAttributes`, next to each call or inside the wrapper.
2. Otherwise, right after `Digia.setUserId`, send the profile fields the app already has on the
   user, such as name, email, phone, city, plan and sign-up date.

```dart
await Digia.setUserId(user.id);
// Digia Engage: campaign conditions can compare these attributes.
await Digia.setUserAttributes({
  'name': user.name,
  'email': user.email,
  'city': user.city,
  'signup_date': user.createdAt.toIso8601String(),
});
```

Values are `String`, `num`, `bool` or `List<String>`. Send dates as ISO 8601 strings. Leave out
fields that are null. Calls merge. `Digia.clearUserId()` clears them.

## CEP native steps

### CleverTap

The Digia template registers itself on both platforms. Android still needs a custom `Application`
class: create `MainApplication.kt` next to `MainActivity.kt`, in the same package, and set
`android:name=".MainApplication"` on `<application>`:

```kotlin
import com.clevertap.android.sdk.ActivityLifecycleCallback
import io.flutter.app.FlutterApplication

class MainApplication : FlutterApplication() {
    override fun onCreate() {
        ActivityLifecycleCallback.register(this)
        super.onCreate()
    }
}
```

iOS `AppDelegate`, in `didFinishLaunchingWithOptions` before `return super.application(...)`.
Import `CleverTapSDK` and `clevertap_plugin`:

```swift
CleverTap.autoIntegrate()
CleverTapPlugin.sharedInstance()?.applicationDidLaunch(options: launchOptions)
```

Do not call `CleverTapPluginCustomTemplates.registerCustomTemplates`. It does not compile with a
plain string. The plugin already registers `DigiaTemplate`.

Add the CleverTap account ID and token: `CLEVERTAP_ACCOUNT_ID` and `CLEVERTAP_TOKEN`
`<meta-data>` in `AndroidManifest.xml`, and `CleverTapAccountID` and `CleverTapToken` in
`Info.plist`. Ask the user for them. If they skip, write placeholders. If the account has a
region (for example `in1`), also add `CLEVERTAP_REGION` and `CleverTapRegion`.

### MoEngage

Start MoEngage natively on both platforms, as MoEngage requires. Digia adds no native step.
Ask the user for the MoEngage App ID and data center. If they skip, write placeholders.

Android: create `MainApplication.kt` next to `MainActivity.kt`, in the same package, and set
`android:name=".MainApplication"` on `<application>`:

```kotlin
import com.moengage.core.DataCenter
import com.moengage.core.MoEngage
import com.moengage.flutter.MoEInitializer
import io.flutter.app.FlutterApplication

class MainApplication : FlutterApplication() {
    override fun onCreate() {
        super.onCreate()
        MoEInitializer.initialiseDefaultInstance(applicationContext,
            MoEngage.Builder(this, "YOUR_MOENGAGE_APP_ID", DataCenter.DATA_CENTER_1))
    }
}
```

Note the spelling `initialise`. `DATA_CENTER_1` matches data center 1: use the user's.

Add Glide to `android/app/build.gradle(.kts)`. Without it, MoEngage stops the app when an in-app
campaign with an image arrives:

```kotlin
dependencies {
    implementation("com.github.bumptech.glide:glide:4.16.0")
}
```

iOS `AppDelegate`, with `import MoEngageSDK` and `import moengage_flutter_ios`:

```swift
MoEngageInitializer.sharedInstance.initializeDefaultInstance(
    MoEngageSDKConfig(appId: "YOUR_MOENGAGE_APP_ID", dataCenter: .data_center_01),
    launchOptions: launchOptions)
```

### WebEngage

Android, in a custom `Application` class (create it as in **MoEngage**):

```kotlin
WebengageInitializer.initialize(this,
    WebEngageConfig.Builder().setWebEngageKey("YOUR_WEBENGAGE_LICENSE").build())
```

The classes are `com.webengage.webengage_plugin.WebengageInitializer` and
`com.webengage.sdk.android.WebEngageConfig`.

iOS: add `WEGLicenseCode` to `Info.plist`. In `AppDelegate`, import `WebEngage`,
`webengage_flutter` and `digia_webengage_plugin`. Hold the WebEngage bridge and a
`DigiaDelegateProxy` in properties, and pass the proxy as the notification delegate. WebEngage
keeps only a weak reference, and `DigiaSuppressPlugin.shared` can be nil at launch:

```swift
var bridge: WebEngagePlugin? = nil
private let digiaNotifProxy = DigiaDelegateProxy()

// in didFinishLaunchingWithOptions, after GeneratedPluginRegistrant.register(with: self):
bridge = WebEngagePlugin()
WebEngage.sharedInstance().pushNotificationDelegate = self.bridge
WebEngage.sharedInstance().application(application,
    didFinishLaunchingWithOptions: launchOptions,
    notificationDelegate: digiaNotifProxy)
```

Without it, WebEngage renders the Digia campaign itself.

## Gamification

Only if the user chose gamification in step 2. The facts behind these steps, the version floor and
the OS floor are in [shared.md](shared.md#gamification). Use `digia_engage` 2.4.1 or later. The
floating entry and the teaser need no code. Games and the rewards page show on Android 8.0
(API 26) and later, and on iOS 17 and later.

**Identity is required.** Add **Identity** and **User hash**, even if neither was needed before.
With **Project settings → User verification** on, a call without the right hash gets no games
and an empty rewards page.

**Rewards entry.** Where the app has a profile or account menu, add a "My rewards" item that opens
the rewards page:

```dart
ListTile(
  title: const Text('My rewards'),
  // Digia Engage: opens the rewards page.
  onTap: Digia.openRewards,
)
```

`openRewards` takes no `context`. It uses the navigator from `DigiaNavigatorObserver`, so **Host
and screen tracking** must be in place. Ask the user where the entry goes if the app has no such
menu.

**Reward links.** A reward's button follows its link. To route those links through the app's own
navigation, add `actionHandlers: DigiaActionHandlers(deepLink: ..., openURL: ...)` to
`DigiaConfig`. Add it only when the user asks. To open the rewards page from a link, see
**Rewards page** in [shared.md](shared.md#gamification): where `app_links`, `uni_links` or
`go_router` handles incoming URLs, call `if (Digia.handleDeepLink(uri)) return;` first. Add it
only when the user asks.

## Debug deeplink

iOS: add `digia-engage` to `CFBundleURLSchemes` in `ios/Runner/Info.plist`. If the file has no
`CFBundleURLTypes`, add it:

```xml
<key>CFBundleURLTypes</key>
<array><dict><key>CFBundleURLSchemes</key><array><string>digia-engage</string></array></dict></array>
```

Android needs no step.

If `app_links`, `uni_links` or `go_router` handles incoming URLs, forward the Digia link first:

```dart
if (Digia.isDebugSettingsDeepLink(uri)) {
  Digia.openDebugSettings(context);
  return;
}
```

Use a `context` below the app's `Navigator`, for example the context of the current screen. If the
app has a `navigatorKey`, use `navigatorKey.currentContext!`.

## Build

- `flutter analyze`
- `flutter build apk --debug`
- `flutter build ios --simulator --debug --no-codesign`

## Check

| ID | Rule | Severity | CEP | Detect | Fix |
|---|---|---|---|---|---|
| FL-01 | Core package added | fail | all | `digia_engage:` 2.3.0 or later in `pubspec.yaml` | Missing: run **Dependencies**. Below the floor: see **Versions** in step 6 of SKILL.md. |
| FL-02 | CEP plugin and CEP SDK added | fail | clevertap, moengage, webengage | both packages from **Dependencies** in `pubspec.yaml` | Add the pair. |
| FL-03 | `initialize` started and plugin registered before `runApp` | fail | all | `Digia.initialize(` and `Digia.register(` (if any) in `main`, or in a function `main` calls, both before `runApp(`; `register` on either side of `initialize` | Use the order in **Initialize and register**. |
| FL-04 | Real API key | fail | all | `apiKey:` value is not `digia_xxx` | Put the key from the Digia dashboard. |
| FL-05 | One plugin registered | fail | clevertap, moengage, webengage | exactly one `Digia.register(` | Add the call from **Initialize and register**. |
| FL-15 | No stray plugin | fail | digia | no `Digia.register(` | Remove the call, or ask the user which CEP to use. |
| FL-16 | App events sent | fail | digia, dmc | `Digia.trackEvent(` in the analytics wrapper or next to each analytics event call; with no analytics, at least one | Add **Events**. |
| FL-17 | User attributes sent | warn | digia, dmc | `Digia.setUserAttributes(` | Add **User attributes**. |
| FL-18 | Selected tab anchored | warn | all | each bottom navigation item with a `DigiaAnchor` on `icon` and an `activeIcon` or `selectedIcon` has the same `anchorKey` on both | Wrap the active icon as **Anchors and slots** says. |
| FL-06 | One `DigiaHost` in the app builder | fail | all | exactly one `DigiaHost(`, inside `builder:` | Add **Host and screen tracking**. |
| FL-07 | Screen tracking | fail | all | `DigiaNavigatorObserver()` in `navigatorObservers` or GoRouter `observers`, or `Digia.setCurrentScreen(` | Add the observer. |
| FL-08 | Identity | warn | all | `Digia.setUserId(` and `Digia.clearUserId(` | Add **Identity**. |
| FL-09 | CleverTap native setup | fail | clevertap | `ActivityLifecycleCallback.register` in the Android `Application`, `CleverTap.autoIntegrate()` in `AppDelegate`, account ID on both platforms | Add the **CleverTap** steps. |
| FL-10 | MoEngage started, same instance passed | fail | moengage | `MoEngagePlugin(instance:` with the initialised `MoEngageFlutter` | Add the **MoEngage** steps. |
| FL-11 | WebEngage iOS delegate | fail | webengage | `DigiaDelegateProxy` held in a property and passed as `notificationDelegate` | Add the **WebEngage** steps. |
| FL-12 | iOS debug deeplink scheme | warn | all | `digia-engage` in `ios/Runner/Info.plist` `CFBundleURLSchemes` | Add **Debug deeplink**. |
| FL-13 | iOS deployment target | fail | all | `platform :ios, '15.0'` or later in `ios/Podfile` | Add the iOS step in **Dependencies**. |
| FL-14 | MoEngage Glide | fail | moengage | `com.github.bumptech.glide:glide` in `android/app/build.gradle(.kts)` | Add Glide from **MoEngage**. |
| FL-19 | User hash passed | fail | gamification | `Digia.setUserId(` with `userHash:` | Add **User hash**. If the server does not send a hash yet, tell the user. |
| FL-20 | Rewards entry | warn | gamification | `Digia.openRewards` | Add the rewards entry from **Gamification**. |
| FL-21 | Core has gamification | fail | gamification | `digia_engage:` 2.4.1 or later in `pubspec.yaml` | See **Versions** in step 6 of SKILL.md. |
| FL-22 | Flutter and Dart floor | fail | all | `flutter --version` shows Flutter 3.29 and Dart 3.6 or later. Without Flutter installed: the `environment:` `flutter:` lower bound in `pubspec.yaml` is 3.29 or later, else `warn`. An app `sdk:` lower bound below 3.6 is fine: pub checks the installed SDK | Tell the user to upgrade Flutter; `flutter pub get` fails below 3.29. |
