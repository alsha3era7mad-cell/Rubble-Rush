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
- Shop window: coin packs only: 500 = 0.75 JOD, 1,000 = 1.40, 2,000 = 2.50, 5,000 = 5, 10,000 = 9, 20,000 = 17. Product ids `coins_500` ... `coins_20000` (consumable).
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

## Not done yet (in order)

1. Owner: add the four GitHub secrets, run the release workflow, upload the .aab to Play Console (internal testing).
2. Owner: Codemagic sign-up, connect the repo, add the App Store Connect API key (integration `rubble-rush`), create the app in App Store Connect with bundle id `com.rubblerush.game`.
3. AdMob: account waiting for Google's check; ids are in. After the store pages exist, link the apps in AdMob and add app-ads.txt (it must sit at the root of the developer website, so it needs a repo named alsha3era7mad-cell.github.io or a own domain).
5. Create the six coin products in Google Play Console and App Store Connect with the ids above.
6. Content rating, data safety and app privacy forms, then send for review.
7. Dashboard: add shop prices and the new windows if they should be controlled from there.

## Tests

Browser tests were run with Playwright during development (splash, home, islands, bike ride, shop, powers, revive, online settings). Open the page with `#test` to reach `window.__rr` (startRide, play, win, state, stage) from the console.
