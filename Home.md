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

Around follows **MVVM**. Jetpack Compose screens observe ViewModel `StateFlow`s, ViewModels call repositories, and repositories talk to Firebase, Google Play services and Android. After login, a role gate opens one of two apps, **Explorer** or **Venue**, each with its own bottom navigation and ViewModels. Repositories are grouped by feature area: Device, Account, Venues and quests, Reservations, and Completions. Each ViewModel lists the repositories it calls, with one arrow per area it depends on: blue from Explorer ViewModels, orange from Venue ViewModels, black from the shared ones.

In the diagram, solid boxes are built (end of Sprint 3), boxes with a dashed coloured outline are planned for Sprint 4 or in review, and grey dashed boxes are later backlog. PartyRepository and `party_user`, drawn as in review, were merged at the end of Sprint 3 ([#311](https://github.com/AroundTeam2026/AroundApp/pull/311), [#337](https://github.com/AroundTeam2026/AroundApp/pull/337)); the table below is up to date.

- **Source file (draw.io):** [`docs/architecture/around-architecture-diagram-editable.drawio`](https://github.com/AroundTeam2026/AroundApp/blob/main/docs/architecture/around-architecture-diagram-editable.drawio)
- **Last updated:** Sprint 3 ([#321](https://github.com/AroundTeam2026/AroundApp/pull/321))

| Layer | Built | Sprint 6 (planned) | Later |
|---|---|---|---|
| **View** (Jetpack Compose) | **Login and role gate:** sign-in (email, Google), registration with role choice; opens the Explorer or Venue app for the saved role · **Explorer app** (tabs: Quests, Map, Profile): accepted quests with their venue and proof status, cancel one; map with quest pins at the quest's own location, venue pins, nearby quest pager and filters; quest details to accept, cancel, see the party code and members, or leave; join a party by its code; completion screen (photo or answer, inside the unlock radius; send a new proof after a rejection); profile with picture, name and join date, set up the first time then edited, sign-out · **Venue app** (tabs: Dashboard, Quests, Profile): venue setup (name, then area on a map with address search); dashboard to approve or decline reservations with their party members, approved ones, proofs to review and the quest count; proof review (approve, or reject with a reason); create, edit or archive a quest (rewards, own location, radius map), a reserved quest keeps its rules; profile with sign-out | **Explorer:** a party member leaves from the Quests tab instead of cancelling the whole party's reservation ([#535](https://github.com/AroundTeam2026/AroundApp/issues/535)) · **Venue:** edit the venue's name, address, contact details and picture from its profile ([#454](https://github.com/AroundTeam2026/AroundApp/issues/454), [#457](https://github.com/AroundTeam2026/AroundApp/issues/457)); a banner on reserved quest edits ([#511](https://github.com/AroundTeam2026/AroundApp/issues/511)) | **Explorer:** companion queue, party chat, ranked matches, result screen, leaderboard, friends, posts, rank rewards; offline banner, cached map, disabled actions, photo upload queue · **Venue:** slot settings, past reviews, completion stats, ratings; offline banner, approve and decline disabled offline |
| **ViewModel** (`StateFlow`) | **Shared:** AuthViewModel, SessionViewModel, RoleRoutingViewModel, ProfileViewModel (sign-out) · **Explorer:** MapViewModel, VenuePageViewModel (accept, cancel, leave), OverviewViewModel (Quests tab, cancel), CompletionViewModel (send proof), JoinPartyViewModel (join by code), ProfileSetupViewModel (setup and edit) · **Venue:** VenueEntryViewModel, VenueInitializationViewModel, VenueAreaViewModel, CreateQuestViewModel (create, edit, reserved lock), VenueQuestsViewModel (Quests tab, archive), VenueDashboardViewModel (approve, decline), ReviewProofViewModel (approve, reject) | EditVenueViewModel ([#454](https://github.com/AroundTeam2026/AroundApp/issues/454), [#457](https://github.com/AroundTeam2026/AroundApp/issues/457)) · OverviewViewModel: a member leaves through `PartyRepository.withdraw` ([#535](https://github.com/AroundTeam2026/AroundApp/issues/535)) | **Explorer:** QueueVM, ChatVM, RatingVM, RankVM, FriendsVM · **Venue:** ReviewVM (past reviews), StatsVM · connectivity for offline states |
| **Model** (repositories) | **Device:** LocationRepository (current location, radius check), AddressSearchRepository, ConnectivityRepository (online or offline) · **Account:** AuthRepository, UserRepository (write-once role), UserPictureRepository (profile pictures), ProfileSetup and PendingRoleStore · **Venues and quests:** VenueRepository, QuestRepository (create, update, archive; the quest's own location, or else the venue's) · **Reservations:** ReservationRepository (find by code, party preview), PartyRepository (`party_user` memberships: join, withdraw, members) · **Completions:** CompletionRepository (submit, observe, approve or reject; a rejected proof can be sent again), ProofPhotoRepository (proof photos) | VenueRepository updates the venue's details and picture ([#454](https://github.com/AroundTeam2026/AroundApp/issues/454), [#457](https://github.com/AroundTeam2026/AroundApp/issues/457)) · rules: only the creator cancels, members withdraw ([#536](https://github.com/AroundTeam2026/AroundApp/issues/536)) | RouteRepo, ChatRepo, RatingRepo, PostRepo (posts, reports), RankRepo, StatsRepo on Firestore · an offline worker (WorkManager) that queues photo uploads |
| **Services** (Firebase, Google, Android) | Firebase Auth (email, Google) · Firestore (`users`, `venues`, `quests`, `reservations`, `party_user`, `party_codes`, `completions`; offline cache; rules v2 check roles, fields and status changes) · Cloud Storage (proof photos, user pictures; storage rules) · Google Maps SDK · Fused location provider (GPS) · Android Geocoder · Connectivity Manager · SharedPreferences · Credential Manager (Google ID token) | Venue pictures in Cloud Storage | Cloud Functions (points, GPS check, image moderation, matching, expiry) · FCM push · walking routes |

**Key flows**

- **Deliberate exceptions to View → ViewModel → repository:** map screens (explorer map, venue area, quest radius and location, quest details) draw with the Maps SDK directly, and their state lives in their ViewModels. The completion screen opens the camera and photo picker itself. The explorer's Profile tab gets `UserPictureRepository` to show and upload the picture. The login screen opens Credential Manager's Google account chooser and passes only the ID token to `AuthViewModel`, so the ViewModel never imports Credential Manager or Firebase.
- **Roles:** the account type chosen at registration waits in `PendingRoleStore` until `ProfileSetup` saves it to `users/{uid}`. The role is write-once, and Firestore rules v2 check it on venue, quest and reservation writes.
- **Reservations and parties:** accepting a quest creates a `PENDING` reservation in one batch with the explorer's `JOINED` membership in `party_user` and a `party_codes` document. Friends join the party with that code (the app checks the connection first) and see a preview of the quest before joining. Members are listed on the quest details, and a member can leave. The venue approves or declines the reservation from its dashboard, and only a party of the size the quest asks for can be approved. The rules only allow the status changes in [the schema](https://github.com/AroundTeam2026/AroundApp/blob/main/docs/firestore-schema.md).
- **Completions:** a party member sends a photo or a written answer from inside the quest's unlock radius. A proof sent from too far away is refused. The photo goes to Cloud Storage and the completion to `completions`. The venue opens it from its dashboard and approves it, or rejects it with a reason, and the party can then send a new one. A `party_user` membership decides who reads a reservation and sends its proof, and the storage rules read it from Firestore.
- **Venue and quest data:** quests store only their venue's id, and screens read the venue's name from `venues`, so a renamed venue shows up everywhere. A quest has its own location, or else uses the venue's. A venue can edit or archive its quests; once a quest is reserved, its rules stay locked.
- **Location (sensor):** `LocationRepository` reads the device's current location from the fused location provider. The explorer map uses it to frame nearby quests, venue setup uses it to frame the venue's area, and the completion screen uses it to check the unlock radius.
- **Offline:** Firestore's offline cache keeps data the app has already loaded, such as quests and the user's profile, readable. Actions that need the network, such as joining a party or sending a proof, show an offline error. *Later (moved to the Product Backlog in Sprint 5):* an offline banner, disabled actions and a WorkManager queue for photo uploads.
- **Server-side logic (later):** Cloud Functions run when Firestore or Storage data changes. They check GPS proofs, moderate images, award points and update rankings, so clients can't fake results.

## 📱 APK — M1

- **[GitHub Actions run with the M1 APK](https://github.com/AroundTeam2026/AroundApp/actions/runs/38728712871)**: the `around-v0.1.1` artifact, built from the `M1` branch. Downloading an artifact needs a GitHub account; unzip it to get the APK.
- **[Release v0.1.1](https://github.com/AroundTeam2026/AroundApp/releases/tag/v0.1.1)**: the same APK as a direct download, no account needed.

Install it on an Android 9+ phone by opening the APK and allowing installs from your browser or file manager.

**Creating a venue account:** on the "Create account" screen, fill in the email and both password fields first, then tap **"Signing up a business? Create a venue account"** instead of **Create account**. The venue link submits the same form, it doesn't open a separate one (to be reworked in S3, #245).

## 📋 Scrum

- **[Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8)**: user stories ordered by priority, with the most important at the top.
- **[Sprint Backlog – S6](https://github.com/orgs/AroundTeam2026/projects/1/views/9)**: tasks broken down from user stories, each with an estimate, a priority, and an assignee.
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
| S4 | 30 Oct - 06 Nov | Zineb El Baakili | Alisher Ortikov |
| S5 | 06 - 13 Nov | Zineb El Baakili | Ferit Hatip |

## 🔗 Links

- [Repository](https://github.com/AroundTeam2026/AroundApp)
- [CI / Actions](https://github.com/AroundTeam2026/AroundApp/actions)
- [Releases (APKs)](https://github.com/AroundTeam2026/AroundApp/releases)
- [SonarCloud](https://sonarcloud.io/project/overview?id=AroundTeam2026_AroundApp)