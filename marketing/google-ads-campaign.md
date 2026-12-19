# Google Ads launch campaign (evergreen, iOS + Android)

Drafted 19 December 2026. Replaces the Christmas draft (`2026-12-christmas-google-ads.md`, docs PR 2): Courtney asked for a generic campaign with no seasonal theme, to start once the iOS app is live on the App Store (submitted for review 19 Dec, version 1.3.2).

Product: **Build My Club** (Android package and iOS bundle `com.buildmyclub`, site buildmyclub.co.uk).

The pitch, in one line: *You're the owner. Start a football club in a real town and take it to the top.*

Assets for every ad below are captured with the shot list in [`assets/README.md`](assets/README.md).

## 1. What the ads can promise (checked in wunderkind-app `master`)

| Feature | How it actually works | Ad-safe wording |
|---|---|---|
| Quick start | On first launch QUICK START picks owner and club; you open a 12-card club pack (owner, club, town, stadium, training, medical, scouting, 4 staff, squad) while the world builds. Needs `quickStartEnabled` ticked in prod Game Config. | "Play in about a minute", "Open your club pack" |
| Club setup | Pick a country and a real town, buy a plot, fund the club, choose kit and badge, hire setup staff, choose a starter squad. | "Found your club in a real town", "Design your kit and badge" |
| Matches | Weekly fixtures through a league pyramid; match day, results, league table. | "Every match counts", "Climb the pyramid" |
| Tournament cards | Card packs owned by the owner account, earned in saves or bought in the hub shop with **in-game owner money only**. Played when entering a hub cup; counter cards cancel the rival's. **Hub cups only, never league.** | "Play bonus cards in cups", "Counter your rival's cards" |
| Key staff | Director of Football, Chairman, Facility Manager, Manager, plus a Personal Assistant who gives advice. Staff have relationships and opinions. | "Hire your DoF and manager", "Staff with opinions" |
| Transfers | DoF shortlists and signs players inside its budget; contract talks and promises. | "Sign the next wonderkid", "Negotiate contracts" |
| Plot and stadium | Own a plot in a real town; build stadium, training, medical and scouting sites level by level. | "Build your ground", "Own a plot" |
| Owner profile + Share & Earn | Public owner profile and club page on the website; picture cards shared from the app. | "Show off your club" |
| Finances | Balance-based budgets, development % stepper, role budgets for DoF / Chairman / Facility Manager, investors buying stakes. | "Set the budget", "Bring in investors" |

Must **not** say: that cards work in league games; that cards, packs or anything costs real money; any real club, league, competition or player name; competitor game names; "free" unless the listing stays free with no paid extras (true today: no in-app purchases).

## 2. Before switching ads on

1. **iOS live** on the App Store (manual release after Apple approves).
2. **`quickStartEnabled` ticked** in prod Game Config. If not, drop the lines marked **[QS]**.
3. **Store listings refreshed** on both stores with the new screenshots and preview videos (section 7).
4. **Google Play linked** to Google Ads (Tools > Data manager > Google Play) so Android installs count as conversions.
5. **iOS conversion tracking.** iOS App campaigns need an in-app conversion source (Firebase / Google Analytics for Firebase or an app attribution partner); the app only has Amplitude today. Until one is added, run the iOS App campaign on "first open" only if Google Ads offers it for the linked App Store app, otherwise send iPhone users through the Search campaign to the App Store link. Confirm in Google Ads when creating the campaign.

## 3. Campaign structure and budget

| Campaign | Type | Goal | Daily budget |
|---|---|---|---|
| BMC – Android installs | App campaign (installs), Android | Installs | **£10** |
| BMC – iOS installs | App campaign (installs), iOS | Installs | **£10** (only once tracking works, see 2.5) |
| BMC – Search | Search, Responsive Search Ads | Clicks to the store for the user's device | **£5** |

- App campaigns are one per operating system, so Android and iOS are separate.
- Run with no end date; review after 7 and 14 days.
- App campaigns: **Maximise conversions** for the first 7 days, then a target CPI near what they found.
- Search: **Maximise clicks**, max CPC **£0.40**. Mobile devices only. Two ads: one with the Google Play link (Android), one with the App Store link (iOS), split by operating system targeting or by using the website link that detects the device.
- Locations: **United Kingdom + Ireland**, English. Add other countries only once their store listing is translated.
- Age 18+ (owner and finance theme).

## 4. App campaign text assets

Up to 5 headlines (30 chars) and 5 descriptions (90 chars). Each must stand alone. Same text for Android and iOS.

**Headlines**

| # | Text | Chars |
|---|---|---|
| 1 | Own a Football Club | 19 |
| 2 | Open Your Club Pack **[QS]** | 19 |
| 3 | Play Bonus Cards in Cup Ties | 28 |
| 4 | Build Your Ground From Scratch | 30 |
| 5 | Start at the Bottom. Rise. | 26 |

Without quick start, #2 becomes **"Found a Club in a Real Town"** (27).

**Descriptions**

