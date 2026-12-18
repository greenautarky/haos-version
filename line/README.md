# Line channel files (line/1.6/)

| file | read by | purpose |
|---|---|---|
| `stable.json` | every device of the line (via `/etc/ga-version-url`) and the final bake | the **proven** set. Changes only by the PROMOTE workflow (ga-ops `promote-line-channel`), merged by a human. |
| `rc.json` | **rc bakes only** (hassio.mk, label `-rcN`); no device polls it | the candidate set under test. Edit freely; it reaches no device until promoted. |
| `dev.json` | DSGW-210 dev images | see `scripts/check_line_channel.py` DEV-SCOPE |
| `promoted.json` | `scripts/check_line_channel.py` | which rc `stable.json` was promoted from, the digest of that content, and the gate evidence |
| `dsgw210/stable.json` | every DSGW-210 of the line from BOSv1.6.3 (its own file, Odoo #2176 B1) | the proven DSGW set; promoted like `stable.json`, gate `dsgw-fresh-flash` |
| `dsgw210/rc.json` | DSGW-210 rc bakes only | the DSGW candidate set |
| `dsgw210/promoted.json` | `scripts/check_line_channel.py` | the DSGW promotion record; until the first DSGW rc is gated it is the pinned baseline `BOSv1.6.3-rc1` |

Flow (Odoo #1610): edit `rc.json` -> bake `-rcN` (reads `rc.json`, image still polls `stable.json`) ->
K31 fresh-flash gate green -> write the gate record (ga-ops) -> dispatch PROMOTE -> PR copies
`rc.json` to `stable.json` (channel renamed) and updates `promoted.json` -> human merges.

A **final** (`BOSv1.6.N`) is baked from a gated rc, not relabelled. PROMOTE accepts it when its own gate record exists and
`promoted.json` records it: `ga_release` = the final, `baked_from` = the gated rc of the same N, `gate.record` = the final's own
record. `rc.json` stays `-rcN` only; dev labels are never promoted. The check refuses a final without that record.

CI (`line-channel` workflow) fails a `stable.json` whose content digest differs from `promoted.json`,
so a hand edit of `stable.json` (the 2026-11-06 rc3 pattern) is red.
`check_line_channel.py --print-digest FILE` prints the digest (everything except `channel`).

## Core image pin (`digests.core.<arch>`, Odoo #2136)

`rc.json` (armv7, iHost) and `dev.json` (aarch64, DSGW-210) carry the manifest digest of the Core image next to its version:

```json
"digests": { "core": { "armv7": "sha256:<64 hex>" } },
"core": "2026.10.4.6"
```

The digest is the registry digest of `<images.core>:<core>` (the line printed by the Core build as `<tag>: digest: sha256:... size: ...`
from `docker push`; NOT buildx's `containerimage.digest`, which differs). The fleet-manager forwards it to ga_manager, which verifies
every layer against it. `stable.json` gets it by promotion (the PROMOTE workflow copies `rc.json`); it is validated when present.
`scripts/check_core_digests.py` (workflow `Core digests`) checks the format, that digest and image belong to the same arch, that
`core` and `homeassistant.default/tinker` (dev: `qemuarm-64`) agree, and with `--registry` that the registry serves exactly that
digest, by tag and by digest, as one gzip image manifest.

## DSGW-210 files (`line/1.6/dsgw210/`, Odoo #2176 B1)

ADR-0055 amendment (Thomas, 2026-12-15): for 1.6.3 the DSGW gets its own channel files, so the iHost files stay
byte-identical; one file with per-board entries follows in 1.7, once per-arch Core images are proven on a device.
The DSGW files follow the `dev.json` content rules (aarch64 Core image with its digest, no `ihost` / `tinker`,
`default` == `qemuarm-64`), carry rc / final labels, and are promoted with their own gate (`dsgw-fresh-flash`,
record `ga-ops:gates/line-1.6/dsgw210/<release>.json`). `dev.json` stays the DSGW bake-only dev channel.
