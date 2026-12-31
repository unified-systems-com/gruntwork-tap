# gruntwork-tap

Gruntwork infrastructure-as-code as grid vocabulary: v0 carries one outer node, the Gruntwork deployment (the account factory and infrastructure-live estate it manages), so a design can place it before anything is collected.

## What this plugin owns

One type in v0: `gruntwork__gruntwork_deployment` — a Gruntwork deployment: the Gruntwork-managed estate (account factory, infrastructure-live repository and pipelines) that provisions and governs a set of cloud accounts. A design can place it before any access exists; everything inside it is later vocabulary.

## Read first

`specs/spec-gruntwork-v0.md` — this is a thin v0 that puts the piece on the board; the full spec interview runs when the plugin grows.

## Requires

tap 0.10 (`requires_tap = ">=0.10.0-rc.1"`, the first tap 0.10 candidate. Tap 0.10 is a breaking release: it boots fresh grids only, and it requires every boot record to state `install.offline` and every edge type to state `at_most_one_live_per_source` (tap#1760)). The schema is one `0001_baseline` generated against v0.6.4; the pre-0.6 migration chain is gone, so an install from before the 0.6 reset is reloaded rather than migrated.

## Stand it up

From a TAP core checkout:

```bash
scripts/spawn-session.sh <label> cli --from 'git+https://github.com/unified-systems-com/gruntwork-tap@<rev>#ci' --dev-plugins gruntwork
```
