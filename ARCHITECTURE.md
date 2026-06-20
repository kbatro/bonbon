# Bonbon — Architecture

> A self-hostable, mobile-first, **private-community social network**.
> Think **Instagram's feed × Snapchat's intimacy × Discord's server/invite model**,
> built as an **open, federated ecosystem** (ActivityPub) with an optional
> **end-to-end-encrypted (E2EE)** mode offering perfect forward secrecy.

**Status:** Design document. No code yet — this is the blueprint we build against.

---

## 1. Product vision

- **Mobile-first.** The primary client is a phone app (React Native / Expo). Web is secondary.
- **Communities, not a global timeline.** Content lives inside **private communities** ("servers,"
  in Discord's language). You join via **invites**, exactly like Discord. There is no default public
  firehose; the unit of belonging is the community.
- **Visual social media, not chat.** The core surface is a **feed of photo/video posts** with
  reactions and comments — an Instagram-style experience scoped to a community, plus ephemeral
  **stories** for the Snapchat feel. It is explicitly *not* a real-time chat tool.
- **Resharing across communities.** A post in community A can be **reshared into community B**
  (subject to permission), carrying verifiable authorship with it. This is the signature feature.
- **Open & self-hostable.** Anyone can run an instance with a simple Docker Compose. Instances
  **federate** over ActivityPub, so communities and people on different servers can interact.
- **Hyper-secure mode (stretch).** A community can be created as **E2EE**, where the server is a
  zero-knowledge relay and message keys ratchet forward (perfect forward secrecy + post-compromise
  security) via **MLS (RFC 9420)**.

---

## 2. The central tension (read this first)

Three of the requirements actively fight each other. Pretending they don't is how this project would
fail, so the architecture is organized around resolving them explicitly.

| Goal | What it wants | What it breaks |
|---|---|---|
| **Federation (ActivityPub)** | Servers exchange and *read* content to build collections, render feeds, deliver to followers. | Assumes plaintext is visible to servers. |
| **Rich social feed** | Server-side ranking, search, discovery, media transcoding, thumbnails, moderation. | All require the server to read content. |
| **E2EE + forward secrecy** | The server can *never* read content; keys rotate so past content stays safe after compromise. | Kills server-side feed ranking, search, transcoding, cross-instance content reading, and easy moderation. |

**Resolution — a two-tier privacy model.** A community is created in exactly one of two modes, chosen
at creation and immutable thereafter:

- **Tier 1 — Private (server-trusted).** Content is private to members and encrypted in transit and
  at rest, but the *home server* can read it. This unlocks the full Instagram-grade experience:
  server-side feeds, search, media transcoding, recommendations, fast moderation, and clean
  ActivityPub federation. **This is the default and the product's center of gravity.**
- **Tier 2 — E2EE (zero-knowledge).** Content is encrypted client-side with **MLS**; the server only
  relays and stores ciphertext. You trade away server-side ranking/search/transcoding and convenient
  moderation for cryptographic confidentiality and forward secrecy. **This is the stretch/"hyper-secure"
  mode**, and it changes how feeds, media, reshare, and federation behave (see §10–§11).

Everything below is designed so that Tier 1 ships first and well, and Tier 2 layers on without
re-architecting.

---

## 3. System overview

```mermaid
flowchart TB
  subgraph Client["Mobile client (Expo / React Native)"]
    UI[Feed / Stories / Composer]
    KS[Keystore + MLS client<br/>device keys, ratchet tree]
    Cache[(Local cache / offline queue)]
  end

  subgraph Instance["Self-hosted instance (Elixir / Phoenix)"]
    API[REST + GraphQL API]
    RT[Phoenix Channels<br/>realtime + presence]
    Fed[Federation engine<br/>ActivityPub S2S]
    DS[E2EE Delivery Service<br/>relay-only for Tier 2]
    Jobs[Oban background jobs<br/>fan-out, transcode, delivery]
    DB[(PostgreSQL)]
    Blob[(Object storage<br/>S3 / MinIO)]
    Push[Push gateway<br/>APNs / FCM]
  end

  Other["Other federated instances"]

  UI <--> API
  UI <--> RT
  KS <--> DS
  API --> DB
  Jobs --> DB
  Jobs --> Blob
  API --> Blob
  Fed <-- ActivityPub --> Other
  RT --> Push
  Jobs --> Push
```

- **One instance = one ActivityPub "homeserver"** hosting some users and communities.
- **Communities and users have global addresses** (`@alice@instance.example`,
  `!photos@instance.example`) and can be followed/joined across instances.
- **The mobile app talks to its home instance only**; cross-instance interaction is mediated by
  server-to-server federation. The app never speaks ActivityPub directly.

---

## 4. Tech stack & rationale

| Layer | Choice | Why |
|---|---|---|
| **Mobile** | **Expo / React Native (TypeScript)** | One codebase for iOS + Android; OTA updates ease self-host client distribution; mature media + crypto native modules. |
| **Backend** | **Elixir + Phoenix** | The BEAM is purpose-built for massive concurrent connections (federation fan-out, realtime presence, push). Per-community supervision trees map naturally onto OTP processes. Fault isolation: one community crashing never takes the node down. |
| **Realtime** | **Phoenix Channels + Presence** | Battle-tested WebSocket layer for live comments, reactions, story view receipts, typing-free presence. |
| **DB** | **PostgreSQL** | Relational core + JSONB for ActivityPub objects; `pgvector` later for recommendations. |
| **Background jobs** | **Oban** (Postgres-backed) | Durable fan-out, federation delivery retries, media transcode pipeline — no extra broker to self-host. |
| **Object storage** | **S3-compatible (MinIO for self-host)** | Media blobs (and E2EE ciphertext blobs) live outside Postgres; MinIO keeps the self-host story to one Compose file. |
| **Media transcode** | **FFmpeg workers** (Tier-1 only) | HLS/MP4 renditions + thumbnails; runs server-side only for server-trusted communities. |
| **Federation** | **ActivityPub (S2S) + WebFinger + HTTP Signatures** | The open social-web standard; gives us interop and a well-understood actor/activity model. |
| **E2EE** | **MLS — Messaging Layer Security (RFC 9420)** | Group-native E2EE with efficient (O(log n)) key updates, forward secrecy, and post-compromise security. Far better fit for "communities" than pairwise Signal sessions. Federated delivery aligns with the IETF **MIMI** effort. |
| **Push** | **APNs + FCM** via a gateway abstraction | Content-free pushes for E2EE; rich pushes for Tier 1. |

> **Why MLS over the Signal/Double-Ratchet protocol?** Signal's Double Ratchet is pairwise; an
> N-member group costs O(N) sessions and O(N) re-encryption per message. MLS maintains a single
> shared group secret via a ratchet tree (TreeKEM), so adds/removes/updates are O(log N). For
> "communities" — potentially hundreds of members — MLS is the only sane choice, and it standardizes
> the exact forward-secrecy + post-compromise-security properties we want.

---

## 5. Federation model (ActivityPub)

We map the product onto ActivityPub's actor/object/activity vocabulary so we interoperate with the
broader fediverse where it makes sense, while layering our own **authorization** semantics on top
(ActivityPub deliberately says nothing about authorization).

### 5.1 Actors

| Concept | ActivityPub type | Notes |
|---|---|---|
| **User** | `Person` | Has `inbox`, `outbox`, `followers`, public signing key. |
| **Community** | `Group` | The "server" in Discord terms. Has its own `inbox`/`outbox`/`followers` (= members), moderators, and an `attributedTo` owner. **A Group actor is the hub through which member posts fan out.** |
| **Instance** | `Application` / `Service` | Instance actor used for signing relayed activities, nodeinfo, blocklists. |

### 5.2 Objects

| Concept | ActivityPub type |
|---|---|
| Photo/video post | `Note` (caption) with `Image`/`Video` `attachment`(s) |
| Story (ephemeral) | `Note` with `endTime` (TTL) and an `ephemeral` extension flag |
| Comment | `Note` with `inReplyTo` |
| Reaction | `Like` (+ custom emoji via `EmojiReact` extension) |
| Membership | `followers` collection of the `Group` |

### 5.3 Activities (the verbs)

```mermaid
sequenceDiagram
  participant A as Alice (instance-1)
  participant G as Community "photos" (instance-1)
  participant B as Bob (instance-2), member

  A->>G: Create(Note{image}) addressed to Group
  G->>G: Authorize (Alice is a member?) + store
  G-->>A: deliver to members' inboxes
  G-->>B: federated delivery to instance-2 inbox
  Note over B: Bob sees the post in community feed
  B->>G: Announce(Note) targeting community "friends"
  Note over B: = RESHARE into another community
```

- **`Create`** — author posts to a community (addressed to the `Group`, not to `Public`).
- **`Announce`** — **this is reshare/repost.** Re-announcing an object into a *different* community is
  our cross-community resharing primitive (see §7).
- **`Join` / `Leave`** — our extension activities for community membership (modeled on `Follow`/`Undo`
  but gated by invites — see §6). `Accept`/`Reject` complete the handshake.
- **`Invite`** — extension activity carrying or referencing an invite capability.
- **`Update` / `Delete` / `Undo`** — edits, deletes, un-likes, un-reshares.
- **`Flag`** — moderation reports, federated to the content's home instance.

### 5.4 Privacy & addressing

The fediverse default (`as:Public`) is the *opposite* of what we want. Bonbon posts are addressed
**only to the community's `followers` collection** (members), never to `Public`. Concretely:

- `to: [<group>/followers]`, `cc: []`, **never** `https://www.w3.org/ns/activitystreams#Public`.
- Receiving instances must enforce that non-members never receive or can fetch the object
  (authorized fetch / "secure mode" is mandatory, not optional).
- The `Group` actor's `outbox` and `followers` collections are **private** (require an authorized,
  signed fetch from a member's instance).

> This is "followers-only" taken to its strict conclusion: **no community content is ever public**
> unless a community explicitly opts into a public profile/preview.

---

## 6. Invite mechanism (Discord-style)

Communities are **invite-only by default**. We borrow Discord's mental model directly.

### 6.1 Invite objects

An invite is a server-issued **capability**:

```
Invite {
  code: "x7Qf2aB9"            # short, shareable; also expressible as a URL/deep link
  community_id
  created_by
  max_uses: null | int        # null = unlimited
  uses: int
  expires_at: null | datetime
  grant_role: "member"        # role assigned on join
  requires_approval: bool     # if true, Join → pending until a mod Accepts
  is_revoked: bool
}
```

- **Shareable forms:** raw code (`bonbon.gg/x7Qf2aB9`-style), QR code (Snapchat-snapcode vibe),
  and a universal deep link that opens the app straight to a join confirmation.
- **Cross-instance joins:** an invite to a community on `instance-1` can be redeemed by a user on
  `instance-2`. The flow:

```mermaid
sequenceDiagram
  participant U as Bob @ instance-2
  participant H2 as instance-2 (home)
  participant H1 as instance-1 (community home)

  U->>H2: redeem invite code (deep link)
  H2->>H1: Join(community) + Invite{code}, HTTP-signed
  H1->>H1: validate code (uses/expiry/revoked) + auth
  alt requires_approval
    H1-->>H2: pending (mod review)
  else auto
    H1-->>H2: Accept(Join) → Bob added to followers/members
  end
  H1-->>U: backfill recent feed (authorized)
```

### 6.2 Membership & roles

Roles are community-scoped (Discord-like): `owner`, `moderator`, `member`, plus custom roles later.
Permissions gate posting, resharing-in, inviting, and moderation. Stored on the home instance of the
community; federated members are mirrored as remote actors with a local membership row.

---

## 7. Resharing across communities (the signature feature)

Resharing = an **`Announce`** of an existing post object into a *different* community.

```mermaid
flowchart LR
  P[Post by Alice<br/>in community A] -->|Bob reshares| R[Announce by Bob<br/>targeting community B]
  R --> Bfeed[Appears in B's feed<br/>as 'Bob reshared Alice's post']
```

Design decisions that make reshare safe and meaningful:

1. **Authorship travels and stays verifiable.** The original `Note` is **signed by the author's
   identity key** (independent of any transport encryption). When it lands in community B, members of
   B can verify *Alice wrote this* even if they aren't in community A. The reshare adds Bob's
   attribution layer ("reshared by Bob"); it never lets Bob impersonate Alice.
2. **Reshareability is a per-post / per-community policy.** Posts carry an `allow_reshare` flag and
   communities carry an `allow_reshare_out` policy. A private community can forbid its content from
   ever leaving. Default: reshare allowed within the same instance, **off by default across the
   confidentiality boundary** (and always off out of an E2EE community unless explicitly enabled).
3. **Reshare is a reference, not a copy (Tier 1).** B's feed references the canonical object on A's
   home instance; if Alice deletes it, the reshare resolves to a tombstone everywhere. This keeps
   delete semantics honest.
4. **Reshare across the E2EE boundary is a re-encryption, not a reference (Tier 2).** You cannot
   "reference" ciphertext another group can't decrypt. So resharing *out of* an E2EE community means
   the resharer (a member of both) **decrypts in A and re-encrypts as a fresh post in B**, carrying
   Alice's original author signature. This is an explicit, consent-gated **copy** — and we surface it
   as such in the UI ("This will copy encrypted content into community B"). See §10.4.

---

## 8. Data model (Tier-1 core)

PostgreSQL. Simplified; ActivityPub raw JSON is retained in `objects.data` (JSONB) for fidelity.

```
users(id, handle, domain, display_name, avatar_id, identity_pubkey,
      is_local, inbox_url, outbox_url, created_at)

communities(id, slug, domain, name, description, avatar_id, owner_id,
            privacy_mode ENUM('private','e2ee'), allow_reshare_out,
            is_local, inbox_url, followers_url, created_at)

memberships(id, community_id, user_id, role, status ENUM('active','pending','banned'),
            joined_via_invite_id, created_at, UNIQUE(community_id, user_id))

invites(id, community_id, code UNIQUE, created_by, max_uses, uses,
        expires_at, grant_role, requires_approval, is_revoked, created_at)

posts(id, author_id, community_id, kind ENUM('post','story'),
      caption, allow_reshare, visibility, expires_at NULL,  -- stories: TTL
      object_uri,                 -- canonical ActivityPub id
      author_signature,           -- detached signature over canonical content
      created_at, deleted_at)

media(id, post_id, type ENUM('image','video'), blob_key, width, height,
      duration_ms, blurhash, renditions JSONB, -- HLS/size variants (Tier-1)
      is_encrypted BOOL, enc_key_ref NULL,      -- Tier-2: key lives in MLS payload
      created_at)

reshares(id, post_id, by_user_id, into_community_id, announce_uri, created_at,
         is_copy BOOL)            -- copy=true when crossing the E2EE boundary

comments(id, post_id, author_id, body, in_reply_to_id NULL, created_at, deleted_at)

reactions(id, post_id NULL, comment_id NULL, user_id, emoji, created_at)

objects(uri PK, type, local BOOL, data JSONB)   -- AP fidelity store
inbox_log(id, actor, activity_type, payload JSONB, processed_at)  -- idempotency/replay guard

-- E2EE (Tier-2) tables
mls_groups(id, community_id, current_epoch, ciphersuite, created_at)
mls_key_packages(id, user_id, device_id, key_package BYTEA, expires_at)  -- "directory"
device_keys(id, user_id, device_id, identity_pubkey, created_at, revoked_at)
encrypted_blobs(id, community_id, sender_device_id, epoch, content_type,
                blob_key, created_at)           -- server stores ciphertext only
```

> In a **Tier-2** community, `posts`/`comments`/`media` rows hold only ciphertext references and
> non-sensitive routing metadata; the readable fields (`caption`, `blurhash`, etc.) live **inside**
> the encrypted blob and are absent server-side.

---

## 9. Mobile client architecture (Expo / React Native)

```
app/
  navigation/        # tab + stack: Home(feeds) · Discover · Compose · Activity · Profile
  features/
    feed/            # community feed (FlashList, prefetch, optimistic reactions)
    stories/         # ephemeral tray + viewer (Snapchat-style)
    composer/        # camera, crop/filters, client-side thumbnail + blurhash
    communities/     # join via invite/QR/deeplink, member list, roles
    reshare/         # cross-community reshare sheet (+ E2EE copy warning)
  crypto/            # MLS client (device keystore in Secure Enclave/Keystore)
  data/              # API client, normalized cache, offline mutation queue
  realtime/          # Phoenix Channels socket
```

Key client responsibilities:

- **Media is processed on-device first**: capture → crop/filter → generate **thumbnail + BlurHash**
  → upload. For E2EE communities, the client *also* encrypts before upload (the server never sees
  plaintext or can transcode — the client uploads its own renditions).
- **Offline-first**: optimistic posting/reactions with a durable mutation queue; reconcile on
  reconnect. Critical for a mobile-first feel.
- **Keys never leave the device**: device identity + MLS secrets stored in the iOS Secure Enclave /
  Android Keystore. Account recovery uses an explicit, user-held **recovery key** (see §10.5).
- **Deep links / universal links** for invites and post permalinks (`bonbon://join/<code>`).

---

## 10. E2EE design (Tier 2 — the "hyper-secure" mode)

The hard, differentiating part. Built on **MLS (RFC 9420)**.

### 10.1 Roles in MLS terms

- **Group** = a community. Each member **device** is an MLS *leaf* in the ratchet tree.
- The instance plays MLS's **Delivery Service (DS)** — it relays and orders handshake + application
  messages and stores ciphertext — and **Authentication Service (AS)** — it publishes the directory
  of devices and their **KeyPackages**. The DS/AS are **untrusted for confidentiality**: they never
  hold group secrets.

### 10.2 Posting in an E2EE community

A post is an **MLS application message** broadcast to the group:

1. Client serializes the post (caption, media keys, author signature) into a payload.
2. Client encrypts it with the current **epoch** key schedule → ciphertext.
3. DS fans the ciphertext out to all member devices (and federates ciphertext to remote instances'
   DS — see §11).
4. Each member device decrypts with its current epoch secret and renders the post.

### 10.3 Forward secrecy & post-compromise security

- **Forward secrecy:** message keys are deleted after use; **epoch secrets advance** on every
  membership change and on periodic **self-updates**. A device compromised *today* cannot decrypt
  content from *prior* epochs whose secrets are gone.
- **Post-compromise security:** when a member device performs an `Update` (rotates its leaf key), the
  group heals — an attacker who stole old key material is locked out of *future* epochs.
- **Removal = real removal:** kicking a member triggers a `Remove` proposal + `Commit`, advancing the
  epoch so the removed device cannot read anything posted afterward. (Discord's promise, but
  cryptographically enforced.)

### 10.4 The reshare-across-E2EE problem

As noted in §7: ciphertext encrypted to group A's tree is meaningless to group B. Reshare out of an
E2EE community is therefore a **deliberate re-encryption "copy,"** performed by a member of both
groups, that:

- preserves **Alice's author signature** so B can verify authorship without joining A;
- is **explicitly consented** (UI: "you are copying encrypted content out of community A");
- is **policy-gated** (`allow_reshare_out=false` blocks it entirely; default for E2EE communities);
- records provenance as an *assertion by the resharer*, not a cryptographic link (and we label it so).

### 10.5 Identity, multi-device & recovery

- **User identity = a set of trusted devices**, each an MLS client with its own KeyPackage. Adding a
  device adds leaves to every group the user belongs to (via `Add` proposals).
- **Safety numbers / key verification** between users for authenticity (Signal-style), surfaced as an
  optional verification step on a member's profile.
- **Recovery** is the classic E2EE pain point. We provide a **user-held recovery key** that encrypts a
  secure backup of device state; losing all devices *and* the recovery key = unrecoverable history (by
  design). No server-side escrow in Tier 2.

### 10.6 What you give up in Tier 2 (state it plainly)

| Capability | Tier 1 (private) | Tier 2 (E2EE) |
|---|---|---|
| Server-side feed ranking / discovery | ✅ | ❌ (client-side only, chronological) |
| Full-text search | ✅ server-side | ❌ (on-device index only) |
| Server media transcoding / thumbnails | ✅ | ❌ (client uploads renditions; client-side blurhash) |
| Cross-instance content reading | ✅ | ❌ (remote servers relay ciphertext only) |
| Easy moderation (server reads content) | ✅ | ⚠️ report-based: reporter decrypts & attaches evidence |
| Metadata privacy | partial | partial — server still sees *who posts to which group, when, sizes* |
| Reshare out | reference | re-encrypt copy, consent-gated |

> **Honesty note:** E2EE protects *content*, not *metadata*. The DS still observes membership, timing,
> and ciphertext sizes. Strong metadata privacy (sealed-sender-style) is a later research item, not a
> v1 promise.

---

## 11. Federation × E2EE (where it gets genuinely hard)

- **Tier 1 federation** is standard ActivityPub: signed activities, authorized fetch, follower-only
  addressing. Remote instances read and render content for their local members.
- **Tier 2 federation** requires the **Delivery Service to span instances**: instance-1's DS forwards
  ciphertext MLS messages to instance-2's DS, which fans out to instance-2's member devices. Neither
  server can read anything. This is precisely the problem the IETF **MIMI** working group targets
  (federated, interoperable E2EE built on MLS). **We adopt the MLS-over-federation model and track
  MIMI rather than inventing our own transport.**
- **Cross-instance membership in an E2EE group** means remote devices' KeyPackages must be discoverable
  across instances (federated AS/directory) and `Add`/`Remove` commits must propagate reliably — the
  hardest engineering in the whole project, and explicitly a **post-v1 milestone**.

```mermaid
flowchart LR
  subgraph i1[instance-1]
    DS1[DS / relay]
  end
  subgraph i2[instance-2]
    DS2[DS / relay]
  end
  D1[Alice's device] -- ciphertext --> DS1
  DS1 -- ciphertext (federated) --> DS2
  DS2 -- ciphertext --> D2[Bob's device]
  note["Neither DS1 nor DS2 can decrypt"]
```

---

## 12. Self-hosting story

The whole point of "open ecosystem like Discord/Roblox." Target: **clone, edit one `.env`, `docker
compose up`, done.**

```yaml
# docker-compose.yml (sketch)
services:
  app:        # Phoenix release (API + realtime + federation + DS)
  postgres:   # primary datastore
  minio:      # S3-compatible blob/ciphertext storage
  media:      # FFmpeg transcode workers (Tier-1 only; scale to 0 if E2EE-only)
  caddy:      # TLS termination + reverse proxy (federation needs valid HTTPS)
```

- **Single Phoenix release binary** for the app tier keeps ops simple; scale by running more `app`
  nodes behind Caddy with BEAM clustering for presence/PubSub.
- **Three deployment scales**, same artifact:
  1. **Hobby** — one box, SQLite-of-the-fediverse vibe (Postgres + MinIO on one node), a few
     communities of friends.
  2. **Community** — separate Postgres, object storage, and a couple of app nodes.
  3. **Hub** — managed multi-tenant instance (the "official hosted servers"); same code, just scaled.
- **Config via env**: domain, S3 creds, push credentials (APNs/FCM), federation allow/deny lists,
  default privacy mode.
- **Federation prerequisites**: a real domain + valid TLS (HTTP Signatures + WebFinger require it).
  The bootstrap docs will make this the only "hard" step.

---

## 13. Moderation & trust/safety

- **Per-community moderation** (owner/mod roles): remove posts, ban members, revoke invites,
  lock reshare-out.
- **Instance-level**: defederation / domain blocks, media hash blocklists, signed-fetch enforcement.
- **Federated reports** via `Flag`, routed to the content's home instance.
- **E2EE caveat**: servers can't proactively scan Tier-2 content. Moderation there is
  **report-with-evidence** — a member who sees abusive content decrypts it and attaches the plaintext
  evidence to a report. This is the unavoidable cost of zero-knowledge and must be a conscious product
  decision, surfaced to community owners at creation time.

---

## 14. Phased roadmap

| Phase | Scope | Outcome |
|---|---|---|
| **0 — Foundations** | Monorepo, Phoenix app skeleton, Postgres schema, Expo shell, auth (device-based identity keys from day one). | "Hello, signed identity." |
| **1 — Single-instance social MVP** | Create **private community**, invites (code + QR + deep link), photo/video posts, feed, reactions, comments, stories, on-device thumbnail/blurhash, server transcode. | A usable Instagram-in-a-private-community on one server. |
| **2 — Reshare** | `Announce`-based cross-community reshare with author signatures, reshare policies, tombstone-on-delete. | The signature feature, intra-instance. |
| **3 — Federation (Tier 1)** | ActivityPub S2S, WebFinger, HTTP Signatures, authorized fetch, cross-instance invites/joins/reshare, defederation tooling. | Open, federated ecosystem. |
| **4 — E2EE (Tier 2), single-instance** | MLS groups, device keystore, KeyPackage directory, encrypted posting/media, FS/PCS, recovery key, consent-gated reshare-copy. | Hyper-secure communities on one instance. |
| **5 — E2EE federation (research-grade)** | DS-to-DS ciphertext relay, federated KeyPackage directory, cross-instance MLS membership (track MIMI). | The full vision. High risk; explicitly experimental. |

---

## 15. Key risks & open questions

- **E2EE + federation (Phase 5) is at the frontier.** Federated MLS membership and a federated
  authentication/directory service are unsolved-in-practice; we deliberately ship value in Phases 1–4
  before betting on it, and align with MIMI rather than inventing protocol.
- **Moderation under E2EE** is a genuine product/ethical tradeoff, not just a technical one. Decide and
  document the stance early.
- **Account recovery vs. zero-knowledge** is a permanent tension; the recovery-key UX must be
  excellent or users will lose their history.
- **Metadata privacy** is *not* solved by E2EE; don't over-promise. Consider sealed-sender later.
- **Abuse & spam at the federation edge** (open instances) needs allowlist-friendly defaults.
- **Self-host TLS/domain friction** is the main onboarding wall; invest in the bootstrap docs.
- **Cross-boundary reshare semantics** (reference vs. copy) must be crystal-clear in the UI to avoid
  users accidentally leaking content out of a private/E2EE community.

---

## 16. Glossary

- **Instance / homeserver** — one self-hosted Bonbon deployment.
- **Community** — a private, invite-only space ("server" in Discord terms); an ActivityPub `Group`.
- **Reshare** — `Announce` of a post into another community (the signature feature).
- **Tier 1 / Private** — server-trusted community; full feature set.
- **Tier 2 / E2EE** — zero-knowledge community using MLS; reduced server features, max confidentiality.
- **MLS** — Messaging Layer Security (RFC 9420), the group E2EE protocol.
- **DS / AS** — MLS Delivery Service / Authentication Service roles played by an (untrusted) instance.
- **PFS / PCS** — Perfect Forward Secrecy / Post-Compromise Security.
- **MIMI** — IETF effort for federated, interoperable E2EE messaging built on MLS.
```
