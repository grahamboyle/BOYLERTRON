# BOYLERTRON (192.168.0.151) - monitored, no agent

Windows host. **No healthmob daemon runs here** - the fleet monitors it
read-only from the other 7 Linux nodes:

- `ping 192.168.0.151`
- TCP `445` (SMB)
- TCP `25566`, `25567` (Minecraft Java/Forge servers)
- UDP `34197` (Factorio - the fleet's `udp` check sends a `0x30`
  server-info probe; any reply counts as up)
- Blackout: **Friday 08:00-08:30** (scheduled reboot). The `postgres01`
  VM lives on this host and shares the window - it is separately checked
  for ping + TCP 5433 (PostgreSQL) + TCP 8899.

Alerts for BOYLERTRON are sent by whichever node is mob leader
(alphabetical election by `node_id`; boylerod is second in line after
aleximousprime).

Why no agent: Windows box with no Python toolchain wanted; ping + port/UDP
coverage is the agreed monitoring scope for this host.

Cross-references: `postgres01` repo (VM on this host),
[healthmob](https://github.com/grahamboyle/healthmob) (the daemon),
`boylerod` repo (AI inference node, deployed via its step 12).
