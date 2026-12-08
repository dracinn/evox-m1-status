# STATE — aligned with apple-silicon-multios master plan
Updated: 2026-12-08

## Role
Narrative project-state hub for the port.

## Current state
USB host + mass storage operational documented (latest)

## Deployed / live
GitHub pages/README is the public face

## Pending
- keep milestone-based; resist duplicating contracts

## Cross-repo rules
- Interface contracts live in `apple-silicon-multios/interfaces/` — implement, don't redefine.
- Build orchestration lives in `evox-build-infra` — don't fork pipeline logic into this repo.
- Nothing is released unless pinned in `evox-m1-manifest/pins/`.
