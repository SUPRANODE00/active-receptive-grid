# Active Receptive Grid — public demo

A distributed resource registry / lease manager: nodes are **reserved** by an
owner session, **bonded** when the owner heartbeats, **released** explicitly,
or **evicted** when their 30-second TTL expires without a heartbeat.

This is the **public companion** to a private core repository. GitHub
visibility is per-repository — branches cannot be private inside a public
repo — so the split is:

| | Private core repo | This public repo |
|---|---|---|
| Contents | Server, Android/MATLAB/Unreal/IONOS integration, real node config | Simulated HUD demo, public docs, API spec, releases |
| GitHub Pages | — | HUD demo (simulated nodes only) |
| Identifiers | Real (never committed as secrets) | Placeholders only (`02:00:00:00:00:xx`) |

## Demo

Open the GitHub Pages site for this repo and press **Run simulated lease
cycle**. Everything runs in your browser with invented nodes; no server or
real device is involved.

## API spec

See [`api-spec.md`](api-spec.md) for the lease protocol, the 13-byte binary
frame format, and the HTTP routes the private server implements.

## Contributing

See `CONTRIBUTING.md`. Security reports: see `SECURITY.md` — please do not
open public issues for vulnerabilities.
