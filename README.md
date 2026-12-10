# Louage Live 🚐

**Live seat availability for shared-taxi stations.**

Shared taxis and minibuses leave as soon as they're full, so every traveller asks the same question: *how many seats are left right now?* Louage Live answers it live. Travellers check from their phone or the station's TV screen, counter agents sell seats with one tap, and the station manager sees the day's tickets and takings.

**Try the demo** (fictional data):
[Traveller page](https://louage-live.vercel.app/s/demo) · [Arabic version](https://louage-live.vercel.app/s/demo?lang=ar) · [Station TV screen](https://louage-live.vercel.app/s/demo/tv) · [Printable QR poster](https://louage-live.vercel.app/s/demo/poster)

<p align="center">
  <img src="screenshots/traveller-page.png" width="720" alt="The traveller page in French and in Arabic: free seats and price for each destination">
</p>

## What it does

| For | Screen | What they get |
|---|---|---|
| Travellers | Traveller page and station TV | Destinations, prices and free seats in the taxi that is filling now, updated live. In French and Arabic, with full right-to-left support. |
| Counter agents | Counter app on a phone | One card per destination: sell a seat, undo, mark the taxi as departed. Each agent unlocks it with a personal PIN, and it keeps working offline. |
| Station manager | Manager dashboard | Tickets and takings per destination and per counter, plus departures, for today or any past day. CSV export. Manages destinations, prices, counters and agents. |

One app serves many independent stations, each with its own data.

## Engineering highlights

- **Multi-station security:** PostgreSQL row-level security keeps every station's data separate. Travellers only read a public view of free seats, never sales or takings.
- **No double-selling online:** seats are only sold through database functions that lock the destination row, so two counters tapping at the same moment can't sell the same seat.
- **Offline-first counter:** every tap is saved on the phone first (IndexedDB and a service worker) and sent in order when the network comes back. Each tap has its own ID, so a retry never creates a duplicate sale. Offline sales are never lost; if they overbook a taxi, the manager sees them flagged.
- **PINs and sessions:** PINs are hashed with bcrypt, and 5 wrong PINs in a row block PIN entry for 5 minutes. Agent sessions expire after 16 hours and are cancelled the moment an agent is deactivated or changes PIN.
- **Operations:** automatic daily database backups (GitHub Actions and pg_dump), and counters report sync problems to the manager's dashboard.

## Tech stack

Next.js 16 (App Router) · React 19 · TypeScript · Supabase (PostgreSQL, Auth, row-level security, SQL functions) · IndexedDB and Service Worker · Vercel · GitHub Actions

About 2,900 lines of TypeScript and 1,900 lines of SQL, with 8 database migrations.

## How I built it

I designed the product and built it step by step with Claude Code as my pair programmer. Each step was planned first, every database change was reviewed before it went live, and I tested each step myself before starting the next.

## Status

Version 1 is complete and ready for a pilot, but it isn't running at a real station yet.

This repository is the project's public showcase. The app's source code is kept in a private repository; I'm happy to walk through it on a call.

---

Built by **Mahmoud Fradi**, engineering student in Tunisia. Open to freelance web projects: [fradimahmoud752@gmail.com](mailto:fradimahmoud752@gmail.com)
