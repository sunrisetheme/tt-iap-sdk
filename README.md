# HS TikTok Minis SDK

Login, purchases, ads, cloud save, analytics, gifts and TikTok features for TikTok Minis games —
one SDK for **Unity (WebGL)** and one for **HTML5 / JS** engines. Current release: **Unity 3.9.0**
and **HTML5 3.9.1** (same features; the patch number is per SDK).

## Download (current release)

| Engine | File | Install |
|--------|------|---------|
| Unity 2020+ (WebGL → TikTok Minis) | `com.hs.tiktok-sdk-3.9.0-dll.tgz` | Package Manager → **+** → *Add package from tarball…* |
| HTML5 / JS (Cocos, Laya, Phaser, Egret, plain JS) | `hs-tiktok-sdk-3.9.1.zip` | Unzip; include `hs-sdk.min.js` (see the zip's `README.md`) |

Older files in this repository are previous releases. Upgrading from 3.7.0 is **drop-in**: nothing was
removed or renamed, everything new is opt-in, except Revisit Rewards below, which TikTok review requires.

## Documentation

- **Integration docs with your game's values filled in:** HS dashboard → *SDK Docs* (Unity / HTML5 tab).
- **Inside the Unity package:** `Documentation~/UPGRADE-3.9.md` (start here), `Documentation~/integration_guide.md`,
  runnable samples under *Package Manager → HS TikTok SDK → Samples*.
- **Inside the JS zip:** `docs/UPGRADE-3.9.md` (start here), `README.md`, `docs/INTEGRATION-GUIDE-HTML5.md`,
  `docs/LEADERBOARD.md`, `sample/`.

## What's new in 3.9

**Required by TikTok review (from 14/12/2026)**
- **TikTok Revisit Rewards:** TikTok shows two reward tasks (visit from profile, add to home screen); the SDK
  checks each reward on HS's server and reports it to TikTok. You add **one gift handler** and set the tasks'
  name, amount and icon in the HS dashboard → *Gifts* → *TikTok Revisit Rewards*. Keep the old Entry / Shortcut
  missions and pay each task once in total.

**New (optional)**
- **Gift packages** from the HS dashboard (events, apologies, campaigns): the same gift handler; show your own
  Claim popup. The same package can come more than once: store and dedupe on `gift.id`.
- **TikTok Minis Inbox** (TikTok 44.9.0+): a subscribe button, shown only while `canSubscribe` is true.
- **Friend leaderboard** (HTML5 only): the player and their TikTok friends ranked by your score. Includes the
  board script and a ready-made Cocos Creator 3.8 component (`leaderboard/cocos/FriendsBoard.ts`).
  Tested on a TikTok device with plain canvas and Cocos Creator 3.8.
- **One active device per account** (Unity only): an opt-in "playing on another device" callback.

**Automatic (no code)**
- The phone's time zone is sent at login, so HS automations reach each player at the player's local time.
- A game opened from an Inbox message is reported to HS; a gift attached to the message arrives in your handler.
- HS Analytics `ad_failed`: `code` is only the ad network's own error number.

Full list: `CHANGELOG.md` in each package.

## Support

Contact your HS partner manager with your game id, the SDK version and the console log of the issue.
