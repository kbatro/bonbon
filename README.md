# Bonbon

A **self-hostable, mobile-first, private-community social network** — *Instagram's feed ×
Snapchat's intimacy × Discord's server/invite model* — built as an **open, federated ecosystem**
(ActivityPub) with an optional **end-to-end-encrypted** mode (MLS) offering perfect forward secrecy.

> 🚧 **Status: design phase.** This repository currently contains the architecture blueprint only.
> See **[ARCHITECTURE.md](./ARCHITECTURE.md)** for the full design.

## The idea in one screen

- **Communities, not a global feed.** You join private spaces by **invite**, just like Discord.
- **Visual, not chat.** Photo/video posts, stories, reactions, comments — an Instagram-style feed
  scoped to each community.
- **Reshare across communities.** Repost a post from one community into another, with verifiable
  authorship. *(The signature feature.)*
- **Open & self-hostable.** Run your own instance with one Docker Compose; instances **federate**.
- **Hyper-secure mode (stretch).** Spin up an **E2EE** community where the server can't read content
  and keys ratchet forward.

## Stack

| Layer | Choice |
|---|---|
| Mobile | React Native / Expo (TypeScript) |
| Backend | Elixir / Phoenix |
| Data | PostgreSQL · S3-compatible object storage (MinIO) |
| Federation | ActivityPub (S2S) + WebFinger + HTTP Signatures |
| E2EE | MLS (RFC 9420) — forward secrecy + post-compromise security |

## Roadmap (high level)

0. Foundations → 1. Single-instance social MVP → 2. Reshare → 3. Federation →
4. E2EE communities → 5. Federated E2EE *(experimental)*.

Details and tradeoffs: **[ARCHITECTURE.md](./ARCHITECTURE.md)**.
