# Rubble Rush: where we are

Last updated: 18 Dec 2026.

## The pieces

| What | Where |
|---|---|
| Game code (the source of truth) | this repo: `www/index.html`, fonts in `www/fonts/` |
| Android and iOS projects | this repo: `android/`, `ios/` (Capacitor 9) |
| Playable test copy in Claude | https://claude.ai/artifact/LPHubuGEmVgX4Qe4J3xnkb (updated from `www/` after each change) |
| Database (settings, stats, notices) | Supabase project `ground-collapse` (ref `gtwuapvyqhfyyiatlzib`, Frankfurt) |
| Admin dashboard (code) | https://github.com/alsha3era7mad-cell/ground-collapse-dashboard |
| Admin dashboard (site) | https://alsha3era7mad-cell.github.io/ground-collapse-dashboard/ (needs GitHub Pages switched on: Settings, Pages, main, root) |

App id: `com.rubblerush.game`. The Capacitor CLI needs Node 24: `npx -y node@24 node_modules/@capacitor/cli/bin/capacitor sync`.

## What the game has

- 3-second splash with a big still picture of the chosen hero, then the home screen: a sunny scene where the hero keeps running while the ground breaks up behind him, a wide orange PLAY button and four windows.
- 50 stages on 10 islands (5 each), shown as an island map. Stages unlock in order. After the last stage of an island the hero rides a bike over a bridge to the next island and its first stage starts. Difficulty rises smoothly over the 50 stages (`diff()`); the dashboard can override any stage.
- Each stage of an island has its own look (`VARIANTS`, `themeOf()`): Morning, Midday, Sunset, Night, Storm (rain, or a blizzard on snowy islands). From the third stage on, each island adds extra obstacle kinds (`EXTRA_OBS`).
- Islands: Happy Farm, Sunny Beach, Pine Forest, Big City, Desert Canyon, Deep Jungle, Pyramids, Snowy Peaks, Volcano, Moon Base (`ISLANDS`). Five more worlds exist but are unused: Savanna, Swamp, Arctic, Night City, Haunted Woods.
- Touching anything is fatal. Animals, vehicles and other moving things charge at the hero; rocks, cactus and other obstacles stay put.
- One wallet: coins from every stage add up.
- Hero window: 12 looks (6 boys, 6 girls), no names; the first is free, the others 200 coins.
- Weapons window: stunt double 500, car 50, 10 bombs 70, chainsaw 60, extra life 1000. Bought powers appear as buttons during a run.
- Upgrades window: car, chainsaw, flight, turbo, scooter, magnet; +0.5 s a level, 10 levels (+5 s); 50 coins, then 20 more each level.
- Shop window: coin packs only: 500 = $0.75, 1,000 = $1.40, 2,000 = $2.50, 5,000 = $5, 10,000 = $9, 20,000 = $17 (set in US dollars in Play Console; Google converts). Product ids `coins_500` ... `coins_20000` (consumable).
- End screens (stage done, or a fall) are bright cards with coloured stats and a row of square tiles: ×2 coins (a video icon: rewarded ad, once per run, on both screens), Continue (ad), Life and Weapons; then a big orange main button.
- Stages are long (about 70 s at first, about 90 s at the end) and get harder each stage; the same values are in the database `levels` table, which overrides the game.
- Plenty of coins: rows on the ground, high rows to jump for, an arc of five over every obstacle and an arc over every hole.
- After a fall: carry on from the same place once per run by watching a rewarded ad, or by spending an extra life.
- Flight power-up lasts 5 s (also set in the database).
- Fonts: Chewy (headings, buttons) and Baloo 2 (text), bundled in `www/fonts` with their licences, so they work offline.
- Background music: an original upbeat loop made with Web Audio (`mstep()`), in a different key on each island and a little faster on later islands; a music button on the home screen turns it on or off. The old rumble noise is gone.
- Bigger on phones: hero x1.3 (`HS`), obstacles x1.3 (`OS`, collisions use the bigger size), coins x1.4 (`CS`), power-ups x1.3. The hero has a face (eyes, brows, nose, smile, ear, cheeks).
- Online (optional, the game works offline): per-stage difficulty, power-up times, banner, maintenance mode, latest notice, and a log of every run for the dashboard stats.

