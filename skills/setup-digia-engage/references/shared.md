# Shared

The behaviour and the version floors that hold on every stack. A stack reference section with the
same heading gives that stack's code and its exceptions.

## Docs

`https://www.digia.tech/docs/developer/<setup>`, with `<setup>` `digia-cep` for `digia`, else
`clevertap`, `moengage` or `webengage`. For `dmc`, follow the CEP's page, then the events and
user attributes from `digia-cep`.

## Version floors

<!-- The one place for Digia Engage version floors. Rules and prose name a row; only install code holds a number. -->

| Floor | React Native | Android | iOS | Flutter |
|---|---|---|---|---|
| **Core** | `@digia-engage/core` 3.5.0 | `tech.digia:engage` 3.4.1 | `DigiaEngage` 4.4.0 | `digia_engage` 2.3.0 |
| **Views host**: Android `Digia.attach`; iOS `Digia.attach(to:)`, `DigiaSlotView`, `DigiaAnchorView` | n/a | 3.5.0 | 4.5.0 | n/a |
| **Gamification** | 3.6.0 | 3.6.0 | 4.6.0 | 2.4.1 |
| **Launch splash** | 3.7.1 | 3.7.0 | 4.7.1 | 2.5.1 |
| **Toolchain** | React Native 0.83, React 19.2 | | Xcode 16 (Swift tools 6.0) | Flutter 3.29, Dart 3.6 |
| **Build target** | iOS pods 15.0 | `minSdk` 24 | iOS 15.0 | iOS 15.0, `minSdk` 24 |
| **iOS campaigns show on** | iOS 17 | n/a | iOS 17 | iOS 15 |
| **iOS launch splash shows on** | iOS 17 | n/a | iOS 17 | iOS 15 |
| **Games and rewards page show on** | Android 8.0 (API 26), iOS 17 | Android 8.0 (API 26) | iOS 17 | Android 8.0 (API 26), iOS 17 |

Why each floor:

- **Core**: older cores lack `trackEvent`, `setUserAttributes` and `userHash`, so they run no
  Digia-managed campaigns. React Native has no 3.4.0; it goes from 3.3.2 to 3.5.0. Android 3.4.0
  and earlier lack the `@Composable` annotations in the published artifact, so a Compose app
  crashes at launch with `NoSuchMethodError` on `DigiaHost`.
- **Views host**: a native Android app built with Views (no `DigiaHost` in Compose) and a UIKit
  iOS app need it.
- **Gamification**: Flutter 2.4.0 has gamification, but the dashboard counts Flutter game events
  only from 2.4.1. React Native 3.6.0 brings the Android SDK 3.6.x and the iOS SDK 4.6.x itself.
- **Launch splash**: the first good release with the launch splash. iOS 4.7.0 (and React Native
  3.7.0, which allows it) reads the system boot time, so App Store uploads are flagged; 4.7.1 and
  React Native 3.7.1 fix it. Flutter 2.5.0 had it but was retracted from pub.dev; 2.5.1 replaces it. From 2.5.1 the Flutter plugin also needs Android
  `minSdk` 24, which is why the Flutter **Build target** lists it.
- **iOS campaigns show on**: the app builds from the **Build target**, and shows campaigns from
  this row. If the deployment target is below it, tell the user.
- **iOS launch splash shows on**: below it, no splash shows and every `Digia.splash` call is a
  safe no-op. Flutter draws the splash in Dart, so it follows **iOS campaigns show on**.
- **Games and rewards page show on**: below it, games and `openRewards` do nothing. The build
  target stays as it is.

For a new integration, install the latest release, found as **Dependencies** in the stack
reference says.

**Reading a floor.** The floor is met by the version the app declares, not by the lock file: the
lowest version its constraint allows is at the floor or later. `^2.4.1`, `>=2.4.1`, `2.4.1`,
`from: "4.6.0"` and `~> 4.6` meet 2.4.1 or 4.6.0. `^2.0.1` does not, even when the lock file has
2.4.1, because the declared range still allows a version without the feature. Follow a version
variable or catalog entry to its value.

