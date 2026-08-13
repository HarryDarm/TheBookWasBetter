# The Book Was Better

A cross-platform book club app built with Flutter and Firebase. Members can track their reading, write notes, and organise book clubs — with real-time chat, event scheduling, and an activity feed.

> Built as a personal project to support a real book club.

---

## Features

**Personal Library**
- Search books via the Google Books API
- Track reading status: Want to Read, Currently Reading, Finished, Abandoned
- Rate and review finished books
- Tag notes with colour-coded custom labels

**Notes**
- Write notes tied to a specific book and chapter
- Optionally share notes with one or more clubs
- Filter notes by tag

**Book Clubs**
- Create clubs and invite members via a 5-character invite code
- Join request approval flow (owner accepts/declines)
- Transfer club ownership to another member
- Real-time club chat
- Event scheduling with attendance tracking (meeting, book selection, misc)
- Activity feed (member joined, book selected, event created, etc.)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Flutter (iOS, Android, Web) |
| State management | Provider |
| Auth | Firebase Authentication |
| Database | Cloud Firestore |
| File storage | Firebase Storage |
| Backend functions | Firebase Cloud Functions (Node.js) |
| Book data | Google Books API |

---

## Architecture Highlights

**Shared book library**  
Books are stored in a global `library_books` collection rather than duplicated per user. Each user's `books` subcollection holds only their personal data (status, rating, chapter progress) alongside a reference to the shared record. This avoids redundant storage and keeps metadata consistent across users.

**API key protection via Cloud Functions**  
Google Books API calls are proxied through an authenticated Cloud Function rather than made directly from the client. The function verifies the user's Firebase ID token before forwarding the request, keeping the API key server-side. Cover images are fetched once and cached in Firebase Storage to avoid repeated third-party requests.

**Real-time listeners**  
The app uses Firestore `snapshots()` listeners (rather than one-off reads) for notes, books, clubs, and user profiles. State is managed through a single `ChangeNotifier` (`StateModel`) that subscribes to the logged-in user's data on auth and clears it on sign-out.

**Club permission model**  
Clubs have two roles — `owner` and `member` — stored in a `members` subcollection. Join requests go through a pending/accepted/declined flow. Ownership can be transferred, demoting the previous owner to member in the same batched Firestore write.

---

## Project Structure

```
app/
  lib/
    models/       # Data models + StateModel (app-wide state)
    screens/      # UI screens (auth, home, book log, clubs, events, notes, profile)
    services/     # Google Books API service
    widgets/      # Reusable UI components
functions/
  index.js        # Cloud Functions: searchBooks, fetchAndStoreCover
```

---

## Author

Harry Darmenia — [github.com/HarryDarm](https://github.com/HarryDarm)
