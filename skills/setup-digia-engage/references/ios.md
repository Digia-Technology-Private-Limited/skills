# iOS

The code for each step. The section with the same heading in [shared.md](shared.md) holds the
behaviour and the version floors: read it first.

## Dependencies

Add the core package, and with a CEP also its plugin package, with Swift Package Manager at
their latest tags. `dmc` uses the packages of its CEP.

| Package | URL | Product | When |
|---|---|---|---|
| Core | `https://github.com/Digia-Technology-Private-Limited/digia_engage_iOS.git` | `DigiaEngage` | always |
| CleverTap | `https://github.com/Digia-Technology-Private-Limited/digia_engage_clevertap_iOS.git` | `DigiaEngageCleverTap` | clevertap |
| MoEngage | `https://github.com/Digia-Technology-Private-Limited/de_ios_moengage.git` | `DigiaMoEngage` | moengage |
| WebEngage | `https://github.com/Digia-Technology-Private-Limited/de_ios_webengage.git` | `DigiaEngageWebEngage` | webengage |

Get the latest tag with `git ls-remote --tags <url>`, and write it in place of `X.Y.Z` below. Edit
`Package.swift`, for example
`.package(url: "https://github.com/Digia-Technology-Private-Limited/digia_engage_iOS.git", from: "X.Y.Z")`,
or the Xcode project package references.

Pick the tool from how the app brings its CEP SDK. Each plugin brings its CEP SDK in the same
tool: the Swift package adds the CEP's Swift package, and the pod depends on the CEP's pod. So with
a CEP, use CocoaPods when the app gets the CEP SDK from its `Podfile`, even if it has other SPM
packages, and SPM when it gets it from SPM. Otherwise the CEP SDK is linked twice and the build
fails with duplicate symbols. With `digia`: use CocoaPods if the app has a `Podfile` and no SPM
packages, else SPM. New Digia pod versions are
published to the Digia spec repo, not CocoaPods trunk. Add the two `source` lines at the very top
of the `Podfile`. Keep the CDN line, or every other pod stops resolving:

```ruby
source 'https://github.com/Digia-Technology-Private-Limited/digia-podspecs.git'
source 'https://cdn.cocoapods.org/'

platform :ios, '15.0'

target 'YourApp' do
  pod 'DigiaEngage', '~> X.Y' # X.Y: major and minor of the latest tag
  pod 'DigiaEngageCleverTap' # with CleverTap; DigiaMoEngage with MoEngage; DigiaEngageWebEngage with WebEngage
end
```

Then run `pod install --repo-update`. Keep `Podfile.lock` and commit the updated one. If CI caches
`Pods/` or DerivedData, tell the user to clear that cache once. Details:
`https://www.digia.tech/docs/developer/reference/ios-spec-repo/`.

