# Changelog

## 1.8.3

React Native:

- The WebEngage iOS delegate step now covers an Objective-C `AppDelegate.mm`, through a small Swift
  helper. RN-29 accepts the helper.

## 1.8.2

React Native:

- Fix: the skill said WebEngage needs no `AppDelegate` change. iOS must pass
  `DigiaWebEngagePlugin.notificationDelegate` to WebEngage, or Digia campaigns show as a grey,
  empty screen. New rule RN-29.

## 1.8.1

Fixes from an audit of the React Native, Android and iOS references against the docs and the
latest SDKs (React Native 3.7.1, Android 3.7.0, iOS 4.7.1, and the CEP plugins).

Every stack:

- Fix: logout clears only Digia-managed inline content. With a CEP, the skill now adds
  `Digia.clearAllInlineContent()` next to `clearUserId`. New rules RN-27, AN-22, IO-22, FL-28.
- User attributes are for every setup, also with only a CEP: campaigns use them in conditions and
  text. RN-19, AN-14, IO-14 and FL-17 now apply to `all`. Events stay `digia` and `dmc` only.
- Screen tracking: with CleverTap or WebEngage the plugin passes each screen to the CEP, so the
  app's own call for the same screen counts twice. Tell the user; remove it only with consent.
  MoEngage only gets the in-app context: keep the app's MoEngage screen call.

React Native:

- Fix: the MoEngage start used `MoEInitializer`, which ships in `react-native-moengage`, a package
  the skill does not add. Without it, the skill now uses the MoEngage native SDK. RN-11 accepts
  any MoEngage start, including `react-native-expo-moengage`.
- Fix: RN-10 failed apps whose `MainApplication` extends `CleverTapApplication`.
- Fix: Expo steps and RN-21 read `app.config.ts` / `app.config.js` too, and accept a local
  spec-repo plugin.
- CleverTap: the Swift helper for an Objective-C `AppDelegate.mm`; supported CleverTap SDK ranges;
  remove an old `digia.json` or init class on upgrade from 2.x. Plugin arguments are ignored, not
  breaking.
- MoEngage supported ranges, the WebEngage Android 5.1.x pin, the `themeMode`, `fontFamily` (with
  native font setup) and `linking` config fields, and calling `RCTLinkingManager` first when
  another SDK handles links.
- New RN-28: `react-native-svg` in the app's `package.json`.

Android:

- Fix: AN-02 failed the `suspend` `initialize` in the launcher Activity, which the skill offers.
- Fix: `minSdk` is raised to 24 only when lower; a higher value stays.
- CleverTap (7.3.1 to below 9.0.0) and MoEngage BOM (2.0.0 to below 2.4.0) ranges, with new rules
  AN-23 and AN-24. MoEngage starts with a `DataCenter`. `themeMode` takes `DigiaThemeMode`.
- The WebEngage `strictly` pin, `xmlns:app` for Views anchors and slots, and pager screens.

iOS:

- Fix: CocoaPods or SPM follows how the app brings its CEP SDK, for every CEP, so the CEP SDK is
  not linked twice.
- Fix: `await Digia.setUserAttributes(...)` inside an `async` function.
- Fix: IO-06 accepts `DigiaNavigationScreenObserver`; IO-18 accepts registering before the
  WebEngage start; IO-08 fails below the **Build target**; IO-11 accepts `presentDebugSettings`.
- `DigiaConfig` fields in the order Swift requires. `DigiaHostViewController(content:)` for a
  navigation or tab root. The deep-link pattern without the debug-only guard, which also opens
  rewards, and the cold-start URL in `scene(_:willConnectTo:options:)`. CleverTap and MoEngage
  ranges. `trackEvent` in the same synchronous block as the `initialize` `Task` is ignored.
- **Toolchain**: Xcode 16 (Swift tools 6.0).

## 1.8.0

The launch splash, and the Flutter start-up order it needs.

- Flutter **Initialize and register** now calls `await Digia.prepareSplash()` before `runApp`, then
  starts `Digia.initialize` (not awaited) and registers the plugin after `runApp`. This matches the
  integration docs. Awaiting `initialize` before `runApp` could hold the first frame for up to
  2 seconds.
- Fix: FL-03 failed an app that starts `initialize` after `runApp`, which is now the documented
  order. It now only checks that `initialize` and `register` run in `main`.
