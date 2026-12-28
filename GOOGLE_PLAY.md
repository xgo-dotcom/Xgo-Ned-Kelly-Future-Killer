# Ned Kelly: Future Killer — Google Play Guide

**Status: preparation only. Not submitted, no account created, no fee paid.
No Xgo app is on Google Play yet — do not claim it is.**

## What this is

Ned Kelly: Future Killer v1.8.0 is a real open-world game in code (GTA 6-style AI + peer-to-peer multiplayer; more realistic: textured shaded walls, distance fog, detailed robots and vehicle, richer sound; US$19 web / US$2.99 Google Play)
(`fps-game.html`, single file, 0 external requests). It is 2077. You are Ned Kelly, a futuristic outlaw hero in neon iron armour, in Neo-Outback City. Robot outlaws roam the neon streets and shoot light bolts back; the player tags them with a Neon Blaster, with health, ammo/reload, 5 story missions, Free Roam, a driveable vehicle, a wanted level, a mini-map, 5-wave Wave Arena, 3 lives, score and game over / win. No gore, no blood, no real weapons, no copied Call of Duty assets, names, maps or characters. Single-player works offline; multiplayer is peer-to-peer only (WebRTC, no server, no matchmaking), no accounts, no leaderboards.

This is a fictional futuristic reimagining of Ned Kelly in 2077, not history. The real Ned Kelly (1855-1880) was an Australian bushranger in the 1870s, famous for his iron helmet and armour. This game imagines him in 2077 — neon iron armour, a Neon Blaster, and a neon outback city full of robot outlaws. No real person is shown, it does not glorify crime, and nothing here is a true account of Ned Kelly's life.

## Mobile — already built in

- Phone-sized layout (max-width 900px, canvas 300px high on phones).
- Touch controls: drag on the game screen to look, tap **FIRE**,
  on-screen D-pad arrows to move (hold to move, release to stop),
  Reload / Pause / Restart buttons, all min. 56px tall.
- Works offline as a single file; sound is simple Web Audio tones
  (guarded — the game works with sound off / no audio).
- No external requests, no tracking, no account, nothing sent anywhere.
  Scores are kept on the page only.

## How to wrap it for Google Play (Capacitor — recommended)

1. Install Node.js, then `npm install @capacitor/core @capacitor/cli`.
2. Make a project folder, copy `fps-game.html` to `www/index.html`
   and `manifest.json` to `www/manifest.json`.
   **Note:** the manifest `start_url` is `./fps-game.html` in this
   folder; in the `www/` copy change it to `./index.html`.
3. `npx cap init "Ned Kelly: Future Killer" au.com.garland.nedkelly`
4. `npx cap add android`
5. `npx cap sync`
6. Test on a real Android phone: `npx cap run android` — play all
   5 waves, check every button (Menu / Play / How to play / Score,
   FIRE, Reload, Pause, Restart, D-pad, Back to Home), check sound
   on/off and screen rotation.
7. Build a signed Android App Bundle (`.aab`) in Android Studio.
   Store version starts at **1.0.0 (versionCode 1)** for Google Play,
   even though the web version is v1.8.0 — note the difference in the
   Play Console release notes.
8. Upload the `.aab` to Play Console, complete the listing
   (see `APP_STORE_LISTING.md`), privacy policy, content rating and
   data safety, then run a closed test before production.

## What Joel needs to do / pay

- **Google Play developer account: US$25 one-off**, paid by Joel
  himself to Google, in his own name, with his own card. No one else
  can create or pay for this for him.
- Identity verification as Google asks on screen.
- A developer to wrap, test on a real phone, build the signed `.aab`
  and fix review feedback (or follow the steps above himself).
- Google may require a closed test (at least 12 testers for 14 days
  for new personal accounts — check current Play policy at
  submission time).

## Store assets — icons DONE, screenshots still needed

- ✅ Icon 512×512 (store icon, RGB, no transparency) — `icon-512.png`, original art: neon iron helmet with visor slit, gold trim, "NK", gold ring on dark 2077 background. No Call of Duty / GTA branding.
- ✅ Icon 192×192 — `icon-192.png`, same art.
- ✅ Adaptive icon foreground — `adaptive-icon-foreground.png` (512×512, transparent, helmet inside the safe zone).
- ✅ Adaptive icon background — `adaptive-icon-background.png` (512×512, dark neon gradient).
- ✅ Feature graphic 1024×500 — `feature-graphic-1024x500.png`: "NED KELLY: FUTURE KILLER — 2077 • NEO-OUTBACK CITY — US$2.99 • One-off".
- All five files are verified as valid PNGs at the correct sizes. `manifest.json` points to `icon-192.png` and `icon-512.png` (any + maskable), which now exist.
- ❌ At least 2 real phone screenshots of the actual wrapped game (Menu, Play, Score) — taken on a real phone **after** wrapping. No mock-ups, no screenshots of other games. **This is the one asset still missing.**
- Privacy policy URL — use `PRIVACY.md` in this folder, hosted on the Xgo online hub / GitHub Pages, and paste that URL in Play Console. Policy text is ready ("collects nothing").
- Content rating questionnaire — complete honestly: no violence beyond cartoon robot tagging, no blood/gore, no gambling, no in-app purchases in the proposed version.

## Apple App Store — later, not now

Apple charges US$99/year and is likely to reject a plain wrapped
website under its minimum-functionality rule. Do **not** pay Apple
until the Google Play version is selling and a Mac + Xcode developer
can add a real native feature. Google Play first.

## Checklist before submitting

- [ ] Developer account created by Joel (US$25 paid)
- [ ] App wrapped with Capacitor, tested on a real Android phone,
      every button works, all 5 waves playable
- [x] Icon 512×512, icon 192×192, adaptive foreground/background,
      feature graphic 1024×500 — all created, original art, verified
- [ ] Real phone screenshots (Menu, Play, Score) taken after wrapping
- [ ] Privacy policy hosted and URL linked
- [ ] Store listing proofread — final name "Ned Kelly: Future Killer",
      package `au.com.garland.nedkelly`, price US$2.99, no fake claims
- [ ] Content rating + data safety completed (collects no data)
- [ ] Signed `.aab` built, version 1.0.0 / versionCode 1
- [ ] Closed test run before production
