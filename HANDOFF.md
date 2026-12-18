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

## Where the stores stand (18 Dec 2026)

- Google Play: app created in Play Console (package `com.rubblerush.game`, Game, Free). Internal testing is active with tester list `me`; release 1 (1.0.0, version code 1) was uploaded and installed on the owner's phone. The signing secrets are on GitHub.
- Release 1 showed Capacitor's default icon (white with blue arrows) on the phone: the adaptive icon layers were never replaced. Fixed; bundle 2 with the right icon is built: https://github.com/alsha3era7mad-cell/Rubble-Rush/actions/runs/50296067639 (artifact rubble-rush-play-bundle-2). Upload it as a new internal testing release.
- Ads on the phone say "No video right now": expected while the AdMob account is waiting for Google's check (new ad units also take up to an hour).
- AdMob: real app ids and rewarded units for Android and iOS are in the code.
- Icon fixed and checked on the phone (bundle 2). Merchant account set up; the six coin products are made in Play Console (USD for all countries, JOD for Jordan: 0.75, 1.40, 2.50, 5, 9, 17).
- iOS: nothing done in App Store Connect or Codemagic yet; the owner wants to finish Android first.

## Not done yet (in order)

1. Upload bundle 4 (1.0.4) from https://github.com/alsha3era7mad-cell/Rubble-Rush/releases/download/play-bundle/rubble-rush-play.aab to internal testing; add the owner under License testing and try a purchase.
3. Store listing (texts in `store/listing.md`, screenshots given to the owner), data safety, content rating, target audience, ads declaration (contains ads: yes).
4. Closed test: at least 12 testers for 14 days in a row (needed for a new personal developer account), then apply for production.
5. GitHub Pages on (main, /docs) for the privacy page; later app-ads.txt for AdMob.
6. iOS: App Store Connect app, Codemagic with an App Store Connect API key (integration `rubble-rush`), TestFlight, the same products and forms.
7. Dashboard: shop prices and the new windows if they should be controlled from there.

## Tests

Browser tests were run with Playwright during development (splash, home, islands, bike ride, shop, powers, revive, online settings). Open the page with `#test` to reach `window.__rr` (startRide, play, win, state, stage) from the console.
