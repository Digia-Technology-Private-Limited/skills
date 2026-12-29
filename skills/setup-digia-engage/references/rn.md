# React Native

The code for each step. The section with the same heading in [shared.md](shared.md) holds the
behaviour and the version floors: read it first.

## Dependencies

Get the latest versions with `npm view <package> version`.

| CEP | Packages |
|---|---|
| clevertap | `@digia-engage/core` `@digia-engage/clevertap` |
| moengage | `@digia-engage/core` `@digia-engage/moengage` |
| webengage | `@digia-engage/core` `@digia-engage/webengage` |
| digia | `@digia-engage/core` |

`dmc` uses its CEP's packages.

Install with the app's package manager (the lockfile tells you which). The plugin packages bring
the native CEP SDK, so the CEP's React Native package (`clevertap-react-native`,
`react-native-moengage`, `react-native-webengage`) is optional. Keep it if the app already uses
it. Do not add it. `react-native-moengage` must be 12.6.x to 12.9.x: 12.5.x and 13.x do not build
with the plugin.

Also install `react-native-svg`. It autolinks only when it is in the app's `package.json`.
Do not change the version of a package that the app already has. If the app's version differs
from the one Digia asks for, npm can install two copies, and native modules break without an
install error. Tell the user, and point them to
`https://www.digia.tech/docs/developer/reference/dependency-conflicts` for the `overrides` or
`resolutions` fix. Add an override only with consent.

iOS: new Digia pod versions are published to the Digia spec repo, not CocoaPods trunk. React
Native CLI: add these two lines at the very top of `ios/Podfile`. Keep the CDN line, or every other
pod stops resolving:

```ruby
source 'https://github.com/Digia-Technology-Private-Limited/digia-podspecs.git'
source 'https://cdn.cocoapods.org/'
```

Then run `pod install --repo-update` in `ios/`. If `pod install` says "None of your spec sources
contain a spec satisfying the dependency: DigiaEngage", the `source` line is missing. When you
upgrade `@digia-engage/core`, do a clean install:
`rm -rf node_modules ios/Pods ios/build && <install> && cd ios && pod install --repo-update`.
Keep `Podfile.lock` and commit the updated one. `SPEC REPOS` in it lists `digia-podspecs`. If CI
caches `Pods/` or DerivedData, tell the user to clear that cache once. Android needs no change.
Details: `https://www.digia.tech/docs/developer/reference/ios-spec-repo/`.

