# Contributing

New here? Start on the developer side (`hud/developers.html`,
`docs/DEVELOPER_SIDE.md`): register interest (local JSON download, no
account, no password), join Discussions for commentary/suggestions, then
integrate by forking. You may run your own Ziggy-role assistant instance
per `docs/ZIGGY_TEMPLATE.md` — your accounts, your approvals.

## Workflow

- Fork the public repository, clone your fork, and branch from `dev`:
  `feature/<short-name>` (or `fix/<short-name>`).
  `main` is protected; releases are cut from `release/*` and tagged `vX.Y.Z`.
- Open a PR into `dev`. CI (Python matrix), CodeQL, and the PR labeler run
  automatically; CODEOWNERS review is required.
- Keep commits focused and **signed** (signed commits are required from
  the first PR onward; the documented bootstrap exception covers only
  the initial API-pushed commits). Reference issues (`Closes #123`).
- No force-push fixes on protected branches; corrections go through a
  new PR.

## Local checks

```bash
python3 -m unittest discover -s tests -v
python3 scripts/validate_github.py
python3 scripts/export_public.py --check
python3 scripts/export_public_state.py --check
```

## Hard rules

- Never commit secrets, real MAC addresses, session secrets, internal
  IPs/hostnames, or biometric/telemetry data. Real node config lives in
  `config/nodes.local.json` (gitignored).
- Anything destined for the public repo must be in `public.manifest` and
  pass the public scanner.
- Auth changes need tests for both modes (GRID_API_KEY set and unset).
- Privacy rules apply everywhere — commits, issues, discussions, and
  registration JSON: no secrets/tokens, no real MAC/BLE identifiers, no
  addresses, no sensor/biometric data, no screenshots containing
  credentials. Public surfaces carry sanitized aliases/aggregates only.
- Own-assets only: contributions must not add scanning, surveillance,
  impersonation, RF transmission, or non-consensual mobilization.
  Simulation and receive-only ingest are the defaults.
- Code of conduct summary: be respectful, critique code not people;
  maintainers may moderate or remove contributions that break these
  rules. Registration or contribution never implies private access or
  approval authority — those stay with the project owner.
