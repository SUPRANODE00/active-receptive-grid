# Public schema
public_state.json: {last_updated, counts{total,available,reserved,bonded},
nodes[{alias, role, status, available, bonded}]}. Nothing else may
publish; the publish gate rejects MACs, IPs, tailnet hosts, long hex,
and forbidden keys (mac/session_id/session_secret/bio_summary/imu/...).