**Below the floor.** A Digia Engage package below its floor fails its rule. Tell the user the
version needed, and raise the constraint to it only with their consent. Every other package keeps
the version the app has: step 5 of [SKILL.md](../SKILL.md) covers a version Digia needs from
another package.

## Call order

Use this order at app start:

1. Start the CEP SDK, as its own docs say.
2. CleverTap only: the prepare call, `DigiaCleverTapPlugin.prepareCleverTapCustomTemplates()`
   (Flutter: none, the plugin does it).
3. `Digia.register(<plugin>)`. Not for `digia`.
4. `Digia.initialize(...)`. Waiting for it is optional.

Flutter adds a step before these: `await Digia.prepareSplash()`, then `runApp`, then the steps
above, with `initialize` not awaited. See [flutter.md](flutter.md) and **Launch splash**.

Register one plugin. With `dmc`, register the plugin of its CEP. With `digia`, register none:
`initialize` is the whole setup.

`register` works before or after `initialize` on every stack: the SDK attaches the plugin either
way. Register early anyway, right after the CEP start, so the plugin sees CEP triggers from the
first one. Flutter starts `initialize`, then registers on the next line: see
[flutter.md](flutter.md). iOS WebEngage drops an in-app that arrives before `register`: see
[ios.md](ios.md).

Optional config fields, listed in the stack reference: add one only when the user asks.

## Held before ready

`initialize` returns once campaigns load, or after 2 seconds. Until campaigns are ready:

- CEP triggers wait in a buffer of 20 per plugin, for up to 5 minutes. A newer trigger for the
  same CEP campaign replaces the held one. A full buffer drops the oldest. They show when Digia is
  ready.
- Digia-managed signals (app open, screen views, events) are held for up to 10 seconds and
  replayed in order. Older ones, and anything past 200, are dropped.
- `trackEvent` and `setUserAttributes` called before `initialize` are ignored. Call them only
  after `initialize` has started.

## Launch splash

A full-screen splash the campaign team builds in the dashboard. The SDK shows it by itself on a
cold start, from files it cached in an earlier session: the first launch after install never
shows one, and a new splash shows from the launch after the app fetched it. Docs:
`https://www.digia.tech/docs/developer/reference/launch-splash`.

What the integration needs:

- **No code on Android, iOS or React Native.** The SDK hooks in at process start. Flutter needs
  `await Digia.prepareSplash()` before `runApp`, as [flutter.md](flutter.md) says.
