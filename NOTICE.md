# NOTICE — Source availability (AGPL-3.0)

This repository contains the **source code** of the self-hosted analytics engine
used inside the FoundReach product. It is a fork of the open-source project
**OpenPanel** (https://github.com/Openpanel-dev/openpanel), which is licensed
under the **GNU Affero General Public License v3.0** (see [LICENSE.md](./LICENSE.md)).

Because OpenPanel is AGPL-3.0 and we run a modified version of it as a network
service, section 13 of the AGPL requires us to offer the complete corresponding
source code of the running program to its users. **This repository is that offer.**

## What this is / is not

- This is the **engine source** only (`apps/api`, `apps/start` dashboard,
  `apps/worker`, and `packages/*`). The upstream OpenPanel **marketing website**
  (`apps/public`) and its brand/marketing assets are **not** included — they are
  not part of the running program and are covered by OpenPanel's trademark.
- **Trademark:** "OpenPanel" and the OpenPanel logo are trademarks of the
  OpenPanel authors. We use the name here only to give required attribution to
  the upstream project. We do **not** claim the OpenPanel brand, and any
  FoundReach deployment removes upstream branding at the presentation layer
  (see `proxies/wl-openpanel`) rather than passing the product off as OpenPanel.

## Modifications

Changes made relative to upstream are tracked in this repository's git history.
The high-level intent of our fork:

1. **No forced login at the presentation layer** — FoundReach handles identity;
   the analytics dashboard is embedded behind our own gateway, not exposed with
   its own separate auth wall.
2. **No upstream branding in the embedded surface** — the OpenPanel wordmark/logo
   are hidden by the embedding gateway (`brand.js`), not by relicensing the code.

## Credit

All credit for the analytics engine goes to the OpenPanel authors and
contributors. Please support and star the upstream project:
https://github.com/Openpanel-dev/openpanel
