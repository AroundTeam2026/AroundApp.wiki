# Around

> Around is an Android app built for the EPFL Software Enterprise (SwEnt) course.

Around turns local discovery into a game: venues post quests with rewards, and explorers find them on a live map, team up with companions and try completing the quests by visiting venues.

Going out tends to default to the same few places, and newcomers to a city, like international students, have neither the local knowledge nor the friends to try somewhere new. Review apps keep pushing the already-popular venues, while small venues struggle to reach the people who are actually looking for something new. Around connects the two: venues (restaurants, cafés, bars) publish short quests tied to their premises, such as coming with a group of six or finding a character hidden in the venue, each with a reward only that venue can give. An explorer spots a quest on the live map, picks it up alone or teams up with companions, completes it on site with GPS check-in and photo proof, then claims the reward and climbs the city and friend leaderboards.

---

## 📐 Design — Figma

- **[Figma project – version "M1"](https://www.figma.com/design/9pGpEFlBRBh49Ye6iesVF3/Around-App-Wireframes?version-id=2410652126012934418&node-id=95-19&t=yxMREPfpgeKiEY0F-0)**
  Wireframes, mockups, and the links between mockup screens. Figma asks you to sign in to open a saved version; anyone with the link can view the file.

## 🏗️ Architecture

![Around architecture diagram](https://raw.githubusercontent.com/AroundTeam2026/AroundApp/main/docs/architecture/around-architecture-diagram.png)

Around follows **MVVM**. Jetpack Compose screens observe ViewModel `StateFlow`s, ViewModels call repositories, and repositories talk to Firebase, Google Play services and Android. After login, a role gate opens one of two apps, **Explorer** or **Venue**, each with its own bottom navigation and ViewModels. Repositories are split into shared, Explorer-only and Venue-only. In the diagram, solid boxes and arrows are built; grey dashed ones are planned.

- **Source file (draw.io):** [`docs/architecture/around-architecture-diagram-editable.drawio`](https://github.com/AroundTeam2026/AroundApp/blob/main/docs/architecture/around-architecture-diagram-editable.drawio)
- **Last updated:** Sprint 2

| Layer | Built | Planned |
|---|---|---|
| **View** (Jetpack Compose) | **Login and role gate:** sign-in (email, Google), registration with role choice · **Explorer app** (tabs: Quests, Map, Profile): map with quest and venue pins, nearby quest pager, filters and location banner; venue page with quest detail sheet; profile with sign-out · **Venue app** (tabs: Dashboard, Quests, Profile): venue setup (name, then area on a map with address search); create-quest form with rewards and radius map; profile with sign-out | **Explorer:** quest list (the Quests tab is a "Coming soon" stub), companion queue, party chat, ranked matches, reservation, proof, result, my quests, offline queue, leaderboard, friends, posts, rank rewards · **Venue:** dashboard (stub), venue's quest list and editing, slot settings, reservation inbox, upcoming visits, review queue, past reviews, completion stats, ratings, business profile · Push receiver (`FirebaseMessagingService`) |
| **ViewModel** (`StateFlow`) | **Shared:** AuthViewModel, SessionViewModel, RoleRoutingViewModel, ProfileViewModel · **Explorer:** MapViewModel, VenuePageViewModel · **Venue:** VenueEntryViewModel, VenueInitializationViewModel, VenueAreaViewModel, CreateQuestViewModel | **Explorer:** QuestListVM, RatingVM, QueueVM, ChatVM, ReserveVM, ProofVM, MyQuestsVM, RankVM, FriendsVM · **Venue:** DashboardVM, InboxVM, ReviewVM, StatsVM, BusinessProfileVM |
| **Model** (repositories) | **Shared:** AuthRepository, UserRepository, ProfileSetup and PendingRoleStore, QuestRepository, VenueRepository, LocationRepository, ReservationRepository (no screen uses it yet) · **Venue only:** AddressSearchRepository | **Shared:** CompletionRepo · **Explorer only:** RouteRepo, PartyRepo, ChatRepo, RatingRepo, PostRepo, RankRepo · **Venue only:** StatsRepo · **Offline worker** (WorkManager): queues proof and post photo uploads |
| **Services** (Firebase, Google, Android) | Firebase Auth (email, Google) · Firestore (users, venues, quests, reservations; offline cache; role-based rules v2) · Google Maps SDK · Fused location provider (GPS) · Android Geocoder · SharedPreferences · Credential Manager (Google ID token) | Cloud Storage (photos, proof images) · Cloud Functions (points, GPS check, image moderation, post reports, queue matching, ranked results, expiry, rating stats) · FCM (push) · walking routes |

**Key flows**
- **Two deliberate exceptions to View → ViewModel → repository:** map screens (explorer map, venue area, quest radius) draw with the Maps SDK directly, and their state lives in their ViewModels. The login screen opens Credential Manager's Google account chooser and passes only the ID token to `AuthViewModel`, so the ViewModel never imports Credential Manager or Firebase.
- **Roles:** the account type chosen at registration waits in `PendingRoleStore` until `ProfileSetup` saves it to `users/{uid}`. The role is write-once, and Firestore rules v2 check it on venue, quest and reservation writes.
- **Location (sensor):** `LocationRepository` reads the device's current location from the fused location provider. The explorer map uses it to frame nearby quests, and venue setup uses it to frame the venue's area.
- **Offline:** Firestore's offline cache keeps quests and profiles readable. *Planned:* photo uploads for proofs and posts wait in a local WorkManager queue and sync when the connection returns.
- **Server-side logic (planned):** Cloud Functions run when Firestore or Storage data changes. They check GPS proofs, moderate images, award points and update rankings, so clients can't fake results.

## 📱 APK — M1

- **[GitHub Actions run with the M1 APK](https://github.com/AroundTeam2026/AroundApp/actions/runs/38728712871)**: the `around-v0.1.1` artifact, built from the `M1` branch. Downloading an artifact needs a GitHub account; unzip it to get the APK.
- **[Release v0.1.1](https://github.com/AroundTeam2026/AroundApp/releases/tag/v0.1.1)**: the same APK as a direct download, no account needed.

Install it on an Android 9+ phone by opening the APK and allowing installs from your browser or file manager.

**Creating a venue account:** on the "Create account" screen, fill in the email and both password fields first, then tap **"Signing up a business? Create a venue account"** instead of **Create account**. The venue link submits the same form, it doesn't open a separate one (to be reworked in S3, #245).

## 📋 Scrum

- **[Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8)**: user stories ordered by priority, with the most important at the top.
- **[Sprint Backlog – S3](https://github.com/orgs/AroundTeam2026/projects/1/views/7)**: tasks broken down from user stories, each with an estimate, a priority, and an assignee.
- **[User research](User-research)**: what venues and explorers told us, and what it changes in the plan.

## 👥 Team

| Name | GitHub |
|---|---|
| Vali Gadayev | [@valigadayev-lgtm](https://github.com/valigadayev-lgtm) |
| Jiayi Zhang | [@jiayizhngepfl](https://github.com/jiayizhngepfl) |
| Zineb Elbaakili | [@zaynab79i](https://github.com/zaynab79i) |
| Ece Tosun | [@ecetos](https://github.com/ecetos) |
| Yigit Yildiz | [@yeet-yildiz](https://github.com/yeet-yildiz) |
| Ferit Hatip | [@ferido1510](https://github.com/ferido1510) |
| Alisher Ortikov | [@mcpeblocker](https://github.com/mcpeblocker) |

### Scrum roles by sprint

Each sprint, the previous Product Owner becomes Scrum Master and a new Product Owner is picked, volunteers first. Everyone else is a developer, and so are the PO and SM.

| Sprint | Dates | Product Owner | Scrum Master |
|---|---|---|---|
| S1 | 2–9 Oct | Vali Gadayev | Jiayi Zhang |
| S2 | 9–16 Oct | Ferit Hatip | Vali Gadayev |
| S3 | 16–30 Oct | Alisher Ortikov | Ferit Hatip |

## 🔗 Links

- [Repository](https://github.com/AroundTeam2026/AroundApp)
- [CI / Actions](https://github.com/AroundTeam2026/AroundApp/actions)
- [Releases (APKs)](https://github.com/AroundTeam2026/AroundApp/releases)
- [SonarCloud](https://sonarcloud.io/project/overview?id=AroundTeam2026_AroundApp)