Set the deployment target to at least the **Build target** in
[shared.md](shared.md#version-floors), and tell the user if it is below **iOS campaigns show on**.

## Initialize and register

In the app's launch code (`App.init` with SwiftUI, or `application(_:didFinishLaunchingWithOptions:)`):
start the CEP SDK, register the plugin, then initialize, in the order in
[shared.md](shared.md#call-order).

```swift
import CleverTapSDK
import DigiaEngage
import DigiaEngageCleverTap

DigiaCleverTapPlugin.prepareCleverTapCustomTemplates() // CleverTap only
CleverTap.autoIntegrate()                              // CleverTap only
Digia.register(DigiaCleverTapPlugin()) // not for digia
Task { try? await Digia.initialize(DigiaConfig(apiKey: "digia_xxx")) }
```

`initialize` returns as [shared.md](shared.md#held-before-ready) says. The `Task` above does not
block launch: the app starts at once and campaigns load in the background. The `Task` starts
`initialize` on a later turn of the main actor, so a `trackEvent` or `setUserAttributes` in the
same synchronous launch code right after it is ignored. `setUserId` is kept until then. To show campaigns
before the first screen instead, `try await Digia.initialize(...)` before you show it. Startup can
then take up to 2 seconds longer.

Optional `DigiaConfig` fields, in the order Swift requires after `apiKey`: `logLevel`,
`fontFamily`, `themeMode` (`.auto`, `.light` or `.dark`) and `actionHandlers` (handle deep links,
web links and Custom KV commands yourself). For example
`DigiaConfig(apiKey: "digia_xxx", logLevel: .verbose, themeMode: .dark)`.

| CEP | Import | Register call |
|---|---|---|
| clevertap | `DigiaEngageCleverTap` | `Digia.register(DigiaCleverTapPlugin())` |
| moengage | `DigiaMoEngage` | `Digia.register(MoEngagePlugin())` |
| webengage | `DigiaEngageWebEngage` | `Digia.register(DigiaWebEngagePlugin())` |

With `digia`, import only `DigiaEngage`.

## CEP native steps

- CleverTap: call `DigiaCleverTapPlugin.prepareCleverTapCustomTemplates()` before
  `CleverTap.autoIntegrate()`, and both before `register`. The first call registers the Digia
  template, which CleverTap accepts only before it starts. Add `CleverTapAccountID` and
  `CleverTapToken` to `Info.plist`. Ask the user for them. If they skip, write `YOUR_CLEVERTAP_ACCOUNT_ID` and
  `YOUR_CLEVERTAP_TOKEN`. If the account has a region (for example `in1`), also add
  `CleverTapRegion`. The plugin supports the CleverTap iOS SDK 7.5.1 or later, below 8.0.0: if
  the app pins another, tell the user.
- MoEngage: start MoEngage with `MoEngage.sharedInstance.initializeDefaultInstance(...)` as its
  docs say, before `register`. The plugin supports the MoEngage iOS SDK 9.18.0 or later, below
  11.0.0 (Swift package 9.23.0 or later). With CocoaPods it uses `MoEngage-iOS-SDK`. If the app
  pins another version, tell the user.
- WebEngage: in `application(_:didFinishLaunchingWithOptions:)`, pass the plugin's delegate to
  WebEngage. Without it, WebEngage renders Digia campaigns itself. SwiftUI apps need an
  `AppDelegate` through `@UIApplicationDelegateAdaptor`. Register before the WebEngage start (for
  example in SwiftUI `App.init`) or right after it, in the same method: an in-app that arrives
  before `register` is dropped.

  ```swift
  import WebEngage
  import DigiaEngage
  import DigiaEngageWebEngage

  WebEngage.sharedInstance().application(
      application,
      didFinishLaunchingWithOptions: launchOptions,
      notificationDelegate: DigiaWebEngagePlugin.notificationDelegate
  )
  Digia.register(DigiaWebEngagePlugin())
  ```

  The Swift package brings `webengage-ios-sdk` 2.x itself: add no other
  WebEngage. The pod needs `WebEngage` 7.0.4 or later, below 7.2.0. If the app pins another
  WebEngage, tell the user and follow the docs' dependency-conflicts page, with their consent.

## Host

SwiftUI: wrap the root view once.

```swift
WindowGroup { DigiaHost { ContentView() } }
```

UIKit needs the **Views host** floor. Where the window is created
(`SceneDelegate.scene(_:willConnectTo:options:)`, or `application(_:didFinishLaunchingWithOptions:)`
without scenes), call `attach` after `makeKeyAndVisible()`. The root must be a plain
`UIViewController`:

```swift
window.rootViewController = HomeViewController()
window.makeKeyAndVisible()
// Digia Engage: shows campaigns above every screen.
Digia.attach(to: window)
```

If the root is a `UINavigationController`, `UITabBarController`, `UISplitViewController` or
`UIPageViewController`, `attach` draws nothing there. Make the SDK's container the root instead,
with no `attach`:

```swift
// Digia Engage: shows campaigns above every screen, tab and split column.
window.rootViewController = DigiaHostViewController(content: navigationController)
window.makeKeyAndVisible()
```

It passes the status bar, home indicator and orientation choices through to `content`. If the app
cannot use it, add a plain container controller that holds it
as a child (add the child's view full size, and return the child from `childForStatusBarStyle`,
`childForStatusBarHidden` and `childForHomeIndicatorAutoHidden`), make the container the root, then
call `attach`, as the docs' UIKit example shows. With either container,
`window.rootViewController` returns the container, not the app's controller: search the app for code that reads `rootViewController` and casts it (for example
`as? UINavigationController`), and change it to go through the container, or tell the user. Never
call `attach` in a React Native or Flutter app.

## Screen tracking

SwiftUI: call `Digia.setCurrentScreen(name: "home")` in `.onAppear` of each screen's root view,
never of a `List` row. Report a tab switch yourself. UIKit: call `digiaScreen("home")` in
`viewDidAppear`.

UIKit with a navigation controller can use the SDK's observer instead. It reports a screen's
`restorationIdentifier`, else its `title`, and nothing for a screen with neither. Keep it in a
property: `delegate` is weak. It does not see tab switches.

```swift
let screenObserver = DigiaNavigationScreenObserver() // a stored property
navigationController.delegate = screenObserver
```

## Anchors and slots

Anchors: wrap each item of the app's custom bottom tab bar. Wrap the whole button, so the selected
and normal states share one anchor. If the button switches between two separate views, wrap each
with the same key:

```swift
DigiaAnchor(anchorKey: "nav_home") {
    TabButton(icon: selected == .home ? "house.fill" : "house", title: "Home")
}
```

A system `TabView` or `UITabBar` draws its items in UIKit, so they cannot be wrapped. UIKit: put
the target view inside a `DigiaAnchorView` with `anchorKey`, as its first subview.

Slots, SwiftUI:

```swift
ScrollView {
    VStack(alignment: .leading) {
        // Digia Engage: shows inline campaigns here. Takes no space when none is live.
        DigiaSlot("about_top")
        Text(aboutText)
    }
}
```

UIKit: add a `DigiaSlotView` with `placementKey` at the top of the screen's content, for example as
the first arranged subview of a stack view. Its height comes from the content.

## Identity

```swift
Digia.setUserId(user.id)        // login
Digia.clearUserId()             // logout
Digia.clearAllInlineContent()   // logout, with a CEP
```

### User hash

```swift
Digia.setUserId(user.id, userHash: userHash)
```

## More options

```swift
Digia.setCampaignsSuppressed(true)   // the app's popup opens
Digia.setCampaignsSuppressed(false)  // …and closes
```

## Digia-managed campaigns

The screen view comes from **Screen tracking**.

### Events

A typical wrapper is an `AnalyticsService.log` around `Analytics.logEvent`. Direct calls: Firebase
`Analytics.logEvent`, Mixpanel `track` or Amplitude `track`.

```swift
func log(_ name: String, parameters: [String: Any] = [:]) {
    Analytics.logEvent(name, parameters: parameters)
    // Digia Engage: lets Digia-managed campaigns trigger on this event.
    Digia.trackEvent(name: name, properties: parameters)
}
```

Properties: `["value": 650, "currency": "INR"]`.

### User attributes

User properties in analytics: for example `Analytics.setUserProperty(value, forName: name)`.

```swift
Digia.setUserId(user.id)
// Digia Engage: campaign conditions can compare these attributes.
Digia.setUserAttributes([
    "name": user.name,
    "email": user.email,
    "city": user.city,
    "signup_date": ISO8601DateFormatter().string(from: user.createdAt),
])
```

Values are `String`, number, `Bool` or `[String]`. Inside an `async` function, write
`await Digia.setUserAttributes(...)`: Swift picks the `async` form there.

## Gamification

Rewards entry:

```swift
Digia.openRewards()
```

Call it on the main actor. It opens over the top-most view controller.

Reward links: `actionHandlers` in `DigiaConfig`. The rewards link reaches the SDK through the
**Debug deeplink** code below: `handleDeepLink` also opens the rewards page.

## Launch splash

[shared.md](shared.md#launch-splash) holds the behaviour. No code is needed: the SDK installs its
hook as the app loads and shows the splash when the first scene connects. The **Launch splash**
floor applies, and the splash shows on iOS 17 or later.

If the app shows its own launch overlay while it loads (a view or window over the root), hand over
where it hides it now:

```swift
// Digia Engage: hands the app's launch overlay over to Digia's launch splash when one shows.
let loading = Digia.splash.beginAppLoading(maxWait: 5)
if loading.isSplashShowing { hideLaunchOverlay() }
await loadMyStartupData() // the app's existing start-up work
loading.finish()
hideLaunchOverlay()
```

`maxWait` is in seconds (default and most 10). `DigiaSplash` and `AppLoading` are `@MainActor`.

## Debug deeplink

Add a `CFBundleURLTypes` entry with `digia-engage` in `CFBundleURLSchemes` to `Info.plist`. Route
the link to the SDK:

```swift
.onOpenURL { url in
    if Digia.handleDeepLink(url, from: topViewController) { return }
    // the app's own routing
}
```

`handleDeepLink` opens the debug settings or the rewards page and returns `true`, or returns
`false` for any other link. Get `topViewController` with the app's own helper. UIKit: call it in
`scene(_:openURLContexts:)`, and on a cold start in `scene(_:willConnectTo:options:)` with the URL
from `connectionOptions.urlContexts`.

## Build

`xcodebuild -scheme <App> -sdk iphonesimulator -configuration Debug build` (add
`-workspace *.xcworkspace` with CocoaPods).

## Check

Floors are the rows in [shared.md](shared.md#version-floors). Below a floor: see **Below the
floor** there.

| ID | Rule | Severity | CEP | Detect | Fix |
|---|---|---|---|---|---|
| IO-01 | Core and CEP plugin added | fail | all | in `Package.swift`, `project.pbxproj` or `Podfile`: the `DigiaEngage` core at the **Core** floor (the **Views host** floor for UIKit), and the CEP plugin package or pod unless the CEP is `digia` | Missing: add **Dependencies**. Below the floor: raise it with consent. |
| IO-02 | Initialized at launch | fail | all | `Digia.initialize(` in the app launch code | Add **Initialize and register**. |
| IO-03 | Real API key | fail | all | `apiKey:` value is not `digia_xxx` | Put the key from the Digia dashboard. |
| IO-04 | One plugin registered, after the CEP SDK start | fail | clevertap, moengage, webengage | exactly one `Digia.register(`, after the CEP start call, either side of `Digia.initialize(` | Add the call from **Initialize and register**. |
| IO-05 | Host present | fail | all | exactly one of: `DigiaHost` (SwiftUI), or `Digia.attach(to:`, `DigiaHostViewController` or `DigiaHostView` (UIKit), with a plain root view controller for `attach(to:` | Add **Host**. |
| IO-06 | Screen tracking | fail | all | `Digia.setCurrentScreen(` or `digiaScreen(`, or a `DigiaNavigationScreenObserver` kept in a stored property and set as a navigation controller's `delegate` | Add **Screen tracking**. |
| IO-07 | Identity | warn | all | `Digia.setUserId(` and `Digia.clearUserId(` | Add **Identity**. |
| IO-08 | Deployment target | fail | all | `IPHONEOS_DEPLOYMENT_TARGET` at the **Build target** floor or above; below **iOS campaigns show on**: `warn` | Raise it to at least the **Build target**, and tell the user that devices below **iOS campaigns show on** show no campaigns. |
| IO-09 | CleverTap native setup | fail | clevertap | `DigiaCleverTapPlugin.prepareCleverTapCustomTemplates()` before `CleverTap.autoIntegrate()`, both before `Digia.register(`; `CleverTapAccountID` in `Info.plist` | Add the **CleverTap** step. |
| IO-11 | Debug deeplink | warn | all | `digia-engage` in `CFBundleURLSchemes`, and `Digia.handleDeepLink(` or `Digia.presentDebugSettings(` | Add **Debug deeplink**. |
| IO-12 | No stray plugin | fail | digia | no `Digia.register(` | Remove the call, or ask the user which CEP to use. |
| IO-13 | App events sent | fail | digia, dmc | `Digia.trackEvent(` in the analytics wrapper or next to each analytics event call; with no analytics, at least one | Add **Events**. |
| IO-14 | User attributes sent | warn | all | `Digia.setUserAttributes(` | Add **User attributes**. |
| IO-15 | Selected tab anchored | warn | all | each custom tab button wrapped in `DigiaAnchor` keeps one anchor key for its selected and normal states | Wrap the button as **Anchors and slots** says. |
| IO-16 | Digia spec repo | fail | all | with a `Podfile`: `digia-podspecs.git` and `cdn.cocoapods.org` `source` lines at its top | Add the lines from **Dependencies** and run `pod install --repo-update`. |
| IO-17 | WebEngage delegate passed | fail | webengage | `notificationDelegate: DigiaWebEngagePlugin.notificationDelegate` in the WebEngage `didFinishLaunchingWithOptions` call | Add the **WebEngage** step. |
| IO-18 | WebEngage plugin registered early | warn | webengage | `Digia.register(DigiaWebEngagePlugin())` runs before the WebEngage start, or right after it in the same launch method | Move the call as the **WebEngage** step says. |
| IO-19 | User hash passed | fail | gamification | `Digia.setUserId(` with `userHash:` | Add **User hash**. If the server does not send a hash yet, tell the user. |
| IO-20 | Rewards entry | warn | gamification | `Digia.openRewards(` | Add the rewards entry from **Gamification**. |
| IO-21 | Core has gamification | fail | gamification | the `DigiaEngage` core at the **Gamification** floor | Raise it with consent. |
| IO-22 | CEP inline content cleared on logout | warn | clevertap, moengage, webengage | `Digia.clearAllInlineContent(` next to `Digia.clearUserId(` | Add it as **Identity** says. |
