# DEVPLAN.md — Hearth / Nook (Go, SSH-first)

This plan targets a **usable single-Nook v0** quickly, with clean hooks for optional **Hearth** federation later.

## Glossary
- **Hearth**: the wider connected network (optional/federated).
- **Nook**: one server / one community instance.
- **Embers**: short, lightweight messages (chat-like).
- **Threads / Spindles**: longer async posts (BBS-like).

---

## Product Goals (v0)
- **SSH-first** interactive experience.
- **Instant access**: anyone can connect; unknown names become **guests until approved**.
- **Per-Nook identity**: approved usernames bind to SSH public keys.
- Two modes:
  - **Embers** for quick conversation
  - **Threads/Spindles** for async discussion
- **Markdown-only**, with **no raw HTML** allowed.
- Operable as a standalone service (simple config, durable storage, minimal ops burden).

## Non-goals (v0)
- Telnet support
- Web UI module
- Hearth federation (server-to-server)
- End-to-end encryption
- Rich files/attachments
- Full-text search

---

## Milestones Overview
1. **M0 — Skeleton & Storage**
2. **M1 — SSH Entry + Identity**
3. **M2 — Markdown Pipeline (No HTML)**
4. **M3 — Embers MVP**
5. **M4 — Threads/Spindles MVP**
6. **M5 — Safety & Moderation MVP**
7. **M6 — UX Polish (Hotkeys + Command Palette)**
8. **M7 — Federation-Ready Internals (No Federation Yet)**
9. **M8 — Ops & Packaging**

Each milestone includes:
- **Deliverables**
- **Tasks**
- **Definition of Done**

---

## M0 — Skeleton & Storage
### Deliverables
- `nook` binary runs locally.
- Creates data directory and initializes storage.
- Loads config file and prints readiness.

### Tasks
- Repo layout:
  - `cmd/nook/`
  - `internal/` (server, session, ui, storage, markdown, auth)
- Decide storage for v0: **SQLite** (recommended) or append-only logs.
- Config file format: `nook.toml` or `nook.yaml`:
  - nook id
  - listen address
  - data path
  - motd path/text
  - guest limits
  - admin key fingerprints (optional)
- Generate and persist a **server keypair** on first run (for future federation module).
- Add structured logging (levels: error/warn/info/debug).

### Definition of Done
- `nook start` initializes storage/config and stays running.
- Data dir contains:
  - config (or uses defaults)
  - server keypair
  - sqlite db file (if chosen)
- Restarting does not reinitialize or lose data.

---

## M1 — SSH Entry + Identity (Per-Nook)
### Deliverables
- `ssh requestedname@nook` opens an interactive session.
- Approved usernames are enforced by SSH public key.
- Unknown names become guests until approved.

### Tasks
- SSH server scaffold (session-per-connection).
- Capture:
  - requested SSH username
  - client public key fingerprint
  - source IP (for rate limiting/audit)
- Identity resolution:
  - If `requestedname` exists and fingerprint matches → authenticated as `requestedname`
  - If `requestedname` exists and mismatch → force guest + warning
  - If `requestedname` does not exist → guest identity + “pending approval” hint
- Guest identity generation:
  - `guest-<friendlyword>-<shortid>` (stable for session; optionally stable per key)
- Pending approval queue:
  - record requested name + key fingerprint + first-seen timestamp
- Admin workflow (initially via CLI subcommands):
  - `nook admin pending`
  - `nook admin approve <name> <fingerprint>`
  - `nook admin revoke <name>`

### Definition of Done
- Two SSH clients can connect simultaneously.
- Name hijacking is prevented (mismatch always becomes guest).
- Approving a name allows the same key to claim it on next login.

---

## M2 — Markdown Pipeline (No HTML)
### Deliverables
- Embers and Threads render consistently in terminal.
- Raw HTML is rejected or stripped (policy is explicit and tested).

### Tasks
- Choose a CommonMark parser and renderer strategy.
- Define supported Markdown features for v0:
  - emphasis, lists, links, blockquotes
  - code blocks/fences
- Explicitly forbid:
  - raw HTML blocks/inline HTML
  - unsafe link schemes (e.g., `javascript:`)
- Decide policy:
  - **Reject** input containing HTML nodes, OR
  - **Strip** HTML nodes (and record that it was modified)
- Add tests for:
  - HTML rejection/stripping
  - link safety
  - consistent wrapping for terminal width

### Definition of Done
- A message containing `<script>` or `<img>` does not render as HTML.
- Markdown renders in a stable, readable terminal format.
- Rendering is deterministic given the same input.

---

## M3 — Embers MVP (Chat)
### Deliverables
- Real-time-ish chat among SSH sessions.
- Persistent history (last N) loaded on connect.

### Tasks
- Data model: `embers`
  - id (unique)
  - created_at
  - author (local name)
  - author_home (nook id)
  - body (markdown)
- Storage functions:
  - insert ember
  - fetch last N (global feed for v0)
- Session UX (TUI):
  - scrollable feed
  - input line
  - send message
  - status bar: user, nook, mode