- Flutter installs `digia_engage:^2.5.2`, and sets Android `minSdk` 24, which the plugin needs
  from 2.5.1.
- New **Launch splash** section in `shared.md` and each stack reference: no code on Android, iOS
  and React Native; the first Android Activity must be a `ComponentActivity`; an app that keeps its
  own splash up (`flutter_native_splash`, `expo-splash-screen`, `react-native-bootsplash`,
  `react-native-splash-screen`, the AndroidX `SplashScreen` API, an iOS launch overlay) hands over
  with `Digia.splash.beginAppLoading` and `isSplashShowing`.
- New floors: **Launch splash** (React Native 3.7.1, Android 3.7.0, iOS 4.7.1, Flutter 2.5.1; iOS 4.7.0 gets
  App Store uploads flagged) and
  **iOS launch splash shows on** (iOS 17; Flutter iOS 15).
- New rules: FL-23 to FL-27 (`prepareSplash`, no awaited `initialize` before `runApp`, `setPrefix`
  before `prepareSplash`, `flutter_native_splash` handover, Android `minSdk`), RN-25 and RN-26,
  AN-20 and AN-21.
- New next step: the splash shows from the second cold start, and a launch screen with only the
  splash background colour makes the start smooth.

## 1.7.2

One place for version floors and shared behaviour, and two fixes.

- Fix: the iOS install snippets pinned `from: "4.4.0"` and `~> 4.4`, below the 4.5.0 floor a UIKit
  app needs, so following them failed IO-01. They now take the latest tag.
- Fix: the README no longer asks you to commit or stash first, which contradicted step 1.
  Uncommitted changes are fine.
- **Version floors** in `shared.md` is now the only table of Digia Engage floors, one column per
  stack, with **Reading a floor** and **Below the floor** moved there from step 6. Check rules and
  prose name a row (**Core**, **Views host**, **Gamification**, **Toolchain**, **Build target**,
  **iOS campaigns show on**, **Games and rewards page show on**); only install code holds a number.
- The behaviour shared by every stack (docs, call order, screen names, anchor and slot keys,
  identity, user hash, suppression, Digia-managed events and attributes, gamification) now lives
  once in `shared.md`, under the same heading as the stack section. Stack references hold the code
  and stack-specific exceptions.
- **User hash** reads the same on every stack. React Native and Flutter now also say that only the
  server computes it, and to keep the call without it when the server sends none yet.
- Flutter **Dependencies** is one `flutter pub add` command plus the CEP packages per CEP.

## 1.7.1

Check rules read the code, not the text, from a test run on a real Flutter app.

- Step 6 says how to read **Detect**: a call inside a function the named place calls counts, with
  the chain as evidence; a function passed as a value (`onTap: Digia.openRewards`) counts; a match
  in a comment, string, log, test, or a debug-only screen does not.
- **Versions** in step 6: "N or later" means the lowest version the declared constraint allows, not
  the lock file. `^2.0.1` fails a 2.4.1 floor even when the lock has 2.4.1. A Digia Engage package
  below its floor is raised only with the user's consent; no other package changes. AN-01, IO-01,
  RN-01, FL-01 and the gamification core rules point there, which ends the conflict with step 5.
- FL-03 accepts `initialize` and `register` in a function `main` calls before `runApp`.
- New FL-22: the installed Flutter 3.29 and Dart 3.6, from `flutter --version`. An app `sdk:` lower
  bound below 3.6 is fine.
- After fixing failed rules, step 6 runs the static check again before checking.
- Gamification **No** on an app that already has gamification code leaves that code unchanged and
  says so in the summary.

## 1.7.0

Gamification on all four stacks, a working-tree check that no longer blocks, and a summary of
changes at the end of every run.

- Step 1 no longer stops on uncommitted changes. It records `git status` as the starting state and
  carries on, so a skill copied into the app's own repo no longer blocks the run. Files that were
  already changed are left alone; one the integration must touch is listed in the summary.
- Step 2 asks whether the user wants gamification, Yes or No, default No. It does not ask whether
  gamification is turned on: that is an account setting in the Digia Engage Dashboard, and the same
  API key works either way. An app that already calls `Digia.openRewards` is marked Yes.
- New step 7 reports what the skill did, on the Check path too: a **Changes** table (File, Change,
  Why), files that already had changes, anchors and slots, events and attributes, gamification,
  dependency overrides, the static check, Check counts, the API key and the next steps.
