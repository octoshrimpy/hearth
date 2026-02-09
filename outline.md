# Hearth / Nook Outline

## Glossary
- **Hearth**: The wider connected network (optional/federated).
- **Nook**: One server / one community instance.
- **Embers**: Short, lightweight messages (chat-like).
- **Threads / Spindles**: Longer async posts (BBS-like).

---

## Goals
- Terminal-first community system accessible over **SSH**.
- Supports both:
  - Fast chat via **Embers**
  - Longer async discussion via **Threads/Spindles**
- No reliance on email/SMS/external services.
- Identity is **per-Nook** initially, with **Hearth** federation as an optional module later.
- Markdown is the writing format, **no raw HTML allowed**.

## Non-goals (for now)
- Telnet support.
- Web UI (planned as a future module).
- Cross-network/global identity (possible later).
- End-to-end encryption (possible later).

---

## High-level Concepts

### Nook-first, Hearth-optional
- A **Nook** is fully useful on its own.
- A **Hearth** connection links Nooks together, allowing controlled sharing of content/traffic between them.

### Two communication modes
- **Embers**
  - Short, conversational messages.
  - Optimized for speed, flow, and presence.
- **Threads/Spindles**
  - Longer posts with structure.
  - Optimized for readability, reference, and slower discussion.

### Markdown-only content
- Markdown is supported for formatting.
- Raw HTML is rejected or stripped (no passthrough).

---

## User Experience (SSH)

### Entry
- User connects via SSH: `ssh <requested-name>@<nook-host>`
- The system resolves identity:
  - If `<requested-name>` is approved for the connecting key: user is that name.
  - Otherwise: user is assigned a guest identity and informed how approval works.

### Embers mode
- Default landing experience (fast path).
- Clear labeling per message (author + origin Nook when relevant).
- Lightweight commands/hotkeys to:
  - Switch between views
  - Jump to Threads/Spindles
  - Open “omnibar” command palette (future)

### Threads/Spindles mode
- Read and write longer posts.
- Threaded navigation suitable for terminal.
- Quoting/replying support in Markdown.

---

## Identity (v0: per-Nook)
- Names are **local to a Nook**.
- Unknown requested names become **guests until approved**.
- Approval binds:
  - `name -> public key`
- Display is unambiguous when remote traffic exists:
  - `name@nook` when needed

### Abuse / safety baseline
- Guests are rate-limited.
- Moderation actions exist at minimum:
  - mute user
  - mute content source (future: remote Nook)
  - ban user (by key)
  - slow mode (optional)

---

## Hearth Federation (later module)
### Basic idea
- Nooks can connect to other Nooks.
- Remote identities remain “verified by their home Nook.”
- A local Nook may mark remote identities as:
  - known (remote-verified)
  - untrusted (restricted)
  - blocked

### Traffic control
- Federation should be opt-in and controllable:
  - which sources are connected
  - what content types are shared (Embers, Threads, or both)
  - rate limits and moderation boundaries

### Display rules (terminal)
- Remote authors should be clearly identified:
  - show `author@nook` when not local
- Local authors may still be shown as `author` unless ambiguity exists.

---

## Data Model (conceptual)
### Ember
- id
- timestamp
- author (local name)
- author_home (Nook id)
- body (Markdown)
- references (optional: replies, mentions, links)

### Thread / Spindle
- id
- created/updated timestamps
- author + author_home
- title
- body (Markdown)
- replies (ordered list of posts or references)
- references (optional: links to Embers, other Threads)

---

## v0 Build Slice (least effort, most reward)
1. SSH login flow:
   - approved name -> identity
   - otherwise guest + warning + instructions
2. Embers:
   - post/read
   - persistent history buffer
   - mentions/highlights
3. Threads/Spindles:
   - create/read/reply
   - basic navigation
4. Minimal moderation:
   - guest rate limits
   - mute/ban by key
5. Harden Markdown:
   - strict parsing
   - no raw HTML

---

## v1+ Ideas (parking lot)
- Web module (HTML UI, same underlying model)
- Omnibar / command palette UX
- Federation module (Hearth connections)
- File attachments (Markdown references)
- Search / indexing
- Multi-device identity linking (SSH key + passkey)
- Recovery and key rotation policies
