<!-- Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> -->

# Around

> Around is an Android app built for the EPFL Software Enterprise (SwEnt) course.

Around turns local discovery into a game: venues post quests with rewards, and explorers find them on a live map, team up with companions and try completing the quests by visiting venues.

Going out tends to default to the same few places, and newcomers to a city, like international students, have neither the local knowledge nor the friends to try somewhere new. Review apps keep pushing the already-popular venues, while small venues struggle to reach the people who are actually looking for something new. Around connects the two: venues (restaurants, cafés, bars) publish short quests tied to their premises, such as coming with a group of six or finding a character hidden in the venue, each with a reward only that venue can give. An explorer spots a quest on the live map, picks it up alone or with a party that friends join by code, completes it on site with a GPS check and a photo or answer as proof, and the venue approves the proof before the reward is given.

---

## 📐 Design — Figma

- **[Figma file "M3"](https://www.figma.com/design/9pGpEFlBRBh49Ye6iesVF3/M3?node-id=6203-37031)**
  Wireframes, mockups, and the links between mockup screens. Its "M3 · Screens" page holds the current screens; anyone with the link can view the file.

## 🏗️ Architecture

Around follows **MVVM**. Jetpack Compose screens observe ViewModel `StateFlow`s, ViewModels call repositories, and repositories talk to Firebase, Google Play services and Android. Firebase lives only in the repositories. The diagram is split into six images. Their source is [`docs/architecture/around-architecture-diagram-editable.drawio`](https://github.com/AroundTeam2026/AroundApp/blob/main/docs/architecture/around-architecture-diagram-editable.drawio), with one page per image.

![Architecture overview](https://raw.githubusercontent.com/AroundTeam2026/AroundApp/main/docs/architecture/around-architecture-diagram.png)

### Explorer screens
![Explorer screens, their ViewModels and the repositories they call](https://raw.githubusercontent.com/AroundTeam2026/AroundApp/main/docs/architecture/around-architecture-explorer.png)

### Venue screens
![Venue screens, their ViewModels and the repositories they call](https://raw.githubusercontent.com/AroundTeam2026/AroundApp/main/docs/architecture/around-architecture-venue.png)

### Shared by both roles
![Sign-in, navigation, sign-out, offline banner and notification prompt](https://raw.githubusercontent.com/AroundTeam2026/AroundApp/main/docs/architecture/around-architecture-shared.png)

### Data layer
![Repositories and the services they call](https://raw.githubusercontent.com/AroundTeam2026/AroundApp/main/docs/architecture/around-architecture-data.png)

### Notifications
![Registering the phone, sending notifications, and the permission prompt](https://raw.githubusercontent.com/AroundTeam2026/AroundApp/main/docs/architecture/around-architecture-notifications.png)

- **Last updated:** Sprint 9 ([#1028](https://github.com/AroundTeam2026/AroundApp/pull/1028), [#1045](https://github.com/AroundTeam2026/AroundApp/pull/1045))

**Key flows**

- **Deliberate exceptions to View → ViewModel → repository:** map screens (explorer map, venue area, quest radius and location, quest details) draw with the Maps SDK directly, and their state lives in their ViewModels. The completion screen opens the camera and photo picker itself. The explorer's Profile tab gets `UserPictureRepository` to show and upload the picture. The login screen opens Credential Manager's Google account chooser and passes only the ID token to `AuthViewModel`, so the ViewModel never imports Credential Manager or Firebase.
- **Roles:** the account type chosen at registration waits in `PendingRoleStore` until `ProfileSetup` saves it to `users/{uid}`. The role is write-once, and Firestore rules v2 check it on venue, quest and reservation writes.
- **Reservations and parties:** accepting a quest creates a `PENDING` reservation in one batch with the explorer's `JOINED` membership in `party_user` and a `party_codes` document. Friends join the party with that code (the app checks the connection first) and see a preview of the quest before joining. Members are listed on the quest details, and a member can leave. The venue approves or declines the reservation from its dashboard, and only a party of the size the quest asks for can be approved. The rules only allow the status changes in [the schema](https://github.com/AroundTeam2026/AroundApp/blob/main/docs/firestore-schema.md).
- **Completions:** a party member sends a photo or a written answer from inside the quest's unlock radius. A proof sent from too far away is refused. The photo goes to Cloud Storage and the completion to `completions`. The venue opens it from its dashboard and approves it, or rejects it with a reason, and the party can then send a new one. A `party_user` membership decides who reads a reservation and sends its proof, and the storage rules read it from Firestore.
- **Venue and quest data:** quests store only their venue's id, and screens read the venue's name from `venues`, so a renamed venue shows up everywhere. A quest has its own location, or else uses the venue's. A venue can edit or archive its quests; once a quest is reserved, its rules stay locked.
- **Location (sensor):** `LocationRepository` reads the device's current location from the fused location provider. The explorer map uses it to frame nearby quests, venue setup uses it to frame the venue's area, and the completion screen uses it to check the unlock radius.
- **Offline:** Firestore's offline cache keeps the data the app has loaded readable, and keeps writes made offline until the phone is back online. An offline banner shows over the tabs, and actions that need the server are disabled. A photo proof taken offline goes to `ProofUploadQueue`, and WorkManager uploads it once the phone is online, even after a restart. `RefusedWrites` and `RefusedQuestWrites` remember which of the writes made offline the rules refused, so the screens can say so.
- **Practice quests:** the last intro page offers the first practice quest of the user's role. It plays on the real screens and their real ViewModels, given a sandbox `AppContainer` that keeps everything in memory, so it never reads or writes Firestore or Storage. See [`docs/tutorials.md`](https://github.com/AroundTeam2026/AroundApp/blob/main/docs/tutorials.md).
- **Server-side logic:** Cloud Functions in `functions/src` (europe-west1) run when a reservation, a completion or a chat message changes, and on a schedule. They notify the venue, the party or the other explorer through `sendToUser`, which sends a data message with FCM to each of the user's phones; keep the venue's chat summaries up to date; remind explorers before a chat closes; and delete ended presences. See [The hard parts](Hard-parts).

## 📱 APK — latest

- **[Release v0.1.7](https://github.com/AroundTeam2026/AroundApp/releases/tag/v0.1.7)**: built from `main` at the end of Sprint 10, the final release. It adds a practice quest for each role, offered on the last intro page, which plays on a sandbox and touches no real data; map pins grouped where venues overlap, a free-item reward filter and a locate button; and the fixes from the coaches' M3 APK feedback (#1016). A direct download, no account needed.
- **Use v0.1.5 or later:** since 3 Dec the server stamps a proof's time itself (#758), so earlier versions (v0.1.4, and the M2 APK v0.1.3) can no longer send proofs.

Install it on an Android 9+ phone by opening the APK and allowing installs from your browser or file manager. Registration asks whether you're signing up as an explorer or a venue.

Earlier APKs: [M3, v0.1.6](https://github.com/AroundTeam2026/AroundApp/releases/tag/v0.1.6) · [Sprint 8, v0.1.5](https://github.com/AroundTeam2026/AroundApp/releases/tag/v0.1.5) · [M2, v0.1.3](https://github.com/AroundTeam2026/AroundApp/releases/tag/v0.1.3) · [M1, v0.1.1](https://github.com/AroundTeam2026/AroundApp/releases/tag/v0.1.1) · [all releases](https://github.com/AroundTeam2026/AroundApp/releases).

## 📋 Scrum

- **[Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8)**: user stories ordered by priority, with the most important at the top.
- **[Sprint Backlog – current sprint](https://github.com/orgs/AroundTeam2026/projects/1/views/3)**: tasks broken down from user stories, each with an estimate, a priority, and an assignee.
- **[User research](User-research)**: what venues and explorers told us, and what it changes in the plan.

## 🤖 How we work

- **[Development workflow](Development-workflow)**: one task from the sprint tracker to a released APK: branch, tests, PR, CI, SonarCloud, review, merge, deploy and release.
- **[The agentic pipeline](Agentic-pipeline)**: how we use AI agents, from the prompt to the merged PR, and how people review what they write.
- **[The hard parts](Hard-parts)**: the Firestore rules and their tests, the Cloud Functions and their manual deploy, and how chats close.
- **[Team conventions](Team-conventions)**: naming, MVVM boundaries, test fakes and tags, strings, theme tokens, verification and commits, with examples from the code.

## 👥 Team

| Name | GitHub |
|---|---|
| Vali Gadayev | [@valigadayev-lgtm](https://github.com/valigadayev-lgtm) |
| Jiayi Zhang | [@jiayizhngepfl](https://github.com/jiayizhngepfl) |
| Zineb El Baakili | [@zaynab79i](https://github.com/zaynab79i) |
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
| S4 | 30 Oct – 6 Nov | Zineb El Baakili | Alisher Ortikov |
| S5 | 6–13 Nov | Zineb El Baakili | Ferit Hatip |
| S6 | 13–20 Nov | Ece Tosun | Yigit Yildiz |
| S7 | 20–27 Nov | Jiayi Zhang | Ece Tosun |
| S8 | 27 Nov – 4 Dec | Zineb El Baakili | Alisher Ortikov |
| S9 | 4–11 Dec | Yigit Yildiz | Ece Tosun |
| S10 | 11–18 Dec | Ferit Hatip | Vali Gadayev |

## 🔗 Links

- [Repository](https://github.com/AroundTeam2026/AroundApp)
- [CI / Actions](https://github.com/AroundTeam2026/AroundApp/actions)
- [Releases (APKs)](https://github.com/AroundTeam2026/AroundApp/releases)
- [SonarCloud](https://sonarcloud.io/project/overview?id=AroundTeam2026_AroundApp)