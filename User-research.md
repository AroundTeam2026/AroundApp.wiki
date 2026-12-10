<!-- Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> -->

# User research

What the people Around is for told us, and what each finding changes in our plan.

## Venue owner (gathered by Yigit, reported on 26 Oct 2026)

### 1. A chat about the reservation

A messaging screen about the reservation would be "a huge plus".

- **Today:** nothing in the app or the backlog covers it. The companion chat we had in mind is between explorers only; the venue is not part of it.
- **Proposed:** a chat attached to each reservation, whose members are the party and the venue.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** V20 (the venue chats with a party) and E42 (the explorer messages the venue), both P2.

### 2. A maximum late arrival, set by the venue

The venue wants to decide how late a party may show up.

- **Today:** nothing covers it. A reservation's `slotStart` is the moment the explorer accepted the quest (#248, DEC-2), so an accepted reservation never lapses.
- **Proposed:** a maximum lateness the venue sets on each quest, and a reservation status for a party that never came (expired or no-show).
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** V21 (the venue sets the maximum lateness), V22 (a late party becomes a no-show) and E43 (the explorer sees how late they may arrive), all P1.

## Explorers (gathered by Ece & Zaynab, reported on 12 Nov 2026)

### 1. Popular quests

Explorers want to see which quests are popular.

- **Today:** the Map and Quests tabs list nearby quests only; nothing shows how popular a quest is.
- **Proposed:** a "popular quests" section for the explorer, ranked by how often a quest is accepted or completed.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** to add.

### 2. A quest card that opens its details, with an "Accept" footer

A card that is clickable next to a separate button for opening its details is not intuitive.

- **Today:** the quest card and a details button are two separate things to tap.
- **Proposed:** the whole card opens the quest details, and an "Accept" footer sits under each card.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** to add.

### 3. Tapping a quest's flag opens the wrong quest

Tapping a quest's flag can open another quest. The tap seems to be matched to the purple circle of the location, not to the flag indicator.

- **Today:** a tap on a quest pin can resolve to a neighbouring quest whose circle overlaps.
- **Proposed:** match the tap to the flag marker itself, and when markers overlap, pick the one closest to the tap.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** to add.

### 4. Dark mode is too dark

The gray and purple combination in dark mode is too dark.

- **Today:** the dark theme uses a dark gray with a purple accent that reads as too dark.
- **Proposed:** lighten the gray and purple pair in the dark theme so the contrast is comfortable.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** to add.

### 5. The circle turns into an oval while swiping

When swiping through quests, the circle turns into an oval, which explorers found annoying.

- **Today:** the quest circle is distorted while the pager moves between quests.
- **Proposed:** keep the circle round during the swipe.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** to add.

## Explorers: how long to stay visible (reported on 1 Dec 2026, #774)

4 people outside the team answered the visibility survey. Their answers are in the [survey sheet](https://docs.google.com/spreadsheets/d/1LP73j9kyYA6_gTLxOoCkV07GJGho-KRETmx20IqF4LE/edit?gid=1856613948#gid=1856613948).

### 1. Presets, plus a time of their own

All 4 wanted a few preset durations plus a custom option. All 4 picked 30 min, 1 h and All day; 3 h and 2 h each got 3 of 4.

- **Before:** the plan offered 1 h, 2 h or "until tonight".
- **Today (done):** the "Meet explorers" card on Profile offers 30 min, 1 h, 3 h, All day and Custom, an end time the explorer picks. Custom covers 2 h.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** #728 (ViewModel), #729 (card), #778 (Figma), all done.

### 2. "Tonight" is vague

3 of 4 expected "tonight" to end at midnight, and 2 found the word vague.

- **Before:** "until tonight" was to end at 22:00.
- **Today (done):** "All day" ends at midnight, and isn't offered from 23:00, when it would last an hour or less.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** #728, #729, both done.

### 3. "Until I turn it off"

2 of 4 asked to stay visible until they turn it off.

- **Today:** visibility always has an end time.
- **Decided:** left out. The stored position is the one at the moment of choosing, so hours later it would show where the explorer was. All day, "+30 min" and the reminder cover the need.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** not planned.

### 4. More time, and a warning before the end

2 of 4 wanted to add time once visible, and 3 of 4 wanted a reminder before they disappear.

- **Today:** the card has "+30 min" while visible (#728, #729, done). Nothing warns before visibility ends yet.
- **Proposed:** a reminder 10 minutes before the end, and a notification while visible.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** #779.

### 5. Comfort and the maximum

The form didn't ask how long people are comfortable being visible to strangers, so there is no answer on it.

- **Today:** visibility can be set up to 24 h ahead (`MAX_PRESENCE_HOURS`, #772), so All day and Custom always fit.
- **Proposed:** nothing yet, without answers on comfort.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** #772 (done).

## Explorers: chatting with another explorer (gathered by Ece, reported on 2 Dec 2026)

8 people answered the chat survey, [Around: chatting with another explorer](https://docs.google.com/forms/d/e/1FAIpQLSeDK2yWnMV6yVFqjFA29KmCyLOqVxtOqUPR717WzVMmDbHfUw/viewform).

### 1. How long a chat lasts

Votes were split evenly: 1 h, 6 h, 24 h and 3 days got 2 each.

- **Today:** a chat closes 24 h after it starts.
- **Proposed:** keep 24 h, since no length was preferred.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** #715, #724 (done).

### 2. Extending a chat

6 of 8 said either explorer should be able to extend a chat.

- **Today:** once closed, the messages stay visible but nobody can write.
- **Proposed:** an "Extend chat" option for either explorer, before the chat closes.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** #820, #821 (Figma), #823 (button).

### 3. A warning before it closes

7 of 8 want a warning before a chat closes, mostly 1 h before.

- **Today:** nothing warns before a chat closes.
- **Proposed:** a reminder notification about 1 h before the chat closes.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** to add.

### 4. Writing first to a stranger

3 of 8 rated writing first to a stranger 1 or 2 out of 5.

- **Today:** the empty chat says hi and until when the two can chat.
- **Proposed:** to decide: e.g. a suggested first message, or showing the quests or interests the two share.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** to decide.

### 5. "Explore quests"

6 of 8 guessed that "Explore quests" opens the map to pick a quest together, which is what it does.

- **Today:** the button opens the map.
- **Proposed:** keep the label.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** #734, #735 (done).

### 6. A notification for new messages

7 of 8 want a phone notification for a new message.

- **Today:** the other explorer gets a notification for each new message.
- **Proposed:** tapping it should open the chat.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** #737 (done), #738 (tapping opens the chat).

## Venue owner: the venue chat (gathered by Yigit, reported on 10 Dec 2026)

The venue owner from 26 Oct tried the chat between a venue and the parties of its approved reservations, which we built after their first feedback.

### 1. The chat and its 24 hours

They liked the chat, and that it stays open for 24 hours after the venue approves a reservation.

- **Today:** the venue and the party message each other for 24 hours after the approval, and the venue lists its open chats.
- **Proposed:** keep it as it is.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** #863 (done).

### 2. A voice chat

They asked to talk to the party by voice too.

- **Today:** the chat is text only.
- **Proposed:** nothing: the course ends after this sprint, the text chat already covers what venues need, and voice would need microphone permissions and real-time audio infrastructure.
- **In the [Product Backlog](https://github.com/orgs/AroundTeam2026/projects/1/views/8):** decided not to do, in #888.
