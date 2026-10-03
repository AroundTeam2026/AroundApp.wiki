# Around

> Around is an Android app built for the EPFL Software Enterprise (SwEnt) course.

Around turns local discovery into a game: venues post quests with rewards, and explorers find them on a live map, team up with companions and try completing the quests by visiting venues.

Going out tends to default to the same few places, and newcomers to a city, like international students, have neither the local knowledge nor the friends to try somewhere new. Review apps keep pushing the already-popular venues, while small venues struggle to reach the people who are actually looking for something new. Around connects the two: venues (restaurants, cafés, bars) publish short quests tied to their premises, such as coming with a group of six or finding a character hidden in the venue, each with a reward only that venue can give. An explorer spots a quest on the live map, picks it up alone or teams up with companions, completes it on site with GPS check-in and photo proof, then claims the reward and climbs the city and friend leaderboards.

---

## 📐 Design — Figma

- **[Figma project – version "M1"](https://www.figma.com/design/yC84SMe4qfm0Kgi6J7kRRj/wireframes--first-draft?node-id=0-1&t=u9vmQpgdUfN1YAHC-1)**
  Wireframes, mockups, and the links between mockup screens.

## 🏗️ Architecture

![Around architecture diagram](https://raw.githubusercontent.com/AroundTeam2026/AroundApp/main/docs/architecture/around-architecture-diagram.png)

Around follows **MVVM**. Jetpack Compose screens observe ViewModel `StateFlow`s, ViewModels call repositories, and repositories talk to Firebase and Google services. After login, a role gate sends the user to one of two separate app shells, **Explorer** or **Venue**. Each shell has its own ViewModels, and repositories are split into Explorer-only, Venue-only and shared.

- **Source file (draw.io):** [`docs/architecture/around-architecture-diagram-editable.drawio`](https://github.com/AroundTeam2026/AroundApp/blob/main/docs/architecture/around-architecture-diagram-editable.drawio)
- **Last updated:** Sprint <N>

| Layer | Components |
|---|---|
| **View** (Jetpack Compose) | Login and role gate · **Explorer shell** (bottom nav, 4 tabs): map, quests, companion queue, party chat, reservations, proof, leaderboard, friends, profile, posts · **Venue shell** (dashboard): quest editor, slot settings, reservation inbox, review queue, stats, business profile · Push receiver (`FirebaseMessagingService`) |
| **ViewModel** (`StateFlow`) | **Explorer:** MapVM, QuestListVM, DetailVM, RatingVM, QueueVM, ChatVM, ReserveVM, ProofVM, MyQuestsVM, RankVM, FriendsVM, ProfileVM · **Shared:** AuthVM / OnboardingVM · **Venue:** DashboardVM, QuestEditorVM, InboxVM, ReviewVM, StatsVM, BusinessProfileVM |
| **Model** (repositories) | **Explorer only:** RouteRepo, PartyRepo, ChatRepo, RatingRepo, PostRepo, RankRepo · **Shared:** AuthRepo, UserRepo, ReservationRepo, QuestRepo, CompletionRepo · **Venue only:** StatsRepo, VenueRepo · **Offline worker** (WorkManager): queues proof and post photo uploads |
| **Backend** (Firebase & Google) | Firebase Auth (email, Google) · Firestore (data, offline cache, role-based rules) · Cloud Storage (photos, proof images) · Cloud Functions (points, GPS check, image moderation, queue matching, rankings, expiry, rating stats) · FCM (push) · Google Maps (Map SDK, walking routes) |

**Key flows**
- **Offline:** Firestore's offline cache keeps quests and profiles readable. Photo uploads for proofs and posts wait in a local WorkManager queue and sync when the connection returns.
- **Server-side logic:** Cloud Functions run when Firestore or Storage data changes. They check GPS proofs, moderate images, award points and update rankings, so clients can't fake results.
- **Roles:** the role is stored on the user document at sign-up. Firestore and Storage security rules restrict access by role and block anyone from changing their own role.
## 📋 Scrum

- **[Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/2)**: user stories ordered by priority, with the most important at the top.
<!-- Commented out until S3 backlog is filled up.
- **[Sprint Backlog – S3](<GITHUB_PROJECT_BOARD_SPRINT3_VIEW_LINK>)**: tasks broken down from user stories, each with an estimate, a priority, and an assignee.
-->

## 👥 Team

| Name | GitHub | Role (this sprint) |
|---|---|---|
| Vali Gadayev | [@valigadayev-lgtm](https://github.com/valigadayev-lgtm) | Product Owner |
| Jiayi Zhang | [@jiayizhngepfl](https://github.com/jiayizhngepfl) | Scrum Master |
| Zineb Elbaakili | [@zaynab79i](https://github.com/zaynab79i) | Developer |
| Ece Tosun | [@ecetos](https://github.com/ecetos) | Developer |
| Yigit Yildiz | [@yeet-yildiz](https://github.com/yeet-yildiz) | Developer |
| Ferit Hatip | [@yeet-yildiz](https://github.com/ferido1510) | Developer |
| Alisher Ortikov | [@mcpeblocker](https://github.com/mcpeblocker) | Developer |

## 🔗 Links

- [Repository](https://github.com/AroundTeam2026/AroundApp)
- [CI / Actions](https://github.com/AroundTeam2026/AroundApp/actions)
- [SonarCloud](https://sonarcloud.io/project/overview?id=AroundTeam2026_AroundApp)