# AgentCEO — Pre-Build Gate Report (BLOCKED)

Date: 2026-07-09
Status: **Implementation intentionally NOT started.** Two blockers below, per the
architect brief's own gate: *"If any of these are unavailable, flag it immediately —
do not proceed with implementation until the domain situation is resolved."*

## Blocker 1 — Domain availability: all three target domains are taken

Live check performed 2026-07-09. Direct registrar/RDAP endpoints are blocked by this
environment's network policy, so verification was done via DNS delegation: a domain
that resolves to live A records is necessarily registered. A control test with
nonsense domains in .com/.ai/.co confirmed the resolver returns honest NXDOMAIN
(no wildcard answers), so these results are conclusive.

| Domain | Result | Evidence |
|---|---|---|
| agentceo.com | **REGISTERED** | Resolves to 204.74.99.100 |
| agentceo.ai | **REGISTERED** | Resolves to 15.197.148.33 / 3.33.130.190 (IPs commonly used by GoDaddy/Afternic "for sale" landers — likely parked and possibly acquirable on the aftermarket) |
| agentceo.co | **REGISTERED** | Resolves to 5.22.145.155 / 5.22.145.180 |

None of the three can be hand-registered. agentceo.ai looks like an aftermarket
listing (buy-now/offer pricing would apply). Recommend confirming exact status and
pricing at GoDaddy/Namecheap/Atom from a normal browser, since registrar sites are
unreachable from this build environment.

### Decision needed before build starts (pick one)
1. Acquire one of the parked domains on the aftermarket (agentceo.ai most likely purchasable).
2. Keep the AgentCEO product name but launch on an available variant (e.g. getagentceo.com, agentceo.app, agentceo.io — availability not yet checked).
3. Rename the product (re-run this same check for the new name).

Per the brief, the codebase will use a `PRODUCT_NAME` / `PRODUCT_DOMAIN` config
variable everywhere (no hardcoding in package identifiers, API namespaces, or
database schemas), so whichever option is chosen swaps in cleanly.

## Blocker 2 — The "existing scaffold" is not in this repository

The brief lists an already-built scaffold (platform adapter pattern, product
readiness scanner, Claude API-powered fixer, llms.txt generator, approval queue,
Prisma schema, proven content-engine and product-photo-set skills). This repository
contains only:

- `AI_UGC_Ad_Kit_ALL_IN_ONE_PHONE_FRIENDLY.pdf`
- `README.md`

There is no code, no Prisma schema, no scaffold of any kind here. Either the
scaffold lives in a different repository (which needs to be added to this session's
scope) or it needs to be built from scratch — which changes the build plan and
timeline materially.

### Decision needed
- If the scaffold exists elsewhere: name the repository so it can be added to the
  session and used as the foundation, as the brief requires ("don't rebuild from
  scratch").
- If it doesn't exist in a repo: confirm a from-scratch build is acceptable.

## What happens next

As soon as both decisions land, the build proceeds in the brief's deliverable order:
(1) system architecture, (2) full skill taxonomy superset of the ~47-skill
competitive catalog, (3) task-spec JSON schema, (4) Haiku 4.5 / Sonnet 5 routing
rules, (5) worker prompt templates, (6) per-skill docs starting with the proven
content-engine and photo-set skills, (7) review checkpoint format — all as working
implementation on this branch.
