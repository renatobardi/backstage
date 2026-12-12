# AGENTS.md

The oute Backstage app (ADR-0001 in `oute-infra-ops`): the catalog UI and API every other tool reads. This repo owns the app code, `deploy/compose.yaml` (backstage + oauth2-proxy) and the image CI publishes to GHCR.

## What does not live here

Everything about how it runs on `oute-server` is in `oute-infra-ops`, not here. Do not add host or LXC provisioning to this repo:

| Concern | Where |
|---|---|
| The `backstage-prd` LXC and its vhost, certificate, database tenant | `oute-catalog` (what exists) |
| nginx vhost | `oute-infra-ops`, role `vhosts` |
| Pull-based deploy from GHCR, health-gated with rollback | `oute-infra-ops`, role `backstage_deploy` (ADR-0018) |
| oauth2-proxy email allowlist, from the catalog's `User` entities | `oute-infra-ops`, role `backstage_access` (ADR-0017) |
| nft firewall inside the LXC | `oute-infra-ops`, role `backstage_firewall` (ADR-0020) |

The original installer was in `lab`, which is archived. On 2026-12-11 the LXC's firewall turned out to have no owner at all; it now has a role. If you find another file in the LXC that no repo writes, give it one before editing it.

## Code

`yarn install`, `yarn tsc`, `yarn test`, `yarn lint`. The production config (`app-config.production.yaml`) is checked in CI with `backstage-cli config:check`. A merge to `main` publishes the image; the host picks it up within minutes, and a failed healthcheck rolls it back.

## Production rules

The rules for every repo of the estate are in `oute-infra-ops/docs/agents/operations.md`: one numbered action at a time with the owner, secrets only through Vaultwarden and no-echo prompts (never in chat or on a command line), every hand edit in a repo the same day. The image carries no secret: everything comes from the `.env` in the LXC.

Two facts specific to this LXC:

- Port 3820 (oauth2-proxy, login required) is DNATed to 4180 and port 3821 (backend, **no login**) to 7007. The firewall's forward hook sees the container ports. Only the host reaches either. Uptime Kuma reaches 4180 for its port monitor, and must never reach 7007.
- The automation token that `oute-infra-ops` uses to read the catalog is in Vaultwarden, note `backstage-prd`.