Expo: add `"@digia-engage/core"` to `plugins` in the app config (keep the app's other plugins).
The app config is `app.json`, or `app.config.ts` / `app.config.js` when the app has one: edit that
file, since it can override `app.json`. The plugin adds the spec repo lines to the Podfile at
prebuild. The app needs a development build. Run
`npx expo prebuild --platform ios`, then `cd ios && pod install --repo-update`. Do not add `--clean`
when the app has hand edits in `ios/`: it regenerates the folder and deletes them. If there is
no `android/` folder, also run `npx expo prebuild`. Put other native edits in a config plugin when
the app already uses them for native code, so the next prebuild keeps them.

## Initialize and register

Put this in the app's startup code, once. With no such place, use a `useEffect` in the root
component:

```tsx
import { useEffect } from 'react';
import { Digia } from '@digia-engage/core';
import { DigiaCleverTapPlugin } from '@digia-engage/clevertap';

useEffect(() => {
  (async () => {
    await Digia.register(new DigiaCleverTapPlugin());
    await Digia.initialize({ apiKey: 'digia_xxx' });
  })().catch(console.error);
}, []);
```

With `digia`, call only `Digia.initialize({ apiKey: 'digia_xxx' }).catch(console.error);`.

Awaiting `initialize` delays startup until it returns: see
[shared.md](shared.md#held-before-ready) for when, and what is held until then. To not wait, call
it without `await` and keep `.catch(console.error)`.

Optional config fields:

- `environment: 'sandbox'` for a sandbox API key. The default is `'production'`.
- `logLevel: 'none' | 'error' | 'verbose'`. Only errors are logged by default.
- `actionHandlers: { customKV, deepLink, openURL }` to handle campaign actions in app code.
- `themeMode: 'auto' | 'light' | 'dark'`. Change it later with `Digia.setThemeMode(...)`.
- `fontFamily`: one of the app's fonts for campaign text. Campaigns draw natively, so the font must
  exist in both native projects: iOS lists the files under `UIAppFonts` in `Info.plist`; Android
  needs `android/app/src/main/res/font/<name>.xml` with each weight, registered in
  `MainApplication.onCreate` with `ReactFontManager.getInstance().addCustomFont(this, "<Name>", R.font.<name>)`.
- `linking: { routeViaSystemLinking, inAppBrowser }`. `inAppBrowser` is needed only when a
  campaign opens a URL in an in-app browser.

| CEP | Register call |
|---|---|
| clevertap | `await Digia.register(new DigiaCleverTapPlugin())` from `@digia-engage/clevertap` |
| moengage | `await Digia.register(new DigiaMoEngagePlugin())` from `@digia-engage/moengage` |
| webengage | `await Digia.register(new DigiaWebEngagePlugin())` from `@digia-engage/webengage` |

The plugins take no arguments. An older integration that passes a client, such as
`createCleverTapClient(CleverTap)` or `{ moEngage: ReactMoE }`, should drop it: it is ignored.

Upgrading CleverTap from `@digia-engage/clevertap` 2.x: remove any old `digia.json` and any old
native init class that registers `DigiaTemplate`. The plugin now registers it natively, and a
second registration throws `CleverTapCustomTemplateException` at startup.

## Host

Render `<DigiaHost />` once, as the last child of the root component, after the navigator:

```tsx
<NavigationContainer>{/* app */}</NavigationContainer>
<DigiaHost />
```

Expo Router: `<Stack />` then `<DigiaHost />` in the root `_layout`.

## Screen tracking

Report each screen when it gains focus:

```ts
useFocusEffect(useCallback(() => { Digia.setCurrentScreen('home'); }, []));
```

Or once, on the container:

```tsx
import { createNavigationContainerRef, ParamListBase } from '@react-navigation/native';

const navigationRef = createNavigationContainerRef<ParamListBase>();

<NavigationContainer ref={navigationRef} onStateChange={() => {
  const name = navigationRef.getCurrentRoute()?.name;
  if (name) Digia.setCurrentScreen(name);
}}>
```

With no navigation library, call `Digia.setCurrentScreen(name)` in a `useEffect` that runs when
the visible screen changes.

## Anchors and slots

Import `DigiaAnchorView` and `DigiaSlotView` from `@digia-engage/core`.

Anchors: wrap everything `tabBarIcon` returns, so the focused and unfocused icons share one
anchor. React Navigation:

```tsx
options={{
  tabBarIcon: ({ focused, color, size }) => (
    <DigiaAnchorView anchorKey="nav_home">
      <Icon name={focused ? 'home' : 'home-outline'} color={color} size={size} />
    </DigiaAnchorView>
  ),
}}
```

A custom tab bar: wrap each tab button the same way.

Slots:

```tsx
<ScrollView>
  {/* Digia Engage: shows inline campaigns here. Takes no space when none is live. */}
  <DigiaSlotView placementKey="about_top" />
  <Text>{aboutText}</Text>
</ScrollView>
```

## Identity

```ts
Digia.setUserId(user.id);       // login
Digia.clearUserId();            // logout
Digia.clearAllInlineContent();  // logout, with a CEP
```

### User hash

```ts
Digia.setUserId(user.id, { userHash });
```

## More options

```ts
Digia.setCampaignsSuppressed(true);   // before the app's own flow
Digia.setCampaignsSuppressed(false);  // after it
```

## CEP native steps

### CleverTap

The Digia template must be registered natively, before CleverTap starts. JavaScript runs too
late for this:

- Android `MainApplication.onCreate`: if `MainApplication` does not extend
  `CleverTapApplication`, call `ActivityLifecycleCallback.register(this)` before
  `super.onCreate()`. After `super.onCreate()`, call
  `DigiaCleverTapPlugin.prepareCleverTapCustomTemplates()` (import
  `com.digia.engage.clevertap.DigiaCleverTapPlugin`) before anything that creates the CleverTap
  instance.
- iOS `AppDelegate`, before React Native starts: `import DigiaEngageCleverTap` and
  `import CleverTapSDK`, then `DigiaCleverTapPlugin.prepareCleverTapCustomTemplates()`, then
  `CleverTap.autoIntegrate()`. `prepareCleverTapCustomTemplates()` is Swift only. With an
  Objective-C `AppDelegate.mm`, add a small Swift helper that calls it, and call the helper before
  `[CleverTap autoIntegrate]`.
- The plugin supports the CleverTap Android SDK 7.3.1 or later, below 9.0.0, and the iOS SDK 7.5.1
  or later, below 8.0.0. If the app's `clevertap-react-native` brings a version outside these,
  tell the user.
- If the app uses `clevertap-react-native`, keep its own lines:
  `CleverTapRnAPI.initReactNativeIntegration(this)` on Android and
  `CleverTapReactManager.sharedInstance()?.applicationDidLaunch(options: launchOptions)` on iOS,
  after the calls above.
- Add the CleverTap account ID and token: `CLEVERTAP_ACCOUNT_ID` and `CLEVERTAP_TOKEN`
  `<meta-data>` in `AndroidManifest.xml`, and `CleverTapAccountID` and `CleverTapToken` in
  `Info.plist`. Ask the user for them. If they skip, write `YOUR_CLEVERTAP_ACCOUNT_ID` and
  `YOUR_CLEVERTAP_TOKEN`. If the account has a region (for example `in1`), also add
  `CLEVERTAP_REGION` and `CleverTapRegion`.

### MoEngage

The plugin needs no MoEngage step of its own. Keep the app's MoEngage setup, including
`ReactMoE.initialize(...)` if the app uses `react-native-moengage`, or the
`react-native-expo-moengage` config plugin. If the app does not start MoEngage natively, add the
start. `MoEInitializer` and `MoEngageInitializer` ship in `react-native-moengage`: use them only
when the app has that package. Otherwise use the MoEngage native SDK, which the plugin brings:

- Android `MainApplication.onCreate`, after `super.onCreate()` and before React Native loads.
  With `react-native-moengage`:
  `MoEInitializer.initializeDefaultInstance(applicationContext, MoEngage.Builder(this, "YOUR_MOENGAGE_APP_ID", DataCenter.DATA_CENTER_1))`.
  Without it:
  `MoEngage.initialiseDefaultInstance(MoEngage.Builder(this, "YOUR_MOENGAGE_APP_ID", DataCenter.DATA_CENTER_1).build())`.
  Use the account's data center.
- Android app module: add `com.github.bumptech.glide:glide:4.16.0`. Without Glide, MoEngage
  stops the app when an in-app campaign with an image arrives.
- iOS `AppDelegate`, before React Native starts. With `react-native-moengage`:
  `MoEngageInitializer.sharedInstance().initializeDefaultSDKConfig(MoEngageSDKConfig(appId: "YOUR_MOENGAGE_APP_ID", dataCenter: .data_center_01), andLaunchOptions: launchOptions ?? [:])`.
  Without it, `import MoEngageSDK` and start MoEngage with its native iOS SDK and a
  `MoEngageSDKConfig(appId:dataCenter:)`, as MoEngage's iOS docs say. Use the account's data
  center.
- The plugin supports the MoEngage Android BOM 2.0.0 or later, below 2.4.0, and the iOS SDK 9.18.0
  or later, below 11.0.0. If the app brings a version outside these, tell the user.

### WebEngage

Android: keep the app's WebEngage setup. The plugin needs no `MainApplication` change.

iOS: pass Digia's delegate where the app starts WebEngage in its `AppDelegate`. Without it,
WebEngage renders Digia campaigns itself and users see a grey, empty screen.

```swift
import WebEngage
import DigiaEngageWebEngage

// Inside application(_:didFinishLaunchingWithOptions:), before the return:
WebEngage.sharedInstance().application(
    application,
    didFinishLaunchingWithOptions: launchOptions,
    notificationDelegate: DigiaWebEngagePlugin.notificationDelegate
)
```

With an Objective-C `AppDelegate.mm` or `.m`: the delegate is Swift only, so add
`DigiaWebEngageHelper.swift` to the app target (in `project.pbxproj` too, with a bridging header if
the target has no Swift yet):

```swift
import Foundation
import WebEngage
import DigiaEngageWebEngage

@objc(DigiaWebEngageHelper)
public final class DigiaWebEngageHelper: NSObject {
    @objc public static func inAppDelegate() -> WEGInAppNotificationProtocol {
        return DigiaWebEngagePlugin.notificationDelegate
    }
}
```

Then, in `AppDelegate.mm`:

```objc
#import <WebEngage/WebEngage.h>
#import "YourApp-Swift.h" // your Xcode product module name

// Inside application:didFinishLaunchingWithOptions:, before the return:
[[WebEngage sharedInstance] application:application
          didFinishLaunchingWithOptions:launchOptions
                   notificationDelegate:[DigiaWebEngageHelper inAppDelegate]];
```

If the app already has this call, change only its `notificationDelegate:` value and keep its other
arguments, such as `autoRegister:`.

Both languages:

- Start WebEngage once. Replace `weBridge.autoRegister(...)` or `notificationDelegate: weBridge`
  from `react-native-webengage`; do not add a second start.
- Keep push: if the app used that bridge, set
  `WebEngage.sharedInstance().pushNotificationDelegate = weBridge` before the call.
- WebEngage accepts one in-app delegate, so the in-app JS callbacks of `react-native-webengage`
  (prepared, shown, clicked, dismissed) stop on iOS. If the app uses them, tell the user first.
- Upgrade from plugin 1.x: `WEDigiaSuppressProxy` is gone; replace it and its
  `import DigiaWebEngage`.
- Expo: make the change with a config plugin, because prebuild regenerates `AppDelegate.swift`.

On React Native 0.75 or later, if the app uses `react-native-webengage`, add this line at the top
of `ios/Podfile`:

```ruby
ENV['WEBENGAGE_DISABLE_SPM'] = 'true'
```

The iOS pods need the **Build target** in [shared.md](shared.md#version-floors).

Android: the plugin supports `com.webengage:android-sdk` 5.1.x and rejects 5.2.0 or later, which
fails Gradle resolution. If the app or `react-native-webengage` asks for 5.2.0 or later, tell the
user. With their consent, pin it in `android/app/build.gradle`:
`implementation("com.webengage:android-sdk") { version { strictly("[5.1.0, 5.2.0[") } }`.

### Digia

No CEP SDK. Add **Digia-managed campaigns**.

## Digia-managed campaigns

The screen view comes from **Screen tracking**.

### Events

A typical wrapper is a `track` helper around Firebase `logEvent`. Direct calls: Firebase
`logEvent`, Mixpanel `track`, Amplitude `track` or Segment `track`.

```ts
export function track(name: string, params: Record<string, string | number | boolean> = {}) {
  analytics().logEvent(name, params);
  // Digia Engage: lets Digia-managed campaigns trigger on this event.
  Digia.trackEvent(name, params);
}
```

Properties: `{ value: 650, currency: 'INR' }`.

### User attributes

User properties in analytics: for example Firebase `setUserProperty(name, value)`.

```ts
Digia.setUserId(user.id);
// Digia Engage: campaign conditions can compare these attributes.
Digia.setUserAttributes({
  name: user.name,
  email: user.email,
  city: user.city,
  signup_date: user.createdAt.toISOString(),
});
```

Leave out fields that are `undefined` too.

## Gamification

Rewards entry:

```ts
Digia.openRewards();
```

It takes no arguments.

Reward links: `actionHandlers.deepLink` and `actionHandlers.openURL`. The SDK's rewards link,
`<scheme>://_digia/rewards`, needs no code: after `initialize`, the core listens for incoming
links and opens the rewards page for it, as long as the app's scheme is registered.

## Launch splash

[shared.md](shared.md#launch-splash) holds the behaviour. No code is needed: the splash is drawn
natively before JavaScript loads. The **Launch splash** floor applies.

If the app keeps its own splash up from JavaScript, hand over where it hides it now:

| Library | Hide call |
|---|---|
| `expo-splash-screen` | `SplashScreen.hideAsync()`, after `SplashScreen.preventAutoHideAsync()` |
| `react-native-bootsplash` | `BootSplash.hide()` |
| `react-native-splash-screen` | `SplashScreen.hide()` |

```tsx
// Digia Engage: hands the app's splash over to Digia's launch splash when one shows.
const loading = await Digia.splash.beginAppLoading({ maxWait: 5 });
const handedOver = loading.isSplashShowing;
if (handedOver) await SplashScreen.hideAsync();
try {
  await loadMyStartupData(); // the app's existing start-up work
} finally {
  loading.finish();
  if (!handedOver) await SplashScreen.hideAsync();
}
```

`maxWait` is in seconds (default and most 10), counted from the splash's first frame, which is
drawn before JavaScript loads. `isSplashShowing` is a snapshot from when the promise resolved.

On Android, `react-native-splash-screen` shows before JavaScript can hide it, so it covers about
the first second of Digia's splash. Tell the user that `react-native-bootsplash` or
`expo-splash-screen` avoid this; do not swap the library.

Android: the first Activity must be a `ComponentActivity`, as [shared.md](shared.md#launch-splash)
says. `MainActivity` extends `ReactActivity`, which is one. Check any Activity placed before it.

## Debug deeplink

iOS: add a `CFBundleURLTypes` entry with `digia-engage` in `CFBundleURLSchemes` to `Info.plist`
(Expo: `expo.ios.infoPlist`). If `AppDelegate` has no `application(_:open:options:)`, add it and
return `RCTLinkingManager.application(app, open: url, options: options)`. If another SDK (Branch,
AppsFlyer, Facebook, Firebase Dynamic Links) handles links there and can return early, call
`RCTLinkingManager` first and keep its result, so the Digia link always reaches it:
`let handled = RCTLinkingManager.application(app, open: url, options: options); return OtherSDK.application(app, open: url, options: options) || handled`.

`@digia-engage/core` listens for the link itself. Add no JavaScript routing for it.

## Build

- Android: `cd android && ./gradlew assembleDebug`. Add `-PreactNativeArchitectures=arm64-v8a`
  for a faster check build.
- iOS: `cd ios && pod install && xcodebuild -workspace *.xcworkspace -scheme <App> -sdk iphonesimulator -destination 'generic/platform=iOS Simulator' -configuration Debug build`
- TypeScript: `npx tsc --noEmit`

## Check

Floors are the rows in [shared.md](shared.md#version-floors). Below a floor: see **Below the
floor** there.

| ID | Rule | Severity | CEP | Detect | Fix |
|---|---|---|---|---|---|
| RN-01 | Core package installed | fail | all | `@digia-engage/core` at the **Core** floor in `package.json` | Missing: install it. Below the floor: raise it with consent. |
| RN-02 | CEP plugin installed | fail | clevertap, moengage, webengage | the plugin package from **Dependencies** in `package.json`; `react-native-moengage`, if present, is 12.6.x to 12.9.x | Install the plugin. |
| RN-03 | Plugin registered | fail | clevertap, moengage, webengage | a call to `Digia.register(` with a plugin instance, in any form: awaited or not, on its own line, with the plugin in a variable, or chained; before or after `Digia.initialize(` | Add the call from **Initialize and register**. |
| RN-04 | Real API key | fail | all | `apiKey:` value is not `digia_xxx` | Put the key from the Digia dashboard. |
| RN-05 | One `<DigiaHost />`, last child of the root | fail | all | exactly one `<DigiaHost` in the source | Add it after the navigator. |
| RN-06 | One plugin registered | fail | all | one `Digia.register(`; for `digia`, none | Add or remove the call as **Initialize and register** says. |
| RN-07 | Screen tracking | fail | all | `Digia.setCurrentScreen(` | Add **Screen tracking**. |
| RN-08 | Identity | warn | all | `Digia.setUserId(` and `Digia.clearUserId(` | Add **Identity**. |
| RN-10 | CleverTap native setup | fail | clevertap | `ActivityLifecycleCallback.register` (or `MainApplication` extends `CleverTapApplication`) and `prepareCleverTapCustomTemplates()` in `MainApplication`; `prepareCleverTapCustomTemplates()` before `CleverTap.autoIntegrate` in `AppDelegate`; account ID on both platforms | Add the **CleverTap** steps. |
| RN-11 | MoEngage started | fail | moengage | a MoEngage start on each platform: `MoEInitializer.initializeDefaultInstance(` or `MoEngage.initialiseDefaultInstance(` on Android, `MoEngageInitializer.sharedInstance()` or a `MoEngage.sharedInstance.initializeDefault` call on iOS; or `react-native-expo-moengage` in the app config `plugins` | Add the **MoEngage** steps. |
| RN-12 | WebEngage Podfile flag | fail | webengage | with React Native 0.75+ and `react-native-webengage`: `WEBENGAGE_DISABLE_SPM` at the top of `ios/Podfile` | Add the **WebEngage** step. |
| RN-29 | WebEngage iOS delegate | fail | webengage | `DigiaWebEngagePlugin.notificationDelegate` passed in the only WebEngage start in `AppDelegate`, directly or through a Swift helper from Objective-C, or added by an Expo config plugin | Add the **WebEngage** step. |
| RN-13 | iOS debug deeplink scheme | warn | all | `digia-engage` in `CFBundleURLSchemes` | Add **Debug deeplink**. |
| RN-15 | MoEngage Glide | warn | moengage | `com.github.bumptech.glide:glide` in `android/app/build.gradle(.kts)` | Add Glide from the **MoEngage** step. |
| RN-18 | App events sent | fail | digia, dmc | `Digia.trackEvent(` in the analytics wrapper or next to each analytics event call; with no analytics, at least one | Add **Events**. |
| RN-19 | User attributes sent | warn | all | `Digia.setUserAttributes(` | Add **User attributes**. |
| RN-20 | Selected tab anchored | warn | all | each `tabBarIcon` returns a `DigiaAnchorView` around both its focused and unfocused icon | Wrap the icon as **Anchors and slots** says. |
| RN-21 | Digia spec repo | fail | all | Expo: `@digia-engage/core`, or a local plugin that adds the spec repo `source` line (such as `withDigiaPodspecsSource`), in `plugins` of `app.json` or `app.config.(ts\|js)`; React Native CLI: `digia-podspecs.git` and `cdn.cocoapods.org` `source` lines at the top of `ios/Podfile` | Add the step from **Dependencies** and run `pod install --repo-update`. |
| RN-22 | User hash passed | fail | gamification | `Digia.setUserId(` with `{ userHash` | Add **User hash**. If the server does not send a hash yet, tell the user. |
| RN-23 | Rewards entry | warn | gamification | `Digia.openRewards(` | Add the rewards entry from **Gamification**. |
| RN-25 | App splash hands over | warn | all | if the app calls a hide call from **Launch splash**: `Digia.splash.beginAppLoading(`, and the hide call both when `isSplashShowing` is true and when it is false | Add the handover from **Launch splash**. |
| RN-26 | First Activity is a `ComponentActivity` | warn | all | the Activity with the `MAIN`/`LAUNCHER` intent filter in `android/app/src/main/AndroidManifest.xml` extends `ReactActivity` or another `ComponentActivity`, or calls `finish()` in `onCreate` | Tell the user the launch splash is skipped on that Activity. |
| RN-27 | CEP inline content cleared on logout | warn | clevertap, moengage, webengage | `Digia.clearAllInlineContent(` next to `Digia.clearUserId(` | Add it as **Identity** says. |
| RN-28 | `react-native-svg` in the app | fail | all | `react-native-svg` in the app's `package.json`; one installed version (`npm ls react-native-svg`) | Install it as **Dependencies** says. |
| RN-24 | Core has gamification | fail | gamification | `@digia-engage/core` at the **Gamification** floor in `package.json` | Raise it with consent. |