- Each stack reference gets a **Gamification** section: Identity and the user hash become required,
  and a "My rewards" entry calls `Digia.openRewards`. The floating entry and the teaser need no
  code. Opening the rewards page from a `<scheme>://_digia/rewards` link through
  `Digia.handleDeepLink` is added only when the user asks; React Native handles it by itself.
- New Check rules marked `gamification`: AN-17 to AN-19, IO-19 to IO-21, RN-22 to RN-24, FL-19 to
  FL-21. They cover the user hash, the rewards entry and the core version.
- Gamification floors: `tech.digia:engage` 3.6.0, `DigiaEngage` 4.6.0, `@digia-engage/core` 3.6.0,
  `digia_engage` 2.4.1 (2.4.0 has games, but the dashboard counts Flutter game events only from
  2.4.1). Games and the rewards page need Android 8.0 (API 26) and iOS 17.
- `shared.md` gets the gamification facts with links to the docs: user verification
  (`<setup>/identify-users#verify-your-users`), webhooks, the reward-used callback, reward links,
  and the blocked link schemes (`javascript`, `vbscript`, `data`, `blob`, `file`, `content`,
  `about`, `intent`, the same on every stack).
- Version floors: React Native is 3.5.0, the first release with `trackEvent`, `setUserAttributes`
  and `userHash` (there is no 3.4.0). AN-01 asks for 3.5.0 with `Digia.attach`, IO-01 for 4.5.0
  with UIKit, and IO-05 accepts `DigiaHostViewController` and `DigiaHostView`. New integrations use
  the latest release.
- Flutter: `flutter pub add digia_engage:^2.4.1`, with the new dependency majors (`webview_flutter`,
  `http`, `flutter_cache_manager`). Flutter shows campaigns from iOS 15; only games need iOS 17.
- Expo: `npx expo prebuild --platform ios`, without `--clean`, which wipes hand edits in `ios/`.
- Android WebEngage 5.2.0 or later: the plugin needs 5.1.x. With consent, the skill sets the
  latest 5.1.x in the Gradle file or version catalog, never a `resolutionStrategy`.
- The user hash setting is named **Project settings → User verification**, as in the dashboard.

## 1.6.0

- Android Views apps: the host is `Digia.attach(this)` in `Application.onCreate` (`tech.digia:engage` 3.5.0 or
  later), replacing a `DigiaHostView` per layout. Compose apps keep `DigiaHost`. AN-05 accepts
  either. Never added to React Native or Flutter apps.
- iOS UIKit apps: the host is `Digia.attach(to:)` with a plain root view controller; a navigation,
  tab bar, split or page controller root is wrapped in a plain container first (`DigiaEngage` 4.5.0 or later). The skill
  flags code that casts `window.rootViewController`. Slots use `DigiaSlotView`. IO-05 accepts
  either host.

## 1.5.0

Every stack follows the Digia Engage docs at `digia.tech/docs/developer`. Where the docs and the
SDK code disagree, the skill follows the code.

- Three setups, asked every time, even when the app already calls `Digia.initialize`:
  Digia-managed campaigns (`digia`), Digia with the CEP found, and Digia with the CEP and
  Digia-managed campaigns (`dmc`). Each reference links the docs page for the setup: `digia-cep`
  for `digia`, the CEP page for a CEP, and the CEP page plus `digia-cep` events and attributes for
  `dmc`.
- Digia-managed campaigns on Android (`tech.digia:engage`), iOS (`DigiaEngage`) and React Native
  (`@digia-engage/core`): `initialize` only, no plugin. Add `Digia.trackEvent` in the analytics
  wrapper, next to each analytics event call, or at key actions, and `Digia.setUserAttributes` from
  the analytics user properties or the user model. `dmc` adds them too.
- Call order: start the CEP, register the plugin, then initialize. `register` works on either side
  of `initialize` on every stack; register early, right after the CEP start, so the plugin sees the
  first CEP trigger. Flutter starts `Digia.initialize`, registers the plugin on the next line, then
  awaits it. Waiting is optional on every stack. CEP triggers that arrive before Digia is ready are
  held, not dropped.
- Minimum versions: React Native core 3.4.0 (React Native 0.83+, React 19.2+), Android 3.4.1, iOS
  `DigiaEngage` 4.4.0, Flutter `digia_engage` 2.3.0.
