# Neo Social — Fully Offline Social App (Android Studio Project)

## Ano ito
Isang Android app (Kotlin + Jetpack Compose + Room) na **100% offline** —
walang internet permission, walang server, walang totoong Gmail OAuth.
Lahat ng data (accounts, posts, ban list, Neo status) ay naka-save lokal
sa SQLite database ng device gamit ang Room.

## Mahalagang paalala tungkol sa scope
Dahil literal na "walang internet kahit paano" ang hiling, hindi posible
ang **totoong** Gmail login (kailangan noon ng koneksyon sa Google) at
hindi rin posible ang totoong multi-device na social network (kailangan
noon ng shared server para makita ng lahat ang parehong data). Ito ang mga
compromise na ginawa:

- **"Continue with Gmail"** → naging local form na lang na nagtatanong ng
  email address mo; hindi ito ni-ve-verify sa Google, save lang lokal.
- **Ibang users sa feed** → naka-seed na demo/fake accounts sa unang
  pagbukas ng app (`juanchi`, `mariaclara`) para may laman agad ang feed.
  Kung gagawa ka ng bagong account gamit ang "Sign Up", ikaw lang at ang
  mga demo account ang magkikita sa isa't isa sa **parehong device** —
  walang paraan makipag-usap sa ibang tunay na device nang walang server.

## Mga Features

**Core**
- Login/Signup (any username works — dynamic lookup, hindi naka-fixed sa demo accounts lang)
- Feed na may posts, edit/delete (sarili mo lang, admin makaka-delete ng kahit sino)
- Repost
- Hashtag (#) at mention (@) highlighting sa mga posts

**Social**
- **Add Friend** — hanapin ang kahit sinong user (Search tab), mag-send ng friend request, tanggapin/tanggihan sa Friends tab
- Comments na may nested replies
- Reactions: Like / Love / Haha / Wow (isa lang bawat user kada post, pwedeng palitan)
- Notifications tab (friend requests, accepted requests, comments)
- Search users at posts

**Neo (katumbas ng Discord Nitro) — 2 tiers**
- Tier 1 (Neo): animated RGB username, umiikot na ring sa avatar, animated GIF na pfp/background
- Tier 2 (Neo+): parehong effects plus extra badge (✨✨)
- Custom profile banner (Neo-only)
- Ang developer/admin lang ang makakapagbigay ng tier — walang in-app purchase

**Admin / Moderation (developer account lang)**
- Ban — permanent o timed (1 oras / 1 araw / 1 linggo)
- Mute — di makapag-post/comment/react pero pwede pa mag-login
- Strike system — 3 strikes = automatic 24-hour ban
- Grant/revoke Neo tier bawat user
- Delete kahit sinong post/comment
- Activity Log — buong audit trail ng lahat ng ginawang admin actions

**Quality of life**
- Dark mode toggle (sa Profile tab)

## Idinagdag na, pero pinasimple para sa scope na ito
Dahil ang laki ng buong listahan ng hiniling, ito yung mga isinama pero
pinasimple, at yung mga hindi pa isinama:
- **Reactions** — one-reaction-per-user (parang totoong FB), hindi multi-reaction
- **Strike auto-ban** — 24 hours, pwede i-edit sa `AppRepository.addStrike()`

## Hindi pa isinama (susunod na round kung gusto mo)
Masyadong malaki kung isasabay lahat sa isang pagkakataon nang maayos:
- **Stories/status na nawawala after 24h** — kailangan ng bagong screen + cleanup logic
- **Group chat / Pages / Community feature** — kailangan ng bagong data model
- **Animated chat bubbles** — walang DM/messaging system pa; kailangang gawin muna yun
- **Export/backup ng database** — para ma-share ang data sa ibang device


```
Username: developer
Password: changeme123
```
**PALITAN MO ITO** sa `app/src/main/java/com/neo/socialapp/data/AppDatabase.kt`
(`DEV_USERNAME` at `DEV_PASSWORD`) BAGO mo i-build ang final na APK, para
ikaw lang talaga ang may access sa Admin Panel.

Sa Admin Panel (makikita lang kapag naka-login bilang developer):
- **I-ban / I-unban** ang kahit sinong user
- **Bigyan o bawiin ang "Neo"** status ng kahit sinong user — walang
  in-app purchase, manual grant lang mula sa iyo

## Neo (katumbas ng Discord Nitro)
Kapag `isNeo = true` ang isang user:
- Animated **RGB/rainbow gradient** ang username nila kung saan man
  lumabas (feed, profile)
- Umiikot na RGB ring sa paligid ng profile picture nila
- Pwede silang mag-set ng **animated (.gif) na profile picture** at
  **animated (.gif) na background** sa profile — lokal na file lang mula
  sa gallery, gumagana kahit walang internet gamit ang Coil GIF decoder

## Paano buksan at i-build
1. I-download at i-unzip ang project
2. Buksan sa **Android Studio** (Hedgehog o mas bago) → "Open" → piliin
   yung `NeoSocial` folder
3. Hintayin mag-sync ang Gradle (kukunin nito ang mga library mula sa
   Google/Maven Central habang nagbi-build ka sa computer — normal lang
   ito at hindi nangangahulugang naka-internet ang *app* pagkatapos
   ma-build; ang **APK mismo** ay walang runtime network calls)
4. Palitan muna ang `DEV_USERNAME` / `DEV_PASSWORD` (see above)
5. Run: **Build → Build Bundle(s)/APK(s) → Build APK(s)**
6. Makikita ang APK sa `app/build/outputs/apk/debug/app-debug.apk`
7. I-transfer sa phone mo at i-install (i-enable ang "Install from Unknown
   Sources" kung kailangan)

## Project structure
```
app/src/main/java/com/neo/socialapp/
  data/            Room entities (User, Post, Friendship, Comment, PostReaction,
                    NotificationItem, ModerationLog) + DAOs + AppDatabase (seed data)
  repository/       AppRepository - lahat ng business logic
  ui/               Login, Register, Feed, Search, Friends, Notifications, Profile, Admin
  ui/components/    RgbAnimatedText.kt, AnimatedAvatar.kt (yung mga Neo cosmetics)
  MainActivity.kt   Navigation (bottom bar) / entry point / dark mode state
```

## Mga susunod na pwedeng idagdag (hindi pa kasama dito)
- Stories/24h status
- Group chat / Pages / Community feature
- Direct messages + animated chat bubbles
- Export/import ng database para "ma-share" ang data sa ibang device
  (manual file transfer, hindi real-time sync)