- Broadcast:
  - internal pub/sub so all active sessions receive new embers
- Basic quality:
  - timestamps display
  - line wrapping
  - copy-friendly output

### Definition of Done
- User A sends; User B sees immediately.
- Disconnect/reconnect shows recent history.
- Guest and approved users can both send (subject to later limits).

---

## M4 — Threads/Spindles MVP (BBS Mode)
### Deliverables
- Create/read/reply to longer async posts.
- Clear navigation between Embers and Threads.

### Tasks
- Data model:
  - `threads` (id, created_at, author, title, body)
  - `posts` (id, thread_id, created_at, author, body)
- TUI views:
  - list threads (paged)
  - open thread (read body + replies)
  - create new thread
  - reply to thread
- Markdown rendering for thread body/posts (reuse M2).
- Quoting helper (minimal):
  - select post → insert quoted excerpt into reply

### Definition of Done
- A user can create a thread, another can reply, and both can read it later.
- Threads persist across restarts.
- Navigation does not feel confusing (clear mode indicator).

---

## M5 — Safety & Moderation MVP
### Deliverables
- Prevent obvious abuse/spam.
- Give users local control over what they see.
- Give admins minimum necessary controls.

### Tasks
- Guest rate limiting:
  - messages/minute (Embers)
  - thread creation limits
  - burst control
- User controls:
  - mute user (local preference)
- Admin controls:
  - ban by key fingerprint
  - optionally ban by IP/CIDR
  - slow mode (global or per-mode)
- Logging/audit:
  - joins
  - approvals/revokes
  - bans/unbans

### Definition of Done
- Guests cannot flood the server easily.
- A user can mute a noisy user and it persists.
- Admin can ban a fingerprint and it takes effect immediately.

---

## M6 — UX Polish (IRC + BBS Mix)
### Deliverables
- Hotkeys feel natural.
- Command palette (“omnibar”) makes the system discoverable.
- “Buttons” exist in a terminal-friendly way (clickable where supported, always with keyboard fallback).

### Tasks
- Keybindings baseline:
  - switch focus areas (feed/input/sidebar)
  - page up/down history
  - jump to Threads
  - jump back to Embers
- Command palette:
  - open palette hotkey
  - fuzzy search commands
  - commands for v0:
    - open threads
    - new thread
    - mute <user>
    - show pending approvals (admin)
    - help / keys
- Terminal “buttons”:
  - render actionable items as selectable list entries
  - optionally support mouse if terminal provides it, but never require it
- MOTD / welcome:
  - explain guest/approval, basic keys, how to write Threads

### Definition of Done
- A brand-new user can discover core actions without reading docs.
- Power user can do everything without leaving keyboard.

---

## M7 — Federation-Ready Internals (No Federation Yet)
### Deliverables
- Internals treat every message as an envelope that can be exported/imported later.
- Clean boundary between local actions and future “Hearth module.”

### Tasks
- Define internal envelope struct (used everywhere):
  - id, created_at
  - kind: ember | thread | post
  - author, author_home
  - body/title/thread_id as applicable
- Central event bus:
  - all new content emits an event
  - sessions subscribe to event streams
- Nook identity primitives:
  - stable nook id
  - persisted server keypair
- Add a disabled-by-default “peer config” placeholder:
  - list peers
  - allowlisted content types (future)

### Definition of Done
- No code changes required to “tag” content with author_home.
- Adding a federation module later is “consume/emit envelopes,” not rewriting storage/UI.

---

## M8 — Ops & Packaging
### Deliverables
- Easy install/run as a service.
- Backup/restore story is clear.
- Basic observability exists.

### Tasks
- Release builds (single binary).
- Systemd unit example.
- Config documentation:
  - where data lives
  - how approvals work
  - how to admin from CLI
- Backup:
  - SQLite backup instructions or built-in `nook admin backup`
- Metrics (optional v0):
  - connected sessions count
  - embers/day
- Crash safety:
  - db transactions
  - graceful shutdown

### Definition of Done
- You can deploy on a server, start via systemd, and update without drama.
- Backups are documented and tested.

---

## Suggested “Fastest to Usable” Order
1. M1 — SSH + Identity
2. M3 — Embers MVP
3. M6 — Hotkeys + Command Palette
4. M4 — Threads/Spindles MVP
5. M5 — Safety & Moderation
6. M8 — Ops & Packaging
7. M7 — Federation-ready internals (or weave it in as you go)

---

## Acceptance Criteria (v0)
- A Nook can be run standalone and used daily over SSH.
- Guests can participate but cannot easily spam.
- Approved names are protected by SSH public keys.
- Embers and Threads both work, persist, and render Markdown safely.
- UI supports both discoverability (palette/buttons) and speed (hotkeys).

---

## Future Modules (Parking Lot)
- Web module (HTML UI)
- Telnet compatibility mode
- Hearth federation module (Nook-to-Nook relay)
- Attachments
- Search/indexing
- Identity portability (beyond per-Nook)
- E2E encryption for private conversations