- CleverTap: Android, iOS and React Native call
  `DigiaCleverTapPlugin.prepareCleverTapCustomTemplates()` natively, before CleverTap starts. React
  Native makes the call in `MainApplication` and `AppDelegate`, because JavaScript runs too late.
  Flutter registers `DigiaTemplate` itself. Sync the template once per CleverTap project from a test
  profile on a debug build. The minimums are Android minSdk 24 and iOS 15.0 for every CEP. Flutter
  iOS adds `CleverTapPlugin.sharedInstance()?.applicationDidLaunch`.
- iOS: add the `DigiaEngage` core and the CEP plugin package (`digia_engage_clevertap_iOS`,
  `digia_moengage_iOS`, `de_ios_webengage`). Digia pods come from the Digia spec repo.
- WebEngage on every stack. Native Android adds `tech.digia:engage-webengage` and
  `Digia.register(WebEngagePlugin())`; it brings WebEngage `android-sdk` 5.1.x and rejects 5.2.0+.
  Native iOS adds `DigiaEngageWebEngage`, passes `DigiaWebEngagePlugin.notificationDelegate` to the
  WebEngage start, and registers right after it. Flutter iOS keeps `DigiaDelegateProxy` as the
  WebEngage notification delegate, as the plugin's code requires.
- React Native plugins are thin native shells and take no arguments: `new DigiaCleverTapPlugin()`,
  `new DigiaMoEngagePlugin()`. `createCleverTapClient` is gone. `clevertap-react-native`,
  `react-native-moengage` and `react-native-webengage` are optional; `react-native-moengage`, when
  present, must be 12.6.x to 12.9.x. `@react-native-async-storage/async-storage` is no longer
  installed. WebEngage iOS drops `WEDigiaSuppressProxy` and, on React Native 0.75+ with
  `react-native-webengage`, adds `ENV['WEBENGAGE_DISABLE_SPM'] = 'true'` to the Podfile. The core
  handles the debug deeplink in JavaScript itself.
- React Native: version pins, the Xcode `post_install` block, SDWebImage and the MoEngage BOM are
  gone. Dependency conflicts follow the docs' dependency-conflicts page, with the user's consent.
  `enableManagedCampaigns` is gone.
- New: optional `userHash` on `setUserId` (React Native: `setUserId(id, { userHash })`), a **More
  options** section with `setCampaignsSuppressed`, and React Native `environment`, `logLevel` and
  `actionHandlers`. The next steps cover the Dashboard setting, the CleverTap `DigiaTemplate` sync
  and the app version condition.
- Identity: `setUserId` after every login and on app start with a logged-in user.
  `clearAllInlineContent` is no longer called on logout.
- Anchors: the selected tab icon shares the key of its normal icon (Compose, `tabBarIcon`, custom
  SwiftUI tab buttons). System tab bars that cannot be wrapped: propose anchors on main buttons.
- Slots: add one at the top of the home screen and each static content screen without asking.
  Ask before adding one in a list, grid or form.
- Check: new AN-12..15, IO-12..16 and RN-18..21. Events and attributes rules apply to `digia` and
  `dmc`. AN-04, IO-04, RN-03 and FL-03 accept `register` on either side of `initialize`. RN-03
  finds a call to `Digia.register(` with a plugin instance in any form. New AN-16 (WebEngage SDK
  range), IO-17 (WebEngage delegate) and IO-18 (WebEngage plugin registered early). AN-01, IO-01,
  RN-01 and FL-01 check the minimum versions. AN-08, IO-09 and RN-10 check the prepare call. RN-02 checks the
  plugin package and the `react-native-moengage` range. RN-11 checks the native MoEngage start.
  RN-12 checks the WebEngage Podfile flag. AN-10 accepts the `suspend` form. IO-08 states the build
  minimums. FL-11 checks `DigiaDelegateProxy`. RN-14, RN-16 and RN-17 are removed.
- New `references/shared.md` holds the version floors, call order, what is held before Digia is
  ready and the debug log lines. The stack references link to it instead of repeating them.

## 1.4.0

Flutter only. React Native, Android and iOS are unchanged.

- Always ask: Digia-managed campaigns, or Digia with the CEP found (CleverTap, MoEngage or
  WebEngage when none is found), even when the app already calls `Digia.initialize`.
