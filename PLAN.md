# Plan

## The core idea
What is the most compact possible version of a farm, such as a Coal Power Plant (CPP)?
The process flow is the easy part. Placing machines and pipes as tightly as possible is the hard part.
Approach: a 2D simulation, and an algorithm that searches thousands of designs for the best one.

## Pages

### 1. Landing page
- Explains the website and what it can do
- Senior-level UI/UX: fast, smooth, eye-calming, psychologically attractive

### 2. Login / Registration
- Clean, minimal, eye-calming, psychologically attractive
- No trace of looking AI-generated

### 3. Dashboard
- Open previously saved factory layouts and improve them

### 4. Your Research Tree
The page offers two options:
- Start a new Research Tree: name it and select a game version
- Open a previous Research Tree and edit it

An open tree has three parts: **Production**, **Energy** and **Utility**.

Actions:
- Mark any research as done
- Mark any research as undone (needs confirmation)
- Reset the whole tree to zero (needs confirmation)

Each user has a limited number of tree slots, to stop abuse.
The Factory Layout Designer uses the tree to know which machines are unlocked.

Suggested additions (not yet confirmed):
- Delete a tree (needs confirmation), so its slot can be reused
- Marking a research done also marks its prerequisites done
- Marking one undone also undoes what depends on it; the confirmation lists these
- The server, not just the page, enforces the slot limit

### 5. Factory Layout Designer
Full spec: [DESIGNER.md](DESIGNER.md)

- Modes: Place (most compact, 10 min to 24 h), Budget (cheapest, 5 min to 1 h), Balanced (2 to 15 min)
- Pick a saved Research Tree
- Factory type: Item, Liquid, Power, or Pollution Cleaner (only with scrubbers unlocked)
- Optional Own Power and Own Pollution Cleaner
- Set the target output per second
- Instant Fire or Slow Fire
- Name it and start the hunt
- Result shows placement, piping and node-to-node wiring

### 6. Community Factory Layouts
For any item or liquid, show:
- Most popular
- Most compact (production / land)
- Cheapest (production / price)

### 7. Your Profile
- Rank
- Balance for creating factory layouts
- Email, username, change password, log out

## Build order (suggested)
1. Game data for one small production chain
2. Simulator that checks whether a layout is valid
3. Factory Layout Designer
4. Research Tree
5. Accounts, Dashboard, Profile
6. Community layouts
7. Landing page polish

## Tech stack (suggested, not decided)
- Next.js with TypeScript
- Supabase for login and database
- Layout engine in Rust on a server with a job queue (24-hour hunts cannot rely on a browser tab)

## Open questions
1. Designer questions: see "Open points" in DESIGNER.md
2. Is "balance" your in-game cash (a budget limit) or app credits?
3. Is "rank" your in-game rank or an app rank? How is it set?
4. Are clipping and quantum piping allowed in designs?
5. How many Research Tree slots does each user get?
6. What is the app's name?

## Decision log
- 2026-12-14: Research Tree page defined
- 2026-12-14: Factory Layout Designer defined (DESIGNER.md)
