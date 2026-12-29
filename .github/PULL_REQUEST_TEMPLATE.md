## What / why

<!-- What does this change, and why? Link issues: Closes #123 -->

## Checklist

- [ ] Tests pass: `python3 -m unittest discover -s tests -v`
- [ ] No secrets, real MACs, session secrets, internal IPs/hostnames committed
- [ ] Public-safe files still pass: `python3 scripts/export_public.py --check`
- [ ] Docs updated if behaviour/API changed
- [ ] Auth considered: does this touch reserve/heartbeat/release/telemetry?
- [ ] Leak scanner + publish gate pass on any public-bound change
- [ ] CHANGELOG Unreleased updated
- [ ] Coordinate/schema invariants preserved (quat order, schema_v, public shape)