- Digia-managed campaigns: add `Digia.trackEvent` in the analytics wrapper or next to each
  analytics event call, with the same names and properties, or at key actions when the app has no
  analytics. Add `Digia.setUserAttributes` from the analytics user properties or the user model.
  Not added with a CEP.
- `digia_engage` ^2.3.0. The `trackEvent` example no longer uses `value` and `currency`, which
  2.3.0 removed.
- Anchors: wrap `activeIcon` or `selectedIcon` with the same key as `icon`.
- Slots: add one at the top of the home screen and each static content screen without asking.
  Ask before adding one in a list, grid or form.
- No docs link for Digia-managed campaigns until the Flutter page exists.
- Check: FL-16 (events sent) is now a fail. New FL-17 (user attributes sent) and FL-18 (selected
  tab anchored).

## 1.3.1

- React Native and Flutter with no CleverTap, MoEngage or WebEngage: use Digia's own campaigns
  and do not ask. Other CEPs count as none found.

## 1.3.0

- Ask at the start, in one prompt: Digia with the CEP found, or Digia with its own campaigns
  (trigger + data), on React Native and Flutter; and the Digia API key, which the user can skip.
- API key placeholder is now `digia_xxx`.
- The summary lists each dependency override (app's version, Digia's version, why) and each static
  check error with its cause and fix.
- Do not stop for untracked agent skill folders such as `.agents/`, which installing the skill
  can create.
- README: install for Cursor with no files in the app's repository.

## 1.2.1

- Flutter CleverTap: `digia_engage_clevertap` 2.0.0 is on pub.dev. Flutter × CleverTap is supported.

## 1.2.0

- Flutter: add Digia-managed campaigns (`digia`) with `digia_engage` 2.2.0: no plugin,
  `Digia.trackEvent` and `Digia.setUserAttributes`. New checks FL-15 and FL-16.
- Flutter: require `digia_engage` 2.2.0.
- Do not build the app after the integration. Ask the user if they want help to build.
- Add anchors to the bottom navigation by default. Propose slots on screens with static content.
- Show the commands that open SDK Debug Settings on Android and iOS.
- Flutter: use `DigiaNavigatorObserver` alone. Pass a `navigatorKey` to `DigiaHost` only when the
  app already has one.
- Do not change the version of a package that the app already has. Flutter: add
  `dependency_overrides` and list each one in the summary.
- Add a short comment at each change in the app's code that says why.
- Run the static check, and tell the user each problem that the changes cause.

## 1.1.1

- CleverTap: add the account region. Flutter iOS needs only `CleverTap.autoIntegrate()`; the
  plugin registers the Digia template.
- React Native: pin `clevertap-react-native` 4.3.1 and `react-native-moengage` 12.5. Install
  `react-native-svg` and `@react-native-async-storage/async-storage`. Get the `DigiaEngage` pod
  from trunk. Add the Xcode 27 deployment target fix. Add `SDWebImage` with modular headers for
  CleverTap.
- React Native WebEngage: pin `react-native-webengage` 1.6.2 or a later 1.x.
- Flutter CleverTap: stop if `digia_engage_clevertap` 2.0.0 is not found. Do not fall back to 1.x.
- React Native MoEngage: add the native start steps, `plugin-base-bom` and Glide.
- React Native: use `environment: 'sandbox'` for a sandbox key. Track screens without a
  navigation library. Add `-destination` to the iOS build command.

## 1.1.0

- Flutter: pin the versions (`digia_engage` 2.1.0, the CEP plugins and their CEP SDKs), and
  upgrade `dio` after install.
- Flutter CleverTap: use `digia_engage_clevertap` 2.0.0.
- Android: use the callback form of `initialize`, and call `prepareCleverTapCustomTemplates()`
  for CleverTap. The debug deeplink needs no app step.
- iOS: the CEP plugins are public. Add CocoaPods. Builds from iOS 15.0; campaigns show from 17.0.
- MoEngage (Flutter and Android): add Glide. Without it, MoEngage stops the app on an image
  in-app campaign.
- Next steps: a CEP campaign needs its trigger event and the API key of its Digia project.
- Install with `npx skills`, Cursor, GitHub Copilot CLI and Gemini CLI.

## 1.0.0

- Add `setup-digia-engage`. It adds the Digia Engage SDK to a React Native, Flutter, Android or
  iOS app, or it checks an existing integration and reports each issue with its fix.
