# DUKETENNIS — Stitch UI build

Court-booking app for Rolider Sports Complex, Accra. Plain HTML/CSS/JS + Firebase (project `duketennis-gh`), works on GitHub Pages. Replace the 5 files in your repo with these.

## What's new

**Players**
- New welcome screen: **Continue with Google**. Members whose account the coach created can still use "Sign in with email".
- **Courts** home: 14-day date strip (days inside 48h are locked), court cards with the next free slot, price per hour, filters (All / Available / Weekends).
- **Book a court**: court → date → duration (1, 1.5 or 2 hrs) → session type (Court hire or a coached programme) → start time (12-hour). Taken times are greyed out. Price summary with peak surcharge, sticky "Book court" bar.
- **Booking confirmed** screen with reference (DKT-2026-0001…), payment details, Add to calendar (.ics) and Google Calendar.
- **My bookings**: cancel up to 6h before; inside 6h it shows "Cannot cancel" + Message coach.
- **Profile & settings**: phone number (also asked during onboarding), dark-mode switch.

**Admin (Stitch admin panel)**
- Sidebar: Dashboard, Bookings, Courts, Schedule, Clients, Settings + the existing club tools (Attendance, Chat, Live scoring, News, Rankings, Reviews, Analytics, Users, Map).
- **Dashboard**: today's / week's bookings, revenue, cancellations, court utilisation, bookings-per-day chart, today's schedule.
- **Bookings**: search by reference, name or phone; filters Confirmed / Pending / Cancelled / Completed / No-show; View, Approve, Complete, No-show, Cancel.
- **Booking detail**: player contact (Message, Call, WhatsApp), record payment (MoMo, cash…), timeline.
- **Add manual booking** for walk-ins, phone and WhatsApp bookings (skips the 48h rule).
- **Courts**: add/edit courts and hourly prices, maintenance on/off.
- **Schedule**: courts × hours grid for any day; tap an open slot to book it, or switch on "Block slots".
- **Clients**: directory with bookings, total spent, no-shows and contact buttons.
- **Settings**: facility details, booking rules (advance / cancel cutoff / opening hours), peak surcharge, Mobile Money & bank details.

"Complete" still marks the player's monthly attendance, as before. All existing data (users, bookings, attendance, rankings, chat, live matches) keeps working.

## First steps after publishing
1. Sign in as admin → **Courts** → check the 4 starter courts and prices → **Save these courts** (or edit them).
2. **Settings** → add your MoMo merchant line and check the opening hours.

## Firestore rules — add these
The app uses three new collections. If your rules list collections one by one, add:

```
match /courts/{id}   { allow read: if request.auth != null; allow write: if isAdmin(); }
match /slots/{id}    { allow read, create: if request.auth != null;
                       allow delete: if request.auth != null && (isAdmin() || resource.data.userId == request.auth.uid);
                       allow update: if isAdmin(); }
match /counters/{id} { allow read, write: if request.auth != null; }
```
(`isAdmin()` = your existing admin check.) `slots` holds one small lock document per 30 minutes booked, so two players can't take the same court time even if members can only read their own bookings. If the rules block `slots`, bookings still save but double-booking protection is weaker. If `counters` is blocked, references get a random number instead of a running one.

Booking documents gain these fields: `courtId, courtName, duration, endTime, amount, ref, payment, history, clientPhone, clientEmail`. User profiles gain `phone`.
