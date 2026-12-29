# Security policy

## Reporting

Do **not** open a public issue for a vulnerability. Use GitHub private
vulnerability reporting (Security tab → Report a vulnerability) once it is
enabled in repository Settings, or contact the maintainer privately.

## Security model (summary)

- **Private core, public HUD.** Real identifiers (MACs, session IDs/secrets,
  internal addresses), telemetry, and biometric summaries live only in the
  private repository / local deployment. The public repository contains a
  simulated demo and sanitized aggregate status only (aliases, role tags,
  AVAILABLE/BONDED counts) — enforced by `scripts/export_public.py --check`
  and `grid/public_state.py`.
- **Hybrid auth** when `GRID_API_KEY` is set: reserve/bootstrap requires the
  API key (environment only, never committed); the server returns a
  server-generated session ID + session secret; heartbeat/release/telemetry
  require that secret (stored hashed); binary heartbeat/release frames are
  21-byte HMAC-signed with a ±5 s replay window. Unsigned frames and binary
  reserve are rejected when auth is on.
- **No public exposure of the core.** The private server binds localhost /
  LAN / Tailscale only — no public DNS, port forwarding, or tunnels to it.
  Add TLS (e.g. Tailscale cert/serve) before any wider access.
- Secrets belong in GitHub Environments / local environment variables,
  never in code, issues, or chat. Rotate immediately if one leaks.
