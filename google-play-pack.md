# Ned Kelly: Future Killer — Google Play submission pack

**Game version: v100.0 · Wrapper: Capacitor 9, app ID `au.com.xgo.nedkelly` ·
Status: preparation only. NOT submitted, NOT on Google Play, no account
created, no fee paid. Do not claim it is on Google Play.**

This pack supersedes the version numbers in the older `GOOGLE_PLAY.md`
(it says v1.8.0 and the old `au.com.garland.nedkelly` ID — the game is now
v100.0 and the brand is Xgo). The older file's store-listing draft, privacy
text and icon notes are otherwise still the basis for this pack.

## What is ready

- **Game v100.0** — `fps-game.html`, single file, 215 KB. `node --check`
  clean, 0 external requests, 0 network calls — fully offline in the app.
  Plain PlayStation-style front page, 5 story missions, Wave Arena,
  Free Roam, driveable vehicle, wanted level, mini-map, peer-to-peer
  co-op, crypto coins in-game only (BTC +50, MORPHO +40, ETH +35,
  SOL +25 — no real crypto, no real money, no real trading), levels,
  streaks, daily challenges. Original code/art only, no Rockstar/GTA/COD
  assets, no blood/gore, no real weapons.
- **Android wrapper source** — `android-app/` (Capacitor 9):
  `capacitor.config.json`, `www/` with the game synced in,
  `android/` native project, versionCode 100 / versionName "100.0",
  launcher + adaptive icons in every density from the original art,
  `sync-www.sh` and `build-android.sh`, `BUILD.md` with full instructions.
- **Store icons** — `icon-512.png` (512×512, store icon), `icon-192.png`,
  adaptive foreground/background, `feature-graphic-1024x500.png`.
  All original art, verified PNGs at the right sizes.
- **Privacy policy text** — `PRIVACY.md` ("collects nothing": no account,
  no tracking, no ads, no analytics, nothing leaves the device).
- **Store listing draft** — `APP_STORE_LISTING.md` (title, short + full
  description, keywords, category Games > Arcade, price US$2.99).
- **Proposed price:** US$2.99 one-off on Google Play (playable app only).
  No subscription, no ads, no in-app purchases. The US$19 web version is
  the full editable source for developers — different product, different price.

## What is NOT ready

- **No `.apk` / `.aab` built yet.** The wrapper is complete, but the build
  could not run on this VM — Gradle's client cannot talk to its daemon
  because Java loopback TCP is intercepted here (proven with a Java
  socket test; Python loopback works fine). Full diagnosis and the fix
  (run `./build-android.sh` on a normal machine) are in
  `android-app/BUILD.md`. No APK/AAB is claimed.
- **No real-phone test yet.** The wrapped app must be installed on a real
  Android phone and played through (all missions, controls, sound,
  rotation) before submission.
- **No real phone screenshots yet.** At least 2 screenshots of the actual
  wrapped game (Menu, Play, Score) — taken on a real phone after wrapping.
  No mock-ups, no screenshots of other games.
- **No privacy policy URL yet.** `PRIVACY.md` must be hosted (Xgo hub /
  GitHub Pages) and that URL pasted into Play Console.
- **No release signing key yet.** The release `.aab` must be signed with
  a keystore Joel/the developer creates and keeps safe (see
  `android-app/BUILD.md` "Release signing"). Losing it means the app can
  never be updated.

## What Joel must do himself

- **Create the Google Play developer account — US$25 one-off**, paid by
  Joel himself to Google, in his own name, with his own card. No one else
  can create or pay for this for him. Do not share the password.
- Complete Google's identity verification as asked on screen.
- Do the Play Console steps, or have a developer do them: store listing
  (use `APP_STORE_LISTING.md` as the draft), hosted privacy policy URL,
  **content rating questionnaire** (answer honestly: cartoon robot
  tagging only, no blood/gore, no real weapons, no gambling, no strong
  language — use the rating Google gives), **data safety declaration**
  (collects no data), ads/target-audience declarations, price US$2.99.
- New personal accounts may need a **closed test with at least 12 testers
  for 14 days** before production — check current Play policy at
  submission time.
- Keep the release keystore safe (see above).

## Submission checklist

- [ ] Developer account created by Joel (US$25 paid) + identity verified
- [ ] `./build-android.sh` run on a normal machine — debug APK + AAB built
- [ ] Debug APK installed on a real phone, full play-test passed
- [ ] Signed release `.aab` built (versionCode 100, versionName 100.0)
- [ ] Real phone screenshots (Menu, Play, Score) taken from the wrapped app
- [ ] Privacy policy hosted, URL in Play Console
- [ ] Store listing proofread (name "Ned Kelly: Future Killer",
      package `au.com.xgo.nedkelly`, US$2.99, no fake claims)
- [ ] Content rating + data safety completed (collects no data)
- [ ] Closed test run before production (if Google requires it)

## What must NOT be claimed

- Do not call it GTA, Call of Duty, or use any of their branding, names,
  maps, characters or art. Do not claim multiplayer/online play,
  leaderboards, or a full AAA game. Do not claim it beats any other game.
- Do not claim the crypto coins are real crypto or worth real money —
  they are in-game points only.
- Screenshots must be real screenshots of this actual game.
