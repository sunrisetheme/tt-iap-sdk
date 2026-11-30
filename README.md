# HS TikTok Minis SDK

Login, purchases, ads, cloud save, analytics and TikTok features for TikTok Minis games —
one SDK for **Unity (WebGL)** and one for **HTML5 / JS** engines. Both are version **3.7.0**.

## Download (current release)

| Engine | File | Install |
|--------|------|---------|
| Unity 2020+ (WebGL → TikTok Minis) | `com.hs.tiktok-sdk-3.7.0-dll.tgz` | Package Manager → **+** → *Add package from tarball…* |
| HTML5 / JS (Cocos, Laya, Phaser, Egret, plain JS) | `hs-tiktok-sdk-3.7.0.zip` | Unzip; include `hs-sdk.min.js` (see the zip's `README.md`) |

Older files in this repository are previous releases. Upgrading from 1.x is drop-in: nothing was
removed or renamed — the jump to 3.7.0 is the new version numbering only (both SDKs now share it).

## Documentation

- **Integration docs with your game's values filled in:** HS dashboard → *SDK Docs* (Unity / HTML5 tab).
- **Inside the Unity package:** `Documentation~/integration_guide.md` and `Documentation~/UPGRADE-3.7.md`,
  runnable samples under *Package Manager → HS TikTok SDK → Samples*.
- **Inside the JS zip:** `README.md`, `docs/INTEGRATION-GUIDE-HTML5.md`, `docs/UPGRADE-3.7.md`, `sample/`.

## What's new in 3.7.0

**Fixes**
- iOS: a rewarded ad watched to the end always gives its reward (no false 11004).
- No late ad: an ad not ready 8 s after the tap is cancelled (504) and never shown later.
- One request per ad unit: a second tap while an ad is loading or showing gets 409 *busy*.
- A session renewal mid-game is silent (no second login callback, no save reload); a paid order is granted once.

**New (optional)**
- HS Analytics — one switch; sessions, levels, ads, purchases tracked automatically (dashboard → *Game Analytics*).
- Cloud save V2 (Unity `ITikTokSyncProviderV2`): restore at every login, save on app hide.
- TikTok features: share mission, revisit reward, `checkShortcut`, `canIUse`, launch query.

**Please check after upgrading**
- iOS: call `ShowAdsRemote` / `showAdsRemote` **directly in the button's tap handler** — TikTok refuses
  a show without a recent tap (`123804 no user activation`).
- Grant a rewarded ad's reward only when it is *completed*; treat 504 / 409 as "no ad this time".
- Share rewards: cap them yourself (for example once a day) — success means *sent*, not delivered.

Full list: `CHANGELOG.md` in each package.

## Support

Contact your HS partner manager with your game id, the SDK version and the console log of the issue.