- **Android and React Native Android: the first Activity is a `ComponentActivity`** (for example
  `AppCompatActivity`, or React Native's `ReactActivity`). A plain `android.app.Activity` that
  stays on screen gets no splash. One that calls `startActivity(...)` and `finish()` in `onCreate`
  is fine.
- **The app's own splash hands over.** If the app keeps its own splash up while it loads, with a
  splash library or the AndroidX `SplashScreen` API, it must hide it as soon as
  `isSplashShowing` is true, and otherwise once the app is ready, also when start-up fails. Use
  `Digia.splash.beginAppLoading(maxWait)` for this, as the stack reference shows. A splash that is
  not handed over either covers Digia's splash or comes back after it leaves. An app that shows
  its own splash for a fixed time with no library needs no change.

`beginAppLoading(maxWait)` also holds Digia's splash until the app calls `finish()` on the handle:
the splash leaves at the later of its duration and `finish()`, but never later than `maxWait`
seconds after its first frame (default and most 10). Calls are safe before `initialize` and when
no splash shows.

`Digia.splash.onDismissed(handler)` runs once per launch when the splash phase is over, also on
launches with no splash. Use it only when the user asks to move onboarding or a permission prompt
after the splash.

Do not change the app's launch screen. Tell the user, as a next step, that a launch screen with
only the splash background colour (no icon or logo) makes the start smooth, and give the docs'
**Set up your launch screen** section.

## Screen tracking

Report each screen as it becomes visible. The names match the screen names in the Digia
dashboard, case included.

With a CEP, the plugin also passes each screen on to the CEP:

- CleverTap: records a screen view. WebEngage: records a screen navigation. Where the app already
  sends the same screen to CleverTap or WebEngage itself, it is now counted twice. Tell the user,
  and remove the app's own call only with their consent.
- MoEngage: only sets the MoEngage in-app context, which records no screen view. Keep the app's
  own MoEngage screen call.

## Anchors and slots

An anchor marks the view that a tooltip or spotlight points at. A slot shows inline content
(banner, card, story) and takes no space when no campaign is live.

**Anchors.** By default, wrap each bottom navigation item. Make the key from the item label, in
snake_case: `nav_home`. The selected and normal states share one key: if the item shows a
different icon when selected, wrap both with the same key, so the selected tab keeps its anchor.
Where the system tab bar cannot be wrapped, tell the user and propose anchors on the main buttons
instead.

**Slots.** Add them yourself, one per screen: on the home screen and on each screen with static
content, for example offers, profile, about, terms, FAQ or order success. Name the key after the
screen, in snake_case: `home_top`, `about_top`. Put the slot at the top of the screen's content,
below the app bar or header. Ask the user before you add a slot inside a list, a grid or a form.

Give the user the list of keys. The marketer selects the same keys in the Digia dashboard.

## Identity

Next to the app's login and logout code: `setUserId` after every login and on app start when a
user is already logged in, so a user who logged in before this update is known too; `clearUserId`
on logout. Keep the CEP's own login call: it does not reach Digia. The SDK keeps the user ID
across launches. Logout clears the user ID, the user hash and the user attributes. It also clears the
inline content of Digia-managed campaigns, but not inline content a CEP delivered. With a CEP
(`dmc` included), also call `Digia.clearAllInlineContent()` on logout, next to `clearUserId`, so
the next user does not see the previous user's banners. Docs:
`https://www.digia.tech/docs/developer/reference/inline-content`.

### User hash

Add it when the team connects data (PostHog, Segment, Google Analytics), turns on **Project
settings → User verification** in the Digia Engage Dashboard, or chose gamification. The hash is
HMAC-SHA256 of the trimmed user ID, keyed with the secret from **User verification**, as
lowercase hex. Only the app's server computes it and sends it to the app, for example in the
login response; the secret stays on the server. Pass the hash with the user ID. If the server
does not send one yet, tell the user, and keep the call without it. The SDK keeps the hash across
launches, and `clearUserId` clears it. Docs:
`https://www.digia.tech/docs/developer/<setup>/identify-users#verify-your-users`.

## More options

If the app shows its own popups, onboarding or a payment flow, turn suppression on as it opens and
off as it closes, with `Digia.setCampaignsSuppressed`. While it is on, a new popup is dropped, not
saved for later; a popup already showing stays, and inline content keeps showing. Add it only where
the app has such a flow.

## Digia-managed campaigns

**Events** are only for `digia` and `dmc`. With only a CEP, the CEP receives the app's events: add
no `trackEvent`. **User attributes** are for every setup: campaigns use them in conditions and in
text such as `{{user.city}}`, also when a CEP decides when they show.

A campaign triggers on app open, app foreground, a screen view, an anchor or slot becoming
visible, or an event that the app sends. Add the events and user attributes yourself, without
asking the user which ones.

### Events

Send Digia the events the app already tracks, with the same names and properties, so the marketer
sees the same event names in their analytics tool and in the Digia dashboard:

1. The app has an analytics wrapper that every event goes through: add one `Digia.trackEvent`
   line inside it.
2. No wrapper: add `Digia.trackEvent` next to each direct analytics call.
3. No analytics: add it at the app's key actions, such as sign up, login, search, add to cart,
   checkout and purchase. Use snake_case names, and pass the values already in scope.

`trackEvent` takes the event name (1 to 120 characters) and properties only. Use string, number or
boolean values, or lists of them: rules compare these. Put an amount in the properties, for
example `value` 650 and `currency` `INR`. The event and property names appear in the dashboard
after the first event arrives.

### User attributes

Every setup, also with only a CEP. Campaign conditions and campaign text use these:

1. The app sets user properties in its analytics tool: send the same name and value with
   `Digia.setUserAttributes`, next to each call or inside the wrapper.
2. Otherwise, right after `Digia.setUserId`, send the profile fields the app already has on the
   user, such as name, email, phone, city, plan and sign-up date.

Values are strings, numbers, booleans or lists of strings. Send dates as ISO 8601 strings. Leave
out fields that are null. Calls merge. `setUserAttributes` needs `setUserId` first, and
`clearUserId` clears them.

## Gamification

Only when the user chose gamification in step 2. Gamification is turned on per account in the
Digia Engage Dashboard; the app code and the API key are the same either way. Until it is on for
the account, no game shows. The server picks each outcome. The SDK shows the games and draws the
rewards page. The version and OS floors are in **Version floors**. Docs:
`https://www.digia.tech/docs/developer/<setup>/gamification`.

**Identity is required.** Add **Identity** and **User hash**, even if neither was needed before.
`Digia.setUserId` is required. With **User verification** on and the hash missing or wrong:

- A campaign that tries to start a game shows nothing. The server answers `notVerified`, and the
  campaign timeline shows `user_not_verified`.
- The rewards page gets HTTP 401 and shows its empty state.

A call with no user ID is refused even with verification off. With verification off, any user ID
is accepted and a campaign with rewards shows a go-live warning.

**Rewards entry.** Where the app has a profile or account menu, add a "My rewards" item that opens
the rewards page with `Digia.openRewards`. If the app has no such menu, ask the user where the
entry goes.

**Rewards page.** Full screen, drawn by the SDK: the user's game chances and their active, used
and expired rewards. It needs an initialized SDK and a user. It closes an open game first. Test
plays do not show on it. The SDK also has its own rewards link, `<scheme>://_digia/rewards`: an
app that routes incoming links can pass each one to `Digia.handleDeepLink`, which opens the page
for that link and returns `false` for any other link. React Native does this itself. The docs do
not cover this link, so add it only when the user asks.

**Floating entry and teaser.** No code. They show in the slot key `digia_rewards_widget`, which
the SDK handles.

**Reward links.** A reward's button follows its link. To route those links through the app's own
navigation, add the deep-link and open-URL handlers to `actionHandlers`, only when the user asks.
Placeholders: `{{code}}` (coupon rewards only), `{{grantId}}`, `{{rewardKey}}`, `{{campaignKey}}`.
Routing:

| Link | Goes to | Page or game |
|---|---|---|
| `http` or `https` | `actionHandlers` open-URL handler, else the system browser | The rewards page stays open. A game closes. |
| Any other scheme | `actionHandlers` deep-link handler, else the system | Closes first. |
| `javascript`, `vbscript`, `data`, `blob`, `file`, `content`, `about`, `intent` | Blocked, only logged | Stays. |

The blocked list is the same on every stack. A link with no scheme, or an `http` or `https` link
with no host, is refused. Use the app's own scheme for links into the app: an `https` link
to the app's domain may open the browser instead. Treat the link as untrusted input. Tapping a
reward does not mark it used.

**Server side**, for the user to hand to their backend team:

- Compute `userHash`, as **User hash** says.
- Webhooks `reward.won` and `submission-created`, with the signature check. `reward.won` does not
  carry the reward link. Docs: `https://www.digia.tech/docs/developer/reference/webhooks`.
- The reward used callback: the server tells Digia when a reward is used. Docs:
  `https://www.digia.tech/docs/developer/reference/reward-used-callback`.

Reward links: `https://www.digia.tech/docs/developer/reference/reward-links`.

## Debug log lines

Set `logLevel` to verbose to see these.

| Log line | Meaning |
|---|---|
| `trackEvent() ignored — called before initialize()` | Move the call after `Digia.initialize`. `setUserAttributes()` logs the same. |
| `Dropped — not found in the campaign store` | Flutter. Usually a wrong API key: it must be from the Digia project that has the campaign. |
| `register() ignored — called before initialize()…` | Flutter only. The plugin is still attached. Start `initialize` first, as [flutter.md](flutter.md) says, to avoid the line. |
| `Dropping in-app — no host attached (reason=not_ready…)` | iOS WebEngage: the in-app arrived before `register`. Register right after the WebEngage start. |
| `Held until Digia is ready` | iOS WebEngage: the in-app is held and shows when Digia is ready. |
