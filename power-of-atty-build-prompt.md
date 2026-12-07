# Build: Power of Atty Timing (Time Attack timing app)

Build a live timing and results web app for **Power of Atty**, a Time Attack event run by **Ubec Mags**. Work in this repository: [NEW REPO NAME]. The app will be hosted on Vercel at **https://powerofatty.vercel.app**.

The app's first job is visibility and transparency: competitors and spectators watch results update live on their phones. Its second job is to keep a database of every lap from every event.

The two logos are attached to this prompt (Ubec Mags and Power of Atty). Save them in `public/` and use them in the header, the big-screen mode, the PWA icons and the favicon. Take the app's color scheme from the logos.

Before writing code, read this whole prompt and show me a short implementation plan. Then build it.

---

## 1. Reference app

The same author built a similar app for rally: **Stage Clock** (repo `ezrajedd-star/stage-clock`, live at https://stage-clock-rho.vercel.app). Match its patterns where they fit:
- An operator **Input Terminal** for entering times
- A live results board with two viewer tabs
- A Share button with a QR code
- CSV export
- An admin reset with a backup download
- Firestore security rules, PWA and Vercel deployment

If you can read that repo, use it as a reference only. Build a fresh app; do not fork it. Leave out its Stage Report Writer and anything related to AI or Claude.

## 2. Stack

- Vite + React + TypeScript + Tailwind CSS
- Firebase: Cloud Firestore for live data, Firebase Auth for login. Use a **new** Firebase project, separate from Stage Clock.
- Vercel Functions (`api/` folder) for the login and admin endpoints, using `firebase-admin`
- `qrcode`, generated in the browser
- `vite-plugin-pwa`, so the app can be installed
- Vitest for unit tests
- Mobile first: most viewers and operators use phones at the track. It must also look good on a laptop and on a TV.

## 3. Event format

- **Classes**, in this fixed display order: **Street, Super Street, Mod, Pro-Mod, Open, EV**. Give each class its own badge color.
- **Entry** = car number + driver name + car + class.
  - A driver can enter more than one class. Each class entry is a separate entry with separate laps.
  - One car (same car number) can be shared by two drivers. Car numbers are therefore **not** unique. An entry is identified by the combination of car number + driver + class.
  - Entries are added in the Input Terminal on race day; there is no pre-registration.
- **Sessions are open-ended.** There is no fixed number (usually 4 or 5). An operator taps **"Start Session N"** when a new session begins. The event counts as running until the admin finalizes it.
- **Laps:** each entry gets **3 laps per session**.
- **Result:** an entry's result is its **single fastest counting lap**. There is no cumulative time.
- **Times** are recorded and shown to the thousandth (`M:SS.sss`). Store times as integer milliseconds.

### Laps and penalties
Each lap is one of:
- **Time:** a lap time plus a **penalty in whole seconds** (0 or more).
  - Corrected time = lap time + penalty.
  - The corrected time is what counts and is ranked.
  - Wherever a lap is shown, show the raw time, the penalty (for example `+2s`) and the corrected time.
- **DNF:** recorded, never counts, shown as `DNF`.
- **DNS:** recorded, never counts, shown as `DNS`.

### 4th lap in a session
- If an operator enters a 4th lap for an entry in the same session, show a **warning** ("This entry already has 3 laps in Session N"). Still let them save it; all 4 times are recorded.
- The operator must then choose **one lap to exclude** from that session. While the session has more than 3 counting laps, show a clear "Choose a lap to exclude" prompt on that entry in the terminal.
- An excluded lap stays visible (struck through, marked EXCLUDED) and never counts. The operator can swap which lap is excluded.
- Ranking must never use more than 3 laps per session: if the operator hasn't chosen yet, count only the first 3 laps entered and keep showing the prompt.

### Ranking
- Sort entries by best corrected lap, ascending.
- **Ties share a position**, using standard competition ranking (1, 2, 2, 4).
- Show the **gap to the leader** and the **interval to the car ahead**. Tied entries show `+0.000` and the same position.
- Entries with no counting lap yet go at the bottom with no position. Show `NO TIME`, or `DNF`/`DNS` if all their laps are DNF/DNS.
- **Hidden (disqualified) entries:**
  - They are not ranked and viewers don't see them.
  - Operators see them greyed out, with a Show button to bring them back.

## 4. Authentication

There are two roles. **Viewing needs no login.**

### Admin: Google sign-in
- The admin signs in with Google. The admin is the Google account **ezrajedd@gmail.com**, compared in lowercase with `email_verified` true.
- Hard-code this email in `firestore.rules`. In server code, read it from an `ADMIN_EMAIL` environment variable that defaults to the same address.
- The admin can do everything an operator can, plus everything in the Admin panel (section 8).

### Operators: shared password, no username
Operators sign in by typing one shared password. Implement it like this:

1. **Login endpoint:** `POST /api/operator-login` with body `{ password }`. The Vercel Function compares it with the stored hash using Node `crypto.scrypt` with a random salt and `timingSafeEqual`.
   - On success it creates a Firebase **custom token** with `firebase-admin`, with claims `{ role: "operator", pwv: <current passwordVersion> }`.
   - The client signs in with `signInWithCustomToken`. Firebase keeps the device signed in until the operator taps Sign out, so volunteers don't need to re-enter the password all day.
2. **Where the password is stored:** the hash and salt go in `secrets/operatorPassword`.
   - Firestore rules deny all client reads and writes to `secrets/*`; only the Admin SDK touches it.
   - `config/public.passwordVersion` (a number) is public.
3. **Changing the password:** `POST /api/admin/set-operator-password` with body `{ newPassword }`.
   - It accepts only the admin. Send the admin's Firebase ID token in the `Authorization: Bearer` header; the function verifies it with `firebase-admin` and checks the email.
   - It stores the new hash and **increments `passwordVersion`**.
   - The first password is set this way too. Until one is set, the operator login says "Operator password not set yet".
4. **Signing out on password change:** Firestore rules accept operator writes only when `request.auth.token.role == "operator"` and `request.auth.token.pwv == get(config/public).passwordVersion`.
   - The client listens to `passwordVersion`. When it no longer matches the operator's token, the client signs the operator out and shows "The operator password was changed. Please sign in again."
5. **Brute-force protection:** count failed attempts per client IP (store a hash of the IP, not the IP, in a `secrets/` doc via the Admin SDK). After **5 failures in 10 minutes**, refuse for 10 minutes with a clear message.
6. **Server credentials:** a `FIREBASE_SERVICE_ACCOUNT` environment variable holds the service-account JSON.
   - Document it in `.env.example` with a placeholder only.
   - Never commit a real key, and never send it to the browser.

**UI:**
- One **Operator login** button opens a single password field. It's a password input with a show/hide eye; there is no username field.
- A small, less prominent **Admin sign-in (Google)** link.
- When signed in, show the role ("Operator" or "Admin") and a Sign out button.

## 5. Data model (Firestore)

```
config/public                 { currentEventId, passwordVersion }               public read; admin write
secrets/*                     operator password hash, login rate-limit data     no client access
events/{eventId}              { name, date, venue, status: "open"|"final",
                                sessionCount, onTrack: { entryId, session } | null,
                                createdAt, updatedAt }                          public read
events/{eventId}/entries/{entryId}
                              { carNumber, driverName, car, class, isHidden,
                                laps: { [lapId]: { session, lapNumber,
                                  status: "time"|"DNF"|"DNS", timeMs, penaltySec,
                                  excluded, enteredAt } },
                                updatedAt }                                     public read
```

Change this shape if you have good reason, but keep these properties:
- Every lap stays individually stored and editable.
- A viewer needs only two listeners: the current event doc and its entries.

### Firestore rules
- **Read:** anyone can read `config/public`, `events` and `entries`. No one can read `secrets`.
- **Write entries, start sessions, set or clear On Track:** the admin, or a valid operator (role + `pwv` check). Operators can do this **only while `events/{id}.status == "open"`**.
- **Create events, set the current event, finalize or reopen, delete event data, change `config/public`:** admin only.
- **Validate fields:**
  - String lengths
  - `class` is one of the 6 classes
  - `status` is one of `time`, `DNF`, `DNS`
  - `timeMs` is a non-negative int
  - `penaltySec` is an int from 0 to 60
  - `session` is between 1 and `sessionCount`
  - `updatedAt == request.time`
- Deny everything else by default.

## 6. Input Terminal (operators and admin)

Make it fast to use one-handed on a phone, with large touch targets.

### Entry
- Fields: car number, driver name, car, class (pick from the 6).
- Suggest existing entries while typing car number or driver name. Picking a suggestion fills all four fields.
- Saving a new combination creates the entry. Allow editing an entry's details.
- Warn about a possible duplicate (same car number + driver + class).

### Session
- Defaults to the latest session. The operator can pick an earlier one to correct a time.
- A **Start Session N+1** button, with a confirmation.

### Lap number
- Defaults to the entry's next lap in that session.
- After a lap is saved, the terminal moves on to the next lap, resets the penalty to 0, clears the time and puts the cursor back in the seconds box.

### Time entry
- **Minutes box:** pre-filled with **0**. Most laps are under a minute, so the operator normally never touches it.
- **Seconds box (`SS.sss`):** **focused automatically**, with a decimal keypad on mobile.
- Typing `45.123` saves as `0:45.123`.
- Typing a full time such as `1:02.345` into the seconds box also works, ignoring the minutes box.
- Fewer than 3 decimals are padded (`45.1` → `45.100`).
- Reject seconds of 60 or more when minutes are used separately, and reject empty or invalid input. Show clear inline errors.
- Show a live preview of the saved time and the corrected time, for example `0:45.123 + 2s = 0:47.123`.

### Penalty
- An up/down stepper with large **−** and **+** buttons, in **1-second steps**, from 0 to 60, starting at 0. The operator doesn't type the number.

### Other lap buttons
- **DNF** and **DNS** buttons, which save that lap with no time.

### Lap grid for the selected entry
- Shows every session and lap: corrected time, penalty, and DNF/DNS/EXCLUDED marks.
- Tap a lap to edit or delete it, with a confirmation.
- The 4th-lap warning and the "Choose a lap to exclude" flow from section 3 happen here.

### On Track (one car at a time)
- An **On Track** button sets the selected entry as the car on track in the current session. This replaces any previous car.
- Saving a lap (time, DNF or DNS) for that entry **automatically clears** On Track, in the same batched write.
- A **Clear** button clears it by hand.

### Locked events
- When the event is **final**, the terminal is read-only for operators and shows "Event finalized".

## 7. Viewer screens (public, no login)

### Header
- Power of Atty and Ubec Mags logos, event name, date and venue.
- Status badge: **LIVE · Session N** while open, **FINAL RESULTS** when finalized.

### On Track banner
- Live banner, for example "ON TRACK · #12 Juan Dela Cruz · Civic EK · Super Street · Session 3".
- Hidden when nobody is on track.

### Two tabs
1. **Overall:** all visible entries from every class (EV included) in one ranking. A driver in two classes appears once per class entry, each with a class badge.
   Columns: Pos, #, Driver, Car, Class, Best lap, which session and lap it came from (for example `S3 L2`), Penalty, Gap to leader, Interval, Laps run.
2. **By Class:** one table per class, in the fixed order. Each class is ranked on its own, with the same columns minus Class. Hide classes with no entries.

### Rows
- Tap a row to expand it and see all its laps by session.
- Briefly highlight rows whose best lap just improved.
- Highlight the fastest lap overall and in each class.
- Keep columns aligned across class tables, and make sure full driver names fit on mobile.

### Past events
- An event picker shows past events in read-only form. The default is the current event.

### Share button
- Opens a modal with a QR code for **https://powerofatty.vercel.app**, generated in the browser, plus Copy link and the native Share (Web Share API) where the device supports it.

### CSV export
- Operators and admin can download a CSV for an event: every lap row plus the final standings.

## 8. Admin panel (admin only)

- **Create an event** (name, date, venue) and **set the current event**.
- **Finalize event:**
  - Confirmation first.
  - Sets status to `final`; the board shows FINAL RESULTS and operators can no longer change that event.
  - Clears On Track.
  - **Reopen event** undoes it.
- **Set or change the operator password.** Explain that changing it signs out every operator.
- **Reset event data:** deletes one event's entries.
  - Two confirmations, with the final button locked for 3 seconds.
  - Offers a JSON backup download first.
  - The event itself and other events are kept.

## 9. Big-screen mode

A route such as `/display` (optional `?event=` for a past event), to show on a TV or projector at the venue.

- Full screen, dark, high contrast, very large text. No controls besides a small, auto-hiding exit button.
- **Alternates:** the Overall leaderboard, then each class with entries, about **15 seconds** per screen. Show the duration in a constant so it's easy to change.
- If a table doesn't fit, page through it within that screen's time.
- Always visible:
  - Logos and the event name
  - LIVE · Session N or FINAL RESULTS
  - The On Track banner
  - A **QR code in a corner** for https://powerofatty.vercel.app, with the caption "Live times"
- Updates live, the same as the board. Keep the screen awake with the Wake Lock API where it's supported.

## 10. Code organization

- Put the time parsing and formatting, and the ranking calculation, in pure functions under `src/lib/` (for example `timeUtils.ts`, `standings.ts`).
- The board, the big-screen mode and the CSV export must all use the same standings function.

## 11. Tests (Vitest)

Cover at least:
- **Time parsing:** `45.123`, `45.1`, `45`, `1:02.345`, minutes box + seconds box, and invalid input.
- **Formatting:** always 3 decimals, `M:SS.sss`.
- **Corrected time:** time + penalty.
- **Best lap:** across sessions, ignoring DNF/DNS, excluded laps and hidden entries.
- **The 3-counting-laps limit** per session (4th lap), both with and without an operator's choice.
- **Shared positions on ties** (1, 2, 2, 4), and gaps and intervals including ties.
- **Overall vs class ranking**, including a driver in two classes and two drivers sharing a car number.
- **Password hashing and verification**, and the rate-limit logic.

`npm run lint` (`tsc --noEmit`), `npm test` and `npm run build` must all pass.

## 12. README and deployment

Write a README in the style of Stage Clock's. Include:
- What the app does, and how operators and the admin use it
- Commands
- Project layout
- Environment variables (`FIREBASE_SERVICE_ACCOUNT`, `ADMIN_EMAIL`)
- **Step-by-step setup:**
  1. Create the Firebase project.
  2. Enable Firestore.
  3. Enable Google sign-in.
  4. Add `powerofatty.vercel.app` to Firebase Auth's authorized domains.
  5. Generate the service-account key and add it to Vercel as an environment variable.
  6. Publish `firestore.rules` in the Firebase console.
  7. Create the Vercel project named **powerofatty** so the domain is `powerofatty.vercel.app`, connected to this repo, with automatic deploys from `main`.
  8. Sign in as admin, set the operator password and create the first event.

List anything I must do by hand (Firebase console, Vercel settings) clearly at the end of your final message.

## 13. Not in scope
- Stage Report Writer or any AI features
- Usernames or individual operator accounts
- Cumulative times or championship points
- Automatic timing hardware or transponder integration
