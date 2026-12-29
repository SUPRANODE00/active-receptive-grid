# Active Receptive Grid — public API spec

The private server implements this spec; this document is the public
contract. No real endpoints, credentials, or device identifiers appear here.

## Lease lifecycle

```
AVAILABLE --reserve--> RESERVED --owner heartbeat--> BONDED
    ^                      |                            |
    +------ release / TTL expiry (default 30 s) --------+
```

- **Reserve** is atomic: exactly one session wins a node; losers get a
  conflict (HTTP 409).
- **Heartbeat** is owner-only, extends expiry by the TTL, and promotes
  `RESERVED` → `BONDED`.
- **Release** is owner-only and returns the node to `AVAILABLE`.
- **TTL eviction**: a sweeper reclaims leases whose expiry has passed
  without a heartbeat ("zombie slots" cannot wedge the grid).

Sessions are 16-bit unsigned integers. Node roles in the reference grid:
`telemetry`, `audio`, `biometric`, `mobile_gateway`.

## HTTP routes (reference server)

| Route | Purpose |
|---|---|
| `GET /healthz` | Liveness |
| `GET /api/nodes`, `GET /api/nodes/<id>` | List / inspect nodes |
| `POST /api/nodes/<id>/reserve` `{session_id, label?, ttl_seconds?}` | 200 / 409 if held |
| `POST /api/nodes/<id>/heartbeat` `{session_id}` | Owner only; → BONDED |
| `POST /api/nodes/<id>/release` `{session_id}` | Owner only |
| `POST /api/frame` (raw 13 bytes) | Binary frame, node addressed by MAC |
| `POST /api/sweep` | Force a TTL eviction pass |
| `GET /api/events`, `GET /api/export.csv` | Lease/event log |
| `GET /api/stream` | Server-Sent Events stream of node state |

## Binary frame (13 bytes, big-endian)

| Bytes | Field | Values |
|---|---|---|
| 0 | opcode | `0x01` reserve · `0x02` release · `0x03` heartbeat · `0x04` TTL evict |
| 1–6 | node MAC | 48-bit address |
| 7–8 | session id | uint16 |
| 9–12 | expiry | uint32 unix seconds |

Example (placeholder MAC): reserve `02:00:00:00:00:01` for session `0x1234`
expiring at unix `0x6B32E5B2` →
`01 02 00 00 00 00 01 12 34 6B 32 E5 B2`.
