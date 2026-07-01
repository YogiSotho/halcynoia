# halcynoia — Solana realtime × MoQ (concept)

> A **separate** project — captured here as a concept `.md` with links, not a second full scaffold (by design).
> Clean repo, concept stage. Same hub-and-spoke discipline as `warden` when it graduates to code.

## The idea, in one line
Use **Media-over-QUIC as the fan-out transport for the Solana firehose.**

## The pieces
| | what it is | link |
|---|---|---|
| **yellowstone-grpc** | Solana Geyser plugin → a gRPC **firehose** of accounts / slots / txns / blocks (rpcpool/Triton) | https://github.com/rpcpool/yellowstone-grpc |
| **helius** | managed Solana RPC + webhooks + DAS + LaserStream (managed yellowstone) | https://github.com/helius-labs |
| **moq** | Media over QUIC: tracks / groups / objects, **relay fan-out**, low latency (moq-dev) | https://github.com/moq-dev/moq |

## The remix (the `~`)
**Today:** every consumer holds its own gRPC stream to yellowstone → N connections, N× egress, no shared cache.

**Instead:** `yellowstone/helius → a MoQ RELAY → many subscribers.`
- **ingest** — one small ingester subscribes once to the Geyser gRPC firehose (or helius LaserStream) and republishes onto MoQ tracks.
- **tracks** — partition by program-id / account / slot; MoQ **groups** = slot boundaries; **objects** = individual updates.
- **subscribe** — clients connect to the relay and subscribe only to the tracks they care about; they inherit MoQ's fan-out + priority + caching for free.

**Net:** one upstream stream amortized across many consumers; low-latency; subscribe-by-topic. A CDN for Solana data over QUIC.

## Shape (hub-and-spoke)
```
  yellowstone / helius ──▶ ingester ──▶ MoQ relay ──▶ subscribers
      (Geyser gRPC)        (1 upstream)   (fan-out)      (per-track)
```
Spokes to eventually stub: `ingest` (gRPC→internal), `map` (partition→tracks), `relay` (MoQ publish), `subscribe` (client SDK), `replay` (cache / catch-up).

## Open questions
- Track granularity (per-program vs per-account) vs subscriber count / relay cost.
- Ordering & consistency: MoQ group = slot; how to handle late arrivals / forks / rollbacks.
- Auth: who may subscribe to which tracks (a `warden-policy`-style gate?).
- Overlap with `warden`: a shared **`moq-transport`** crate could serve both (substrate events AND Solana data).

## Relationship to warden
Independent repo. Not a warden spoke today. The one plausible shared seam is a `moq-transport` crate down the line.