## Done for publishing

- Android test build in the cloud: `.github/workflows/android.yml` builds a debug APK on every push to main (not for docs-only changes) and puts it on the `android-test` pre-release: https://github.com/alsha3era7mad-cell/Rubble-Rush/releases/download/android-test/rubble-rush-test.apk
- Signed Google Play build: `.github/workflows/android-release.yml` (run it by hand from the Actions tab: "Android release (Google Play)"). It needs four repository secrets: `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`. The upload key was made and given to the owner privately; it is not in this repo. The version code is the run number. The .aab comes out as a run artifact.
- iOS build: `codemagic.yaml`, workflow `ios-testflight`. Codemagic needs the repo connected and an App Store Connect API key integration named `rubble-rush`; it signs automatically and sends the build to TestFlight.
- App icon (the hero's face) and splash: in `assets/`; every Android and iOS size generated with `npx @capacitor/assets generate`.
- Privacy policy (English and Arabic): `docs/privacy.html`, with a small home page `docs/index.html`. Once GitHub Pages is on for this repo (Settings, Pages, branch main, folder /docs) it is at https://alsha3era7mad-cell.github.io/Rubble-Rush/privacy.html.
- AdMob rewarded ads (`@capacitor-community/admob` 9.1.0) for Continue and ×2 coins, with Google's consent form, an "Ad privacy settings" link when needed and Apple's tracking prompt. The real AdMob ids are in (Android and iOS app ids and rewarded units); the Play and TestFlight builds stop with an error if test ids ever come back. Real ids go in four places: `ADMOB` in `www/index.html` (rewarded unit per store), `admob_app_id` in `android/app/src/main/res/values/strings.xml`, `GADApplicationIdentifier` in `ios/App/App/Info.plist`. The web test copy still shows the 5-second pretend ad.
- Store screenshots (English and Arabic, Android and iPhone 6.9") and the Play feature graphic were made and given to the owner; listing text is in `store/listing.md`.

## Version 1.1: making money (branch `money-1.1`, 28 Dec 2026)

- Ads only, on both phones (owner's choice, 28 Dec): `IOS_SHOP = false` and `ANDROID_SHOP = false` hide the shop, starter pack and no-ads purchase. The code stays; set either to true to bring it back. Money comes from AdMob: rewarded videos (x2 coins, Continue) and ads between stages.
- New products, same ids in App Store Connect and Play Console:
  - `starter_pack`: consumable, $1.99, 3,000 coins + 2 extra lives, offered once (`WAL.starter`).
  - `remove_ads`: non-consumable, $2.99, no more ads between stages; video rewards stay. A "Restore purchases" button sits under the coin packs.
- Ads between stages (interstitial): every third Next / Try again, from stage 3 on, at most once in 90 seconds, never after `remove_ads`. iPhone unit: ca-app-pub-9662547628552424/6711991696 (`ADMOB_INT.ios`); Android has none yet, so no interstitials there.
- Version 1.1 (iOS `MARKETING_VERSION`, Android versionName 1.1.x).
- Only if the shop comes to iPhone: the Paid Apps Agreement (bank and tax) must be active in App Store Connect, and the 8 in-app purchases made there.
- The film look test is on another branch, `city-fx`, not in 1.1 yet.
- 29 Dec 2026: Codemagic build #2 (commit 6d3ff66) sent to App Store Connect; version 1.1 (build 2) submitted for review, with Marketing URL https://alsha3era7mad-cell.github.io (for AdMob's app-ads.txt check). AdMob still showed "could not verify" while waiting for its next crawl; the file itself is served correctly.
- Owner's money plan: ads first; a Payoneer account (or the Ahlan Belraha business account) for payouts later. Apple's Paid Apps Agreement only when the shop or Hekaya subscriptions come.
- Next: home screen redesign (three mockups shown: sun rays, island card with daily gift, neon) and the film look, for 1.2.

## Where the stores stand (19 Dec 2026)

Google Play (package `com.rubblerush.game`):
- Internal testing active (list `me`), latest uploaded there: 2 (1.0.0). Bundles 4 and 5 were built but not uploaded yet.
- Latest bundle: 5 (1.0.5), privacy link on the home screen: https://github.com/alsha3era7mad-cell/Rubble-Rush/releases/download/play-bundle/rubble-rush-play.aab (the release workflow always puts the newest bundle there).
- Done in Play Console: merchant account and payments profile (bank account not added yet), six coin products active (USD for all countries; Jordan in JOD 0.75, 1.40, 2.50, 5, 9, 17), a test purchase worked, privacy policy URL, sign-in details (no restrictions), ads (contains ads), advertising ID (yes), content rating (G in Australia, 14+ in Brazil because of in-game purchases), target audience 13+, data safety (approx. location, diagnostics, app interactions, device IDs: collected and shared; advertising, analytics, fraud prevention), government/financial/health: none, default store listing in English (icon, feature graphic, 8 screenshots) and Arabic text, category Arcade with tags.
- Possibly still open: store settings contact email and website (https://alsha3era7mad-cell.github.io/Rubble-Rush/), to reach 11 of 11 on the dashboard.
- Production is locked: the account must run a closed test with at least 12 testers for 14 days in a row. Plan: a Google Group (e.g. rubble-rush-testers@googlegroups.com, anyone can join) added as testers on the Closed testing track, upload bundle 5 there, choose all countries, send changes for review from Publishing overview, then send the group link and the test link to 15-20 Android users. After 14 days, apply for production on the dashboard.
- GitHub Pages is on (main, /docs): https://alsha3era7mad-cell.github.io/Rubble-Rush/privacy.html
- Trader status must be declared in Play Console before February 2027 (whole account).

AdMob: account was waiting for Google's check; real app ids and rewarded units for Android and iOS are in the code. "No video right now" is expected until the account is approved.

iOS (23 Dec 2026): App ID com.rubblerush.game registered, app created in App Store Connect as "Rubble Rush - Runner" (the plain name was taken; the home-screen name stays Rubble Rush), App Store Connect API key made and kept by the owner, Codemagic app added with CERTIFICATE_PRIVATE_KEY in group ios_signing. Codemagic Developer Portal integration `rubble-rush` added; first build (1.0 (1)) built and uploaded on 23 Dec; TestFlight test information filled in; groups: internal `team`, external `friends` (build 1 approved by Beta App Review on 24 Dec; public link https://testflight.apple.com/join/U2dyG7ya is live). The first run's red 'App Store distribution' step was only the then-missing test information. The Paid Apps Agreement is still New (the 2FA code did not arrive), so iPhone 1.0 ships without the coin shop: `IOS_SHOP = false` in www/index.html hides the Shop button and skips in-app purchase setup on iOS only; set it to true for a later update once the agreement, bank account and tax form are active. EU trader status is also still open.

Older notes: iOS was not started on Apple's side. Ready in the repo: codemagic.yaml creates the signing certificate and profile itself. Steps: register App ID com.rubblerush.game on developer.apple.com, create the app in App Store Connect (SKU rubblerush001), make an App Store Connect API key (Admin), in Codemagic add it as integration `rubble-rush`, connect the repo, add CERTIFICATE_PRIVATE_KEY (given to the owner privately) to a Secure variable group `ios_signing`, run "iOS TestFlight". Then the same coin products and forms in App Store Connect.

Kept privately by the owner, never in the repo: the Android upload key (.jks) and its four GitHub secrets, the iOS certificate private key.

## Not done yet (in order)

1. Closed test on Google Play (see above), then production.
2. Upload bundle 5 to internal testing too, if wanted.
3. Bank account on the payments profile (payments.google.com) to receive money.
4. iOS (see above).
5. app-ads.txt for AdMob once the store page is live.
6. Dashboard: shop prices and the new windows if they should be controlled from there.

## Tests

Browser tests were run with Playwright during development (splash, home, islands, bike ride, shop, powers, revive, online settings). Open the page with `#test` to reach `window.__rr` (startRide, play, win, state, stage) from the console.
