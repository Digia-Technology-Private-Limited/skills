# Shared

Facts that hold on every stack. The stack reference gives the code.

## Version floors

| Stack | Core | Platform |
|---|---|---|
| React Native | `@digia-engage/core` 3.5.0 | React Native 0.83+, React 19.2+; iOS pod iOS 15.0 |
| Android | `tech.digia:engage` 3.4.1 | `minSdk` 24 |
| iOS | `DigiaEngage` 4.4.0 | deployment target iOS 15.0 |
| Flutter | `digia_engage` 2.3.0 | Dart 3.6, Flutter 3.29; iOS deployment target 15.0 |

These are the lowest versions that work. For a new integration, use the latest release, which
the stack reference says how to find. Older core versions do not run Digia-managed campaigns:
`trackEvent`, `setUserAttributes` and `userHash` start at these versions. React Native has no
3.4.0 release; it goes from 3.3.2 to 3.5.0. On Android, 3.4.0 and earlier also lack the
`@Composable` annotations in the published artifact, so a Compose app crashes at launch with
`NoSuchMethodError` on `DigiaHost`; use 3.4.1 or later. On iOS, the app builds from 15.0, but
native iOS and React Native show campaigns only on iOS 17 and later. Flutter shows campaigns from
iOS 15, except games. If the target is below 17.0, tell the user. A native Android app built with Views (no `DigiaHost` in Compose) needs `tech.digia:engage` 3.5.0 or later
for `Digia.attach`; a UIKit iOS app needs `DigiaEngage` 4.5.0 or later for
`Digia.attach(to:)`, `DigiaSlotView` and `DigiaAnchorView`.

## Call order

Use this order at app start:

1. Start the CEP SDK, as its own docs say.
2. CleverTap only: the prepare call, `DigiaCleverTapPlugin.prepareCleverTapCustomTemplates()`
   (Flutter: none, the plugin does it).
3. `Digia.register(<plugin>)`. Not for `digia`.
4. `Digia.initialize(...)`. Waiting for it is optional.

`register` works before or after `initialize` on every stack: the SDK attaches the plugin either
way. Register early anyway, right after the CEP start, so the plugin sees CEP triggers from the
first one. Flutter starts `initialize`, then registers on the next line: see
[flutter.md](flutter.md). iOS WebEngage drops an in-app that arrives before `register`: see
[ios.md](ios.md).

## Held before ready

`initialize` returns once campaigns load, or after 2 seconds. Until campaigns are ready:

- CEP triggers wait in a buffer of 20 per plugin, for up to 5 minutes. A newer trigger for the
  same CEP campaign replaces the held one. A full buffer drops the oldest. They show when Digia is
  ready.
- Digia-managed signals (app open, screen views, events) are held for up to 10 seconds and
  replayed in order. Older ones, and anything past 200, are dropped.
- `trackEvent` and `setUserAttributes` called before `initialize` are ignored. Call them only
  after `initialize` has started.

## Debug log lines

Set `logLevel` to verbose to see these.

| Log line | Meaning |
|---|---|
| `trackEvent() ignored — called before initialize()` | Move the call after `Digia.initialize`. `setUserAttributes()` logs the same. |
| `Dropped — not found in the campaign store` | Flutter. Usually a wrong API key: it must be from the Digia project that has the campaign. |
| `register() ignored — called before initialize()…` | Flutter only. The plugin is still attached. Start `initialize` first, as [flutter.md](flutter.md) says, to avoid the line. |
| `Dropping in-app — no host attached (reason=not_ready…)` | iOS WebEngage: the in-app arrived before `register`. Register right after the WebEngage start. |
| `Held until Digia is ready` | iOS WebEngage: the in-app is held and shows when Digia is ready. |

## Gamification

Only when the user chose gamification in step 2. Gamification is turned on per account in the
Digia Engage Dashboard; the app code and the API key are the same either way. Until it is on for
the account, no game shows. The server picks each outcome. The SDK shows the games and draws the
rewards page. Docs: `https://www.digia.tech/docs/developer/<setup>/gamification`, with `<setup>`
one of `digia-cep`, `clevertap`, `moengage` or `webengage`.

Version floor, on every stack:

| Stack | Core | Games and rewards page show on |
|---|---|---|
| React Native | `@digia-engage/core` 3.6.0 | Android 8.0 (API 26)+, iOS 17+ |
| Android | `tech.digia:engage` 3.6.0 | Android 8.0 (API 26)+ |
| iOS | `DigiaEngage` 4.6.0 | iOS 17+ |
| Flutter | `digia_engage` 2.4.1 | Android 8.0 (API 26)+, iOS 17+ |

Flutter 2.4.0 has gamification, but the dashboard counts Flutter game events only from 2.4.1. Below
the OS floor, games and `openRewards` do nothing. React Native 3.6.0 needs the Android SDK 3.6.x
and the iOS SDK 4.6.x, which it brings itself.

**User verification.** Docs:
`https://www.digia.tech/docs/developer/<setup>/identify-users#verify-your-users`.
Gamification needs `Digia.setUserId`. With **Project settings → User
verification** on in the dashboard, the app also passes `userHash`: HMAC-SHA256 of the trimmed
user ID, keyed with that secret, as lowercase hex. Only the app's server computes it. Never put
the secret in the app. With verification on and the hash missing or wrong:

- A campaign that tries to start a game shows nothing. The server answers `notVerified`, and the
  campaign timeline shows `user_not_verified`.
- The rewards page gets HTTP 401 and shows its empty state.

A call with no user ID is refused even with verification off. With verification off, any user ID
is accepted and a campaign with rewards shows a go-live warning. The SDK keeps the user ID and
hash across launches. `clearUserId` clears both.

**Rewards page.** Full screen, drawn by the SDK: the user's game chances and their active, used
and expired rewards. It needs an initialized SDK and a user. It closes an open game first. Test
plays do not show on it. The app opens it with `Digia.openRewards`. The SDK also has its own
rewards link, `<scheme>://_digia/rewards`: an app that routes incoming links can pass each one to
`Digia.handleDeepLink`, which opens the page for that link and returns `false` for any other link.
React Native does this itself. The docs do not cover this link, so add it only when the user asks.

**Floating entry and teaser.** No code. They show in the slot key `digia_rewards_widget`, which
the SDK handles.

**Reward links.** A reward's button follows its link. Placeholders: `{{code}}` (coupon rewards
only), `{{grantId}}`, `{{rewardKey}}`, `{{campaignKey}}`. Routing:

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

- Compute `userHash`, as above.
- Webhooks `reward.won` and `submission-created`, with the signature check. `reward.won` does not
  carry the reward link. Docs: `https://www.digia.tech/docs/developer/reference/webhooks`.
- The reward used callback: the server tells Digia when a reward is used. Docs:
  `https://www.digia.tech/docs/developer/reference/reward-used-callback`.

Reward links: `https://www.digia.tech/docs/developer/reference/reward-links`.
