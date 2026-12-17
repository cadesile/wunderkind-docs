# Christmas Google Ads campaign (draft)

Drafted 17 December 2026 for a launch on Monday 21 December 2026. Product: **Build My Club** (Android package `com.buildmyclub`, site buildmyclub.co.uk).

The pitch, in one line: *Own a football club this Christmas. Open your club pack, enter festive cups, and play your cards.*

## 1. What the ads can promise (checked in wunderkind-app, development branch)

| Feature | How it actually works | Ad-safe wording |
|---|---|---|
| Christmas theme | Snow on the club dashboard, Santa hat on the badge, fairy lights under the header, a blizzard on match day, festive hub, splash and login. Runs on the device's local date, controlled by Game Config `christmasThemeEnabled` + `christmasThemeFrom` / `christmasThemeTo`. | "Snow on your pitch", "a festive club", "Christmas match days" |
| Tournament cards | Bonus card packs owned by your owner account and used from any save. Low / Mid / High packs are earned in your saves (finish a season, hit the board's mandate, beat it) or bought in the hub shop with **in-game owner money** (never real money). Pick cards when you enter a hub cup; 14 effects such as Giant Killer, Fresh Legs, Team Talk, Prize Boost, Fee Back; counter cards cancel the other side's. Cards stay hidden until the result, then both sides' cards and verdicts show. **Hub cups only, not league mode.** | "Play bonus cards in cups", "Rip open card packs", "Counter your rival's cards" |
| Quick start | On first launch, QUICK START picks your owner and club for you. You open a 12-card club pack (owner, club, home town, stadium, training, medical, scouting, 4 staff, squad) while your world builds, then CONTINUE TO MY CLUB. No setup screens. Controlled by Game Config `quickStartEnabled`. | "Play in about a minute", "No setup: just open your club pack" |
| Core game | Found a club at the bottom of a real league pyramid, set budgets, hire a Director of Football, Chairman, Facilities Manager and Manager, build grounds, rise through the tiers. Works offline (cups need a connection). | "Start at the bottom, build to the top", "You're the owner" |

Things the ads must **not** say: that cards work in league games; that cards or packs cost real money; any real club, league or player name; "free" unless the store listing is free with no paid extras (true today: there are no in-app purchases in the app).

## 2. Before switching ads on (must all be true by Monday)

1. **Tournament cards on production.** Today they are on dev only (target live weekend 19–20 Dec). Prod `master` is at `a03fc8f` without them.
2. **Quick start on production and `quickStartEnabled` ticked** in prod Game Config. Today it is dev only and the code default is off. If it isn't live by Monday, drop every quick-start line (marked **[QS]** below).
3. **Christmas theme dates.** The default is Christmas Day only (`12-25` to `12-25`). For ads that promise snow from 21 Dec, set prod Game Config **Christmas theme From `12-21`, To `01-03`** (or whatever window you pick). Otherwise people install on the 21st and see no snow.
4. **Store listing refreshed** (section 7) with Christmas screenshots and the cards feature.
5. Google Play Console linked to Google Ads (Tools > Data manager > Google Play) so installs count as conversions automatically.

## 3. Campaign structure and budget

| Campaign | Type | Goal | Daily budget | Dates |
|---|---|---|---|---|
| BMC – Xmas – Android installs | App campaign (App installs), Android | Installs (Google Play first opens) | **£10** | 21 Dec – 4 Jan |
| BMC – Xmas – Search | Search, Responsive Search Ads | Clicks to Play Store / site | **£5** | 21 Dec – 4 Jan |

- Total cap about **£225** over 15 days. Hobby-sized: enough to learn cost per install without risk.
- App campaign: start with **Maximise conversions** (no target CPI) for the first 7 days, then set a target CPI near what it found (UK football games often land around £0.50–£1.50; treat as a guess until data comes in).
- Search: **Maximise clicks** with a max CPC cap of **£0.40**.
- Locations: **United Kingdom + Ireland** first (England is the flagship country, Scotland is in the game). Language English. Add Spain/Italy later only if the store listing is translated.
- Christmas Day and Boxing Day are big app-install days (new phones). Consider **+50% budget on 25–26 Dec** (manual bump).
- Later step: add Firebase Analytics (the app has Amplitude only) so Google Ads can bid for players who finish their first week, not just installs.

## 4. App campaign text assets

App campaigns take up to 5 headlines (30 characters) and 5 descriptions (90 characters). Google mixes them, so each must stand alone.

**Headlines (30 max)**

| # | Text | Chars |
|---|---|---|
| 1 | Own a Football Club This Xmas | 29 |
| 2 | Rip Open Your Club Pack **[QS]** | 23 |
| 3 | Play Bonus Cards in Cup Ties | 28 |
| 4 | Snow on Your Pitch at Xmas | 26 |
| 5 | Start at the Bottom. Rise. | 26 |

Without quick start, swap #2 for **"Build a Club From Nothing"** (25).

**Descriptions (90 max)**

| # | Text | Chars |
|---|---|---|
| 1 | Open your club pack and play in about a minute. Owner, club, staff and squad all inside. **[QS]** | 88 |
| 2 | New tournament cards: play Giant Killer, Fresh Legs or Team Talk to swing a cup tie. | 84 |
| 3 | Snow on the pitch, a Santa hat on your badge and blizzard match days all Christmas. | 83 |
| 4 | You're the owner. Set the budget, hire the staff and climb the football pyramid. | 80 |
| 5 | Earn card packs as your club plays, then counter your rivals' cards in festive cups. | 84 |

Without quick start, swap description #1 for **"Found your club in a small town, build the ground and take it up the leagues."** (77).

**Images and video (to make)**

- Landscape 1200×628 and square 1200×1200: festive dashboard (snow caps, Santa hat badge, fairy lights); the foil pack being ripped; the card tray with Giant Killer / Team Talk faces; match day blizzard.
- Portrait 1080×1920: the quick start pack reveal, 12 cards fanning into the grid.
- Video, 15 s portrait, if possible: tap QUICK START → rip pack → cards flip → snowy dashboard → cup tie with cards revealed post-match. A screen recording from a dev build with Christmas preview on (CHECKS > PREVIEW CHRISTMAS THEME) is fine.

## 5. Search campaign

**Ad group A – Football manager games** (main)

Responsive Search Ad, 15 headlines (30 max):

| # | Headline | Chars |
|---|---|---|
| 1 | Build My Club | 13 |
| 2 | Own a Football Club | 19 |
| 3 | Football Club Owner Game | 24 |
| 4 | Christmas Football Manager | 26 |
| 5 | Snow on Your Pitch This Xmas | 28 |
| 6 | New: Tournament Card Packs | 26 |
| 7 | Play Bonus Cards in Cups | 24 |
| 8 | Counter Your Rival's Cards | 26 |
| 9 | Play in About a Minute **[QS]** | 22 |
| 10 | Open Your Club Pack **[QS]** | 19 |
| 11 | Start at the Bottom Tier | 24 |
| 12 | Hire Your Manager and DoF | 25 |
| 13 | Build Your Stadium | 18 |
| 14 | Plays Offline Too | 17 |
| 15 | Get It on Google Play | 21 |

Pin headline 1 to position 1. Leave the rest unpinned.

Descriptions (4, 90 max):

| # | Text | Chars |
|---|---|---|
| 1 | You're the owner. Set budgets, hire staff, build grounds and climb the football pyramid. | 88 |
| 2 | New tournament cards: rip open packs and play Giant Killer or Team Talk in cup ties. | 84 |
| 3 | A festive club this Christmas: snow on the pitch, a Santa hat on your badge. | 76 |
| 4 | Quick start: open your club pack and kick off in about a minute. No setup screens. **[QS]** | 82 |

Without quick start, swap #4 for **"Start in a small town in the lowest league and turn your club into champions."** (77).

Display path: `buildmyclub.co.uk/` **Christmas** / **Cards**.

**Ad group B – Card pack football games** (small test)

Same ads, with headlines 6, 7 and 8 pinned to position 1.

**Keyword themes** (phrase match)

- Group A: "football manager game", "football club owner game", "football management game", "soccer manager game", "football chairman game", "run a football club game", "build a football club", "football manager offline", "football manager mobile", "football manager android", "christmas football game".
- Group B: "football card game", "football card pack game", "football cards app", "football pack opening game".
- **Negative keywords:** fifa, ea fc, fc 26, fc 27, ultimate team, fut, panini, topps, match attax, football manager 2026, football manager 2027, fm26, fm27, sports interactive, sega, pc, steam, xbox, playstation, ps5, switch, free coins, hack, cheat, jobs, course, degree, betting, fantasy premier league, fpl.
- Do **not** bid on competitor brand names (e.g. "Football Manager", "Top Eleven") or on real club or league names. It costs more, can trip trademark rules, and those players expect licensed content the game doesn't have.

**Assets:** sitelinks "Tournament cards", "Quick start", "Christmas update", "Get it on Google Play"; callouts "No setup needed", "Plays offline", "No real-money packs", "Real league pyramids".

## 6. Audiences

- **App campaign:** Google decides targeting. Give it the strongest signals: the festive images and video above, and later an in-app event.
- **Search (observation, no restriction):** in-market "Video games > Sports games", affinity "Sports fans > Football fans", "Mobile gamers". Raise bids +20% on any that beat the average after a week.
- Age 18+ in both campaigns (owner and finance theme; keeps clear of child-directed ad rules).
- Device: mobile only for Search (the game is a phone app). Exclude iOS from Search until there is an App Store listing to send iPhone users to.

## 7. Store listing and site lines to update

**Google Play short description (80 max)**

> Own a football club this Christmas. Open card packs, enter cups, climb leagues.

(79 characters. Doesn't depend on quick start.)

**Full description, new opening paragraph** (put at the top, keep the rest)

> **NEW FOR CHRISTMAS**
> ❄ Snow on your pitch, a Santa hat on your badge and blizzard match days all through the holidays.
> 🃏 Tournament cards: earn card packs as your club plays, then pick your cards when you enter a cup. Giant Killer, Fresh Legs, Team Talk, Prize Boost and more, and counter cards to cancel your rival's. Cards are used in cups only and are never sold for real money.
> ⚡ Quick start: no setup screens. Open your club pack (owner, club, town, grounds, staff and squad) and you're playing in about a minute. **[QS]**

**Release notes ("What's new", 500 max)**

> Merry Christmas from Build My Club!
> - Christmas theme: snow on your club, a Santa hat on your badge and blizzard match days.
> - Tournament cards: earn or buy card packs with your owner money and play them in hub cups.
> - Quick start: open your club pack and play in about a minute. **[QS]**
> - Plus fixes and polish.

**Screenshots (first three slots for the season):** snowy dashboard; foil pack rip + card tray; cup tie result with both sides' cards revealed. Quick start pack grid fourth if it is live.

**Feature graphic (1024×500):** foil pack bursting open over the snowy stadium sprite, text "OWN A CLUB THIS CHRISTMAS".

**buildmyclub.co.uk homepage banner:** "Christmas is on the pitch. New tournament cards, snow on your club, and a club pack that gets you playing in a minute." Button: **Get it on Google Play**.

## 8. Measuring it

- Google Ads: installs, cost per install, Search CTR.
- Amplitude (project 844407, `app_variant` production): new guest logins → Club Created → Start Game Finished → first finished week; Card Pack Reveal Done; quick start usage. Compare 21 Dec–4 Jan with 1–13 Dec (30 guest logins, 12 first weeks finished).
- Review after 7 days: pause any asset Google rates "Low"; move budget toward whichever campaign has the cheaper cost per first finished week, not per install.

## 9. After Christmas

On **5 January**, swap the Christmas lines for evergreen ones (cards + quick start + "own a club") and reset the Play listing's first paragraph. Christmas-only lines: App headlines 1 and 4, description 3; Search headlines 4 and 5, description 3; sitelink "Christmas update"; path "Christmas"; Play release notes first two lines.