| # | Text | Chars |
|---|---|---|
| 1 | Open your club pack and play in about a minute. Owner, club, staff and squad inside. **[QS]** | 84 |
| 2 | Play Giant Killer, Fresh Legs or Team Talk to swing a cup tie. Counter your rival's cards. | 90 |
| 3 | You're the owner. Set the budget, hire the staff and climb the football pyramid. | 80 |
| 4 | Buy a plot in a real town, then build your stadium, training ground and scouting network. | 89 |
| 5 | Your DoF signs the players, your chairman guards the reserves. You make the big calls. | 86 |

Without quick start, #1 becomes **"Found your club in a small town, build the ground and take it up the leagues."** (77).

**Images and video** (sizes and the shots they come from are in the shot list)

- Images, up to 20: 1:1 **1200×1200**, 1.91:1 **1200×628**, 4:5 **1200×1500** (JPG/PNG, max 5 MB). One set per feature.
- Video, on YouTube (unlisted is fine): **portrait 9:16** first, then square and landscape. 15 s and 30 s cuts.
  - 15 s "Own a club": quick start pack rip → dashboard → match result → promotion.
  - 15 s "Cards": open pack → pick cards on cup entry → result with both sides' cards revealed.
  - 30 s "Build it": town and plot → stadium levels → hire DoF → signing → league table → promotion.

## 5. Search campaign

**Ad group A – Football manager games**

Headlines (30 max):

| # | Headline | Chars |
|---|---|---|
| 1 | Build My Club | 13 |
| 2 | Own a Football Club | 19 |
| 3 | Football Club Owner Game | 24 |
| 4 | Start at the Bottom Tier | 24 |
| 5 | Build Your Stadium | 18 |
| 6 | Hire Your Manager and DoF | 25 |
| 7 | Sign the Next Wonderkid | 23 |
| 8 | Tournament Card Packs | 21 |
| 9 | Play Bonus Cards in Cups | 24 |
| 10 | Play in About a Minute **[QS]** | 22 |
| 11 | Open Your Club Pack **[QS]** | 19 |
| 12 | Plays Offline Too | 17 |
| 13 | Bring In Investors | 18 |
| 14 | On iPhone and Android | 21 |
| 15 | Real Towns, Real Pyramids | 25 |

Pin headline 1 to position 1.

Descriptions (90 max):

| # | Text | Chars |
|---|---|---|
| 1 | You're the owner. Set budgets, hire staff, build grounds and climb the football pyramid. | 88 |
| 2 | Rip open card packs and play Giant Killer or Team Talk in cup ties. Cards never cost cash. | 90 |
| 3 | Buy a plot in a real town and grow a club from the lowest league to the very top. | 81 |
| 4 | Quick start: open your club pack and kick off in about a minute. No setup screens. **[QS]** | 82 |

Without quick start, #4 becomes **"Start in a small town in the lowest league and turn your club into champions."** (77).

Display path: `buildmyclub.co.uk/` **Own-A-Club**.

**Ad group B – Card pack football games** (small test): same ads, headlines 8 and 9 pinned to position 1.

**Keywords** (phrase match)

- A: "football manager game", "football club owner game", "football management game", "soccer manager game", "football chairman game", "run a football club game", "build a football club", "football manager offline", "football manager mobile", "football manager iphone", "football manager android".
- B: "football card game", "football card pack game", "football cards app", "football pack opening game".
- Negatives: fifa, ea fc, fc 26, fc 27, ultimate team, fut, panini, topps, match attax, football manager 2026, football manager 2027, fm26, fm27, sports interactive, sega, pc, steam, xbox, playstation, ps5, switch, free coins, hack, cheat, jobs, course, degree, betting, fantasy premier league, fpl.
- Never bid on competitor brand names or real club or league names.

**Assets:** sitelinks "Tournament cards", "Quick start", "Get it on iPhone", "Get it on Android"; callouts "No setup needed", "Plays offline", "No real-money packs", "Real towns", "iPhone and Android".

## 6. Audiences

- App campaigns: Google targets; feed it strong image and video variety.
- Search (observation only): in-market "Video games > Sports games", affinity "Sports fans > Football fans", "Mobile gamers". +20% bid on any that beat average after a week.

## 7. Store listings

**Google Play short description (80 max)**

> Own a football club. Build your ground, play cup cards and climb the leagues.

(77 characters.)

**App Store subtitle (30 max):** "Own your football club" (22). **Promotional text** (170 max):

> Start a club in a real town, build your ground, hire your staff and play bonus cards in cups. You're the owner.

**Screenshot order (both stores):** 1 quick start pack (or dashboard if QS is off), 2 match day / result, 3 cup card reveal, 4 stadium build, 5 staff (DoF / PA advice), 6 transfer signing, 7 season end promotion, 8 budget screen. iOS allows up to 10, Play up to 8.

**Feature graphic (Play, 1024×500):** stadium sprite with the club pack bursting open, text "OWN YOUR CLUB".

**Preview videos:** App Store 15–30 s portrait 886×1920 (up to 3); Play one YouTube link (first 30 s autoplay).

## 8. Measuring it

- Google Ads: installs, cost per install by OS, Search CTR.
- Amplitude (project 844407, `app_variant` production): new logins → Club Created → Start Game Finished → first finished week; Card Pack Reveal Done. Split by platform.
- After 7 days pause assets rated "Low"; move budget toward the campaign with the cheaper cost per first finished week, not per install.
- Later: add Firebase so both App campaigns can bid on "finished first week" instead of installs.
