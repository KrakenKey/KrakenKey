# AGENTS.md

Instructions and context for AI agents working on the KrakenKey project.

## What is KrakenKey?

KrakenKey is a TLS certificate management and endpoint monitoring platform. It automates certificate issuance via Let's Encrypt using ACME DNS-01 challenges, and monitors TLS health on user-defined endpoints via a Go probe binary.

Users add a domain, set up two DNS records (TXT for ownership, CNAME to delegate ACME challenges), then submit CSRs to get certificates issued in ~4 minutes. Private keys never leave the user's device.

The probe component scans endpoints for TLS certificate status, expiry, chain validity, and connection health. It runs in three modes: standalone (local-only), connected (reports to KrakenKey API), and hosted (KrakenKey-operated infrastructure).

## Repository Layout

This is a monorepo with git submodules:

```
/krakenkey/
  app/              # Core application (submodule)
    backend/        # NestJS 11 REST API (TypeScript)
    frontend/       # React 19 + Vite 7 + Tailwind 4 (TypeScript)
    shared/         # Shared types and API route constants (@krakenkey/shared)
  cli/              # CLI tool (Go 1.27)
  web/              # Marketing site (Astro 7, static, Cloudflare Pages)
  probe/            # TLS endpoint monitoring probe (Go 1.27)
  actions/          # Custom GitHub Actions
    cert-action/    # Certificate management GitHub Action
  terraform-provider/ # Terraform/OpenTofu provider (Go, terraform-plugin-framework)
  connector/        # Customer-hosted connector: renews certs with local keys and deploys them (Go, plugins over gRPC)
  examples/         # Runnable examples: GitHub Actions, Terraform, host renewal (MIT-0)
  tools/            # AI agent skill definitions
    krakenkey-api/  # API tool definitions and workflows
    krakenkey-cli/  # CLI tool definitions and workflows
  .devcontainer/    # Local dev environment (Traefik + TLS + Postgres + Redis)
```

Production infrastructure (Terraform for AWS and Cloudflare, Docker Compose, deploy pipelines) lives in a separate private repository, not in this monorepo.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | NestJS 11, TypeORM, BullMQ (Redis), acme-client |
| Frontend | React 19, Vite 7, Tailwind 4, Axios |
| Database | PostgreSQL 18 |
| Cache/Queue | Redis 8 |
| Auth | Authentik (OIDC, with optional Microsoft account sign-in) + API keys (`kk_` prefix) + Service keys (`kk_svc_` prefix) + GitHub Actions OIDC exchange |
| API Docs | Swagger/OpenAPI (available at `/swagger-json`) |
| Marketing | Astro 7 (with Starlight for docs), custom CSS |
| CLI | Go 1.27, manual flag-based routing |
| Probe | Go 1.27, TLS scanning, JSON state file |
| Terraform provider | Go, terraform-plugin-framework; on the Terraform and OpenTofu registries as `krakenkey/krakenkey` |
| Connector | Go, hashicorp/go-plugin (out-of-process plugins over gRPC), Apache-2.0; released as signed archives and `ghcr.io/krakenkey/connector` with the aws-acm, azure-keyvault and azure-appgateway plugins built in |
| Infra | Terraform (AWS + Cloudflare), Docker Compose |
| CI/CD | GitHub Actions, GHCR container images |

## Development

### Package Manager

Always use `yarn`, not npm.

### Running Locally

The devcontainer provides a full environment with TLS via Traefik:

```bash
# Terminal 1 -- API
cd app/backend && yarn start:dev

# Terminal 2 -- Frontend
cd app/frontend && yarn dev --host
```

Access at `https://dev.krakenkey.io` (requires hosts file entry: `127.0.0.1 dev.krakenkey.io api-dev.krakenkey.io`).

### Testing

```bash
# Backend (Jest 30)
cd app/backend && yarn test

# Frontend (Vitest 4)
cd app/frontend && yarn test --run

# CLI (Go test)
cd cli && go test ./...

# Probe (Go test)
cd probe && go test ./... -race

# Terraform provider (Go test)
cd terraform-provider && go test ./...

# Connector (Go test)
cd connector && go test ./... -race
```

Always run tests after making changes. Tests must pass before work is considered complete.

### Type Checking

```bash
# Catches stricter Docker build errors (isolatedModules + emitDecoratorMetadata)
cd app/backend && npx tsc --noEmit
```

### Shared Library Changes

After modifying `app/shared/`, rebuild and reinstall:

```bash
cd app/shared && yarn build
rm -rf app/backend/node_modules/@krakenkey/shared && yarn install --check-files
```

The `@krakenkey/shared` package uses `file:` dependencies (copied, not symlinked).

### Pre-commit Hooks

gitleaks, hadolint, terraform fmt/validate, markdown lint, ESLint. Do not skip hooks (`--no-verify`).

### Lint and Type Errors

Resolve all TypeScript errors and ESLint warnings before considering work complete.

## API Overview

Base URL: `https://api.krakenkey.io` (production), `https://api-dev.krakenkey.io` (dev)

OpenAPI spec: `GET /swagger-json` (always available). Swagger UI: `GET /swagger` (dev only).

### Authentication

Five methods, all via `Authorization: Bearer <token>`:

1. **JWT** -- obtained through Authentik OAuth flow (`/auth/login` -> callback -> JWT). `GET /auth/login?source=microsoft` goes straight to Microsoft sign-in (work, school or personal account) and creates the KrakenKey account on first sign-in; `GET /auth/connect?source=microsoft` has the user sign in to an existing account first, then links the Microsoft account to it. The dashboard shows the Microsoft buttons only when `KK_MICROSOFT_LOGIN_ENABLED` is `true`.
2. **User API Key** -- persistent keys prefixed `kk_`, created in the dashboard or through the browser login (`/auth/device/*`, `krakenkey auth login --web`). Used by CLI and connected probes. A key can be limited to scopes (for example `certs:read`, `certs:renew`, `account:read`) and to specific domains, certificates and source IPs; keys without limits keep full access. A key limited only to certificates can read domains and endpoints but not change them (`403`).
3. **Service Key** -- internal keys prefixed `kk_svc_`, for hosted probe infrastructure. Seeded from `KK_PROBE_API_KEY` env var.
4. **GitHub Actions OIDC** -- a workflow exchanges its OIDC token at `POST /auth/github-oidc` for a short-lived `kk_` key. The token must match a trust policy the user created (repository id, allowed refs, environment, events, workflow file, scopes, allowed certificates). Runs started by `pull_request_target`, `workflow_run`, `check_run`, `check_suite`, `status`, `issue_comment`, `issues`, `discussion`, `discussion_comment`, `fork`, `watch` or `gollum` are refused unless the policy lists that event in `allowedEvents`, because people outside the repository can trigger them while the token still carries the branch's ref. Always send the policy's id (`trustId`; `trust-id` in cert-action): any account can add a policy for a repository, and without the id several matching policies give `409`. cert-action uses OIDC when no `api-key` input is set.
5. **Connector identity** -- a customer-hosted connector enrolls once with a one-time `kkce_` token from the dashboard and an ECDSA P-384 public key (`POST /connectors/enroll` with `keyAlgorithm: "ecdsa-p384"`; connectors from before P-384 support enroll with Ed25519, and rotate to P-384 on their own), then signs a timestamped, nonce-protected assertion at `POST /connectors/token` for a one-hour `kk_` key carrying the connector's scopes (`certs:read`, `certs:renew`) and certificate/domain restrictions. Revoking the connector, rotating its key, or editing its restrictions revokes its live keys.

The probe endpoints (`/probes/*`) accept either user API keys or service keys (dual auth). All other authenticated endpoints accept JWT or user API keys, except those marked "JWT only": API keys get `403` there (`@SessionOnly()`, enforced in `JwtOrApiKeyGuard`), so a key can't create or delete keys, change or delete the user, write to organizations, or start billing changes. A request made with an API key is never treated as admin. The full list is pinned in `backend/src/auth/decorators/session-only.decorator.spec.ts`.

In an organization each member has a role: `owner`, `admin`, `member` or `viewer`. Viewers are read-only: authenticated write routes return `403` for them, except those that only touch the caller's own credentials or account (API keys, trust policies, device login approval, revoking a connector, deleting a report's share link, profile and user record, leaving an organization), creating an organization, accepting or declining an invitation, feedback, probe reports and connector reports. Billing actions (checkout, portal, upgrade and its preview, and linking or activating a marketplace purchase) are for the organization owner only (`403` for other members). Members revoke only their own certificates; owners and admins can revoke any in the organization. The viewer exceptions are pinned in `backend/src/auth/decorators/roles.coverage.spec.ts`.

A member who leaves or is removed keeps their domains and certificates, but the domains become unverified with new TXT codes, and probe assignments shared with the other members end. A connector acts for the member who created it, so it stops renewing certificates of members it no longer shares an organization with, and all of them when that member becomes a viewer or the organization is deleted. `GET /organizations/:id/change-impact` lists what a change would affect.

### Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/` | No | API status, version and deployed `commit` |
| GET | `/health` | No | Liveness check |
| GET | `/health/readiness` | No | Readiness (DB, Redis, Authentik) |
| GET | `/metrics` | No | Prometheus metrics; blocked at the proxy, scraped internally |
| GET | `/auth/login` | No | Redirect to Authentik login; `?source=microsoft` goes straight to Microsoft sign-in |
| GET | `/auth/register` | No | Redirect to Authentik registration |
| GET | `/auth/connect` | No | Redirect that links an external account (`?source=microsoft`) to the account the user signs in to |
| GET | `/auth/logout-url` | No | Authentik end-session URL |
| GET | `/auth/callback` | No | OAuth callback (returns tokens); `401` for an expired or used code, `502` when Authentik fails |
| GET | `/auth/profile` | Yes | Current user profile with resource counts |
| PATCH | `/auth/profile` | Yes | Update profile / notification prefs |
| GET | `/auth/api-keys` | Yes | List API keys |
| POST | `/auth/api-keys` | JWT only | Create API key (returns `kk_...` once) |
| DELETE | `/auth/api-keys/:id` | JWT only | Revoke API key (listed for 30 more days with `?includeRevoked=true`) |
| POST | `/auth/confirm-auto-renewal` | Yes | Confirm auto-renewal intent |
| POST | `/auth/device/code` | No | Start a CLI browser login (device flow) |
| POST | `/auth/device/token` | No | Poll a browser login; returns a new API key once approved |
| GET | `/auth/device/:userCode` | JWT only | Show a pending browser login (approval page) |
| POST | `/auth/device/approve` | JWT only | Approve a browser login |
| POST | `/auth/device/deny` | JWT only | Deny a browser login |
| POST | `/auth/github-oidc` | OIDC | Exchange a GitHub Actions OIDC token for a short-lived API key |
| GET | `/auth/github-oidc/trusts` | Yes | List GitHub trust policies |
| POST | `/auth/github-oidc/trusts` | JWT only | Create a trust policy (pins the repository id) |
| DELETE | `/auth/github-oidc/trusts/:id` | JWT only | Delete a trust policy |
| GET | `/domains` | Yes | List domains |
| POST | `/domains` | Yes | Register domain |
| GET | `/domains/:id` | Yes | Get domain details |
| POST | `/domains/:id/verify` | Yes | Trigger DNS verification; `409` when the code changed during the lookup |
| DELETE | `/domains/:id` | Yes | Delete domain |
| GET | `/endpoints` | Yes | List monitored endpoints |
| POST | `/endpoints` | Yes | Create monitored endpoint (plan limit enforced); for a host and port you already monitor, updates it and adds the probes and regions |
| GET | `/endpoints/:id` | Yes | Get endpoint details |
| PATCH | `/endpoints/:id` | Yes | Update endpoint (sni, label, isActive; probeIds and hostedRegions replace the current assignments); all or nothing |
| DELETE | `/endpoints/:id` | Yes | Delete endpoint |
| POST | `/endpoints/:id/regions` | Yes | Add hosted probe region (hosted endpoint limit by plan; 1 on Starter) |
| DELETE | `/endpoints/:id/regions/:region` | Yes | Remove hosted probe region |
| GET | `/endpoints/:id/results` | Yes | Paginated scan results |
| GET | `/endpoints/:id/results/latest` | Yes | Latest scan result per probe |
| GET | `/endpoints/results/latest` | Yes | Latest scan result per probe for all endpoints, in one flat list (group by `endpointId`) |
| GET | `/endpoints/:id/results/export` | Yes | Export raw scan results (`?format=json` or `csv`) |
| POST | `/endpoints/:id/scan` | Yes | Request an on-demand scan (once per plan scan interval; `429` sooner) |
| GET | `/endpoints/probes/mine` | Yes | List your connected probes available for assignment |
| POST | `/endpoints/:id/probes` | Yes | Assign connected probes to an endpoint |
| DELETE | `/endpoints/:id/probes/:probeId` | Yes | Unassign a connected probe |
| POST | `/probes/register` | Dual | Register or heartbeat a probe |
| POST | `/probes/report` | Dual | Submit scan results |
| GET | `/probes/:probeId/config` | Dual | Fetch endpoint list for probe, including other organization members' endpoints it is assigned to |
| GET | `/certs/tls` | Yes | List certificates |
| POST | `/certs/tls` | Yes | Submit CSR for issuance, or `{ names, managedBy: "connector" }` for a pending certificate a connector issues |
| GET | `/certs/tls/:id` | Yes | Get certificate details |
| GET | `/certs/tls/:id/details` | Yes | Get parsed cert details (issued only) |
| GET | `/certs/tls/:id/chain` | Yes | Get parsed leaf and intermediate details plus `fullChainPem` |
| PATCH | `/certs/tls/:id` | Yes | Update cert (`autoRenew`, `managedBy`) |
| POST | `/certs/tls/:id/renew` | Yes | Renew certificate; optional `csrPem` body rotates the key, `?ifDue=true` skips when not due; `202` when it waits for a free pending slot |
| POST | `/certs/tls/:id/retry` | Yes | Retry failed issuance, or renew again after a failed renewal |
| POST | `/certs/tls/:id/revoke` | Yes | Revoke certificate |
| DELETE | `/certs/tls/:id` | Yes | Delete a `failed`, `revoked` or `awaiting_csr` cert |
| GET | `/notifications/channels` | Yes | List alert channels (Slack, Teams, signed webhook) |
| POST | `/notifications/channels` | Yes | Create an alert channel |
| PATCH | `/notifications/channels/:id` | Yes | Update an alert channel |
| DELETE | `/notifications/channels/:id` | Yes | Delete an alert channel |
| POST | `/notifications/channels/:id/test` | Yes | Send a test alert |
| POST | `/notifications/channels/:id/rotate-secret` | Yes | Rotate a webhook signing secret |
| GET | `/reports` | Yes | List portfolio reports |
| POST | `/reports` | Yes | Scan a list of hosts into a portfolio report |
| GET | `/reports/:id` | Yes | Get a report with results |
| GET | `/reports/:id/export` | Yes | Export a report as CSV |
| DELETE | `/reports/:id` | Yes | Delete a report |
| POST | `/reports/:id/share` | Yes | Create a read-only share link (expires after 30 days) |
| DELETE | `/reports/:id/share` | Yes | Revoke the share link |
| GET | `/public/reports/:token` | No | View a shared report |
| GET | `/public/reports/:token/export` | No | Export a shared report as CSV |
| POST | `/public-scan` | No | On-demand TLS scan; SSRF-protected, per-IP rate-limited |
| GET | `/users` | Yes | List users (admin only) |
| GET | `/users/:id` | Yes | Get user (own record or admin) |
| PATCH | `/users/:id` | JWT only | Update user (own record or admin; only an admin can change `email`) |
| DELETE | `/users/:id` | JWT only | Delete user, cascades, revokes their valid certificates and cancels their Stripe subscription (own record or admin); `409` while they own an organization or a marketplace bills them, `503` when Stripe can't be reached (nothing is deleted) |
| POST | `/organizations` | JWT only | Create organization |
| GET | `/organizations/invitations` | Yes | Your pending organization invitations (only `id` and `expiresAt`; the details are in the invitation email) |
| POST | `/organizations/invitations/view` | JWT only | Show the invitation for an emailed link (`{ "token" }`) |
| POST | `/organizations/invitations/accept` | JWT only | Accept an invitation with the token from its emailed link and join the organization |
| POST | `/organizations/invitations/:invitationId/decline` | JWT only | Decline an invitation |
| GET | `/organizations/:id` | Yes | Get org with members |
| PATCH | `/organizations/:id` | JWT only | Update org |
| DELETE | `/organizations/:id` | JWT only | Delete org (owner only) |
| POST | `/organizations/:id/members` | JWT only | Invite member: emails a one-time link (7 days) the user must accept; `503` when the email can't be sent, and nobody is invited; for a current member, changes the role |
| GET | `/organizations/:id/change-impact` | JWT only | What a change affects (`?change=member_leaves`, `member_becomes_viewer` or `organization_deleted`, `&userId=`): domains, certificates, connector certificates |
| GET | `/organizations/:id/invitations` | Yes | List the org's pending invitations (owner or admin) |
| DELETE | `/organizations/:id/invitations/:invitationId` | JWT only | Withdraw an invitation (owner or admin) |
| PATCH | `/organizations/:id/members/:userId` | JWT only | Update member role |
| DELETE | `/organizations/:id/members/:userId` | JWT only | Remove member |
| POST | `/organizations/:id/transfer-ownership` | JWT only | Transfer org ownership |
| GET | `/billing/plans` | Yes | Plans and billing intervals (`month`, `year`) that can be bought |
| POST | `/billing/checkout` | JWT only | Create Stripe checkout session (`plan`, `interval`) |
| GET | `/billing/subscription` | Yes | Get subscription status, including billing `interval`, `source`, `scheduledChange` and `graceEndsAt` |
| POST | `/billing/portal` | JWT only | Create Stripe portal session; `flow: switch_interval` moves between monthly and yearly |
| POST | `/billing/upgrade/preview` | Yes | Preview the prorated upgrade charge |
| POST | `/billing/upgrade` | JWT only | Upgrade subscription (charged at once, prorated) |
| POST | `/billing/webhook` | No | Stripe webhook (signature verified) |
| GET | `/billing/marketplace/status` | No | Whether plans are sold through Microsoft Marketplace (`enabled`) |
| POST | `/billing/marketplace/resolve` | JWT only | Look up a Microsoft Marketplace purchase from its landing page `token` |
| POST | `/billing/marketplace/activate` | JWT only | Link a Microsoft Marketplace purchase to the account (or its organization) and activate it |
| POST | `/billing/marketplace/webhook` | No | Microsoft Marketplace fulfillment webhook (Entra ID token verified) |
| GET | `/billing/aws-marketplace/status` | No | Whether plans are sold through AWS Marketplace (`enabled`) |
| GET | `/billing/aws-marketplace/register` | No | Static page for a browser that opens the fulfillment URL; also answers AWS's URL check |
| POST | `/billing/aws-marketplace/register` | No | AWS Marketplace fulfillment URL: resolves the `x-amzn-marketplace-token` form field with AWS, then redirects (`303`) to the dashboard's `/aws-marketplace` page |
| POST | `/billing/aws-marketplace/resolve` | JWT only | Look up a resolved AWS purchase by its `registration` id |
| POST | `/billing/aws-marketplace/link` | JWT only | Link an AWS purchase to the account (or its organization) |
| DELETE | `/billing/aws-marketplace/pending` | JWT only | Remove a linked AWS purchase still waiting for its entitlement (cancels nothing in AWS) |
| POST | `/feedback` | Yes | Submit feedback |
| GET | `/connectors` | Yes | List connectors (with deployment counts) |
| POST | `/connectors` | JWT only | Create a connector; returns a one-time enrollment token |
| GET | `/connectors/:id` | Yes | Get a connector and its deployments |
| PATCH | `/connectors/:id` | JWT only | Rename, or change scopes and restrictions (revokes live keys) |
| DELETE | `/connectors/:id` | JWT only | Revoke a connector and its live keys |
| POST | `/connectors/:id/enrollment-token` | JWT only | New enrollment token for a connector that has not enrolled |
| GET | `/connectors/deployments` | Yes | Deployments for one certificate (`?certificateId=`) |
| POST | `/connectors/enroll` | Token | Enroll with a one-time token and an ECDSA P-384 (or older Ed25519) public key |
| POST | `/connectors/token` | Signed | Exchange a signed assertion for a one-hour API key |
| POST | `/connectors/rotate` | Signed | Rotate the connector's identity key |
| POST | `/connectors/report` | Connector key | Report per-target deployment state |
| PUT | `/connectors/config` | Connector key | Share a read-only summary of the connector's config (allowlisted settings only) |
| DELETE | `/connectors/config` | Connector key | Delete the shared config summary |

"Dual" auth means the endpoint accepts either a user API key (`kk_`) or a service key (`kk_svc_`). "OIDC" means the bearer token is a GitHub Actions OIDC token, not a KrakenKey credential. "Token" and "Signed" routes take no bearer: they carry an enrollment token or a signature in the body, verified with the algorithm stored for the connector (ECDSA P-384 with SHA-384, or Ed25519). "Connector key" means a short-lived key issued to a connector.

The `/billing/marketplace/*` (Microsoft) and `/billing/aws-marketplace/*` routes serve the dashboard's `/marketplace` and `/aws-marketplace` landing pages and the marketplaces themselves, so they are left out of `/swagger-json`. Apart from the two `status` routes, `GET /billing/aws-marketplace/register` and `DELETE /billing/aws-marketplace/pending`, they return `404` unless the installation sells through that marketplace (`KK_MARKETPLACE_ENABLED`, `KK_AWS_MARKETPLACE_ENABLED`). The Microsoft webhook answers whenever the Entra tenant and client ids are set, so existing subscriptions stay managed with sales off.

### Error Format

All errors follow this structure:

```json
{
  "statusCode": 400,
  "message": "Invalid CSR PEM format",
  "error": "Bad Request",
  "timestamp": "2026-03-24T10:30:00.000Z",
  "path": "/certs/tls"
}
```

Validation errors return `message` as an array of strings. Branch on `statusCode`, not on `error`. An unexpected `500` always says `Internal server error`; the details are only in the API log.

A `503` is temporary and carries a `Retry-After` header (seconds): the API can't reach its database, its queue or another service it needs. It does not mean the request or the key was rejected, so wait and send it again. While only the queue is down, reads keep working and a renewal is accepted with `"queued": true`.

A malformed id in the URL gets `400` with `The id in the URL is not valid`; an id that doesn't exist, or isn't yours, gets `404`. A request body the API can't read gets `400` (malformed JSON, or a compressed body that doesn't decompress), `413` (too large: 100 kB, or 2 MB for probe reports, connector reports and config summaries, before and after decompression) or `415` (unknown `Content-Encoding` or charset).

Plan limit errors return `402` (domains, API keys, certificates, connectors, alert channels, GitHub OIDC trust policies, organization members, and creating an organization on Starter) or `403` (monitored endpoints, hosted regions and hosted endpoints, hosts per report), with a readable `message` such as `Monthly certificate limit reached`. On top of the standard fields, they carry `code: "plan_limit_exceeded"` and, where they apply, `limit`, `current`, `plan` and `upgradeTo` (the next plan up; `enterprise` from Business). The connector, alert channel, trust policy and member limits always include `upgradeTo` and a message that names it:

```json
{
  "statusCode": 402,
  "message": "Connector limit reached: the Starter plan includes 1. Upgrade to Pro for 5.",
  "error": "Payment Required",
  "code": "plan_limit_exceeded",
  "limit": 1,
  "current": 1,
  "plan": "free",
  "upgradeTo": "pro"
}
```

Existing resources over a limit keep working (for example after a downgrade); only creating another one is refused. Requests that count against a limit run one at a time per account or organization; one that waits longer than 5 seconds gets `409` (`Another change to this account is in progress. Try again in a moment.`).

### Rate Limiting

Tier-aware and counted per route. JWT and user API key callers are tracked by user ID, with an API key counted against its owner at the owner's plan tier, so all of a user's keys share one bucket. Service keys, unknown keys, unauthenticated callers and every request to a public route are tracked by client IP (IPv6 by /64 network). Details: [app/docs/RATE_LIMITING.md](https://github.com/KrakenKey/app/blob/main/docs/RATE_LIMITING.md).

| Tier | Public | Reads | Writes | Expensive | Renewals |
|------|--------|-------|--------|-----------|----------|
| free | 30/min | 60/min | 20/min | 5/hr | 10/hr |
| pro | 60/min | 300/min | 60/min | 30/hr | 120/hr |
| business | 120/min | 600/min | 120/min | 60/hr | 300/hr |
| enterprise | 120/min | 1000/min | 200/min | 100/hr | 600/hr |

Expensive operations: cert issuance, retry, revocation, domain verification. Renewals (`POST /certs/tls/:id/renew`) have their own allowance; `ifDue=true` calls count even when nothing is due.

Connector routes have their own limits: `POST /connectors/enroll` and `/connectors/rotate` 10/min per IP, `POST /connectors/token` 60/min per IP, `POST /connectors/report` 60/hour per connector, and `PUT /connectors/config` a separate 60/hour per connector.

A `429` carries a `Retry-After` header (seconds); back off for at least that long. Allowed responses carry `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset`.

Separately, 10 requests with a failed API key from one IPv4 address or IPv6 /64 network within 15 minutes lock it out of API key auth for 15 minutes (also `429`, message `Too many failed API key attempts`). An agent looping on a bad or revoked key will lock itself out; stop on the first `401` instead of retrying. A `503` with `Too many API keys are being checked` is temporary: retry after a few seconds.

### Plan Limits

Plan ids are `free`, `pro`, `business` and `enterprise`. The free plan is called **Starter** in the dashboard, emails and API messages; its id stays `free`. Pro is $29/month or $290/year and Business $149/month or $1,490/year. Enterprise is sold by quote; its limits are set per agreement.

| Resource | Starter (`free`) | Pro | Business | Enterprise |
|----------|------------------|-----|----------|------------|
| Domains | 3 | 15 | 100 | custom |
| API keys | 2 | 10 | 50 | custom |
| Certs/month | 5 | 100 | 1,000 | custom |
| Total active certs | 10 | 150 | 1,000 | custom |
| Concurrent pending (renewals past it wait) | 2 | 10 | 50 | custom |
| Renewal window | 10d | 30d | 30d | 30d |
| Monitored endpoints | 3 | 50 | 300 | custom |
| Connected probe scan interval (shortest) | 60m | 15m | 1m | 1m |
| Hosted probe regions | 1 | all running | all running | all running |
| Hosted endpoints | 1 | 25 | 150 | custom |
| Hosted scan interval | 60m | 30m | 5m | 1m |
| Scan result retention | 7d | 30d | 90d | 90d |
| Hosts per report | 25 | 250 | 1,000 | 1,000 |
| Connectors (active) | 1 | 5 | 50 | custom |
| Alert channels | 1 | 5 | 25 | custom |
| GitHub OIDC trust policies | 2 | 10 | 50 | custom |
| Organization members (owner included) | no organizations | 3 | unlimited | unlimited |

Counts are pooled across an organization's members. The monthly count includes issued certificates that were deleted since. Every plan includes hosted monitoring: Starter gets one hosted endpoint, so it can try KrakenKey's hosted probes (US East today) without a probe of its own. `GET /probes/:probeId/config` returns each endpoint's `interval` from its owner's plan, and `POST /probes/report` skips results that arrive sooner than that (counted in `tooSoon`).

### Billing

A paid plan is billed by Stripe (checkout in the dashboard), Microsoft Marketplace or AWS Marketplace. `GET /billing/subscription` says which in `source` (`stripe`, `marketplace` for Microsoft, `aws_marketplace`), with the marketplace's own state in `marketplaceStatus`. A subscription a marketplace bills is changed or canceled there (Azure portal, AWS Marketplace console): `POST /billing/portal` and `POST /billing/upgrade` return `409` for it.

An account, or the organization it belongs to, has at most one live subscription. `POST /billing/checkout` returns `409` when there already is one (upgrade it or use the billing portal instead), while its first payment is still processing, while a marketplace bills the account or a marketplace purchase is being activated or waits for AWS to confirm it, and when the same checkout was just started.

A plan applies only once its first payment clears: a checkout paid by bank debit, or by a card waiting for authentication, leaves the subscription `incomplete` with Starter limits until Stripe activates it. After a failed renewal payment the subscription is `past_due` and keeps its paid limits for 14 days from the first failure (30 days when Microsoft suspends a Marketplace subscription); `pastDueSince` and `graceEndsAt` give the dates, and the owner gets one payment-failed email. It drops to Starter when the grace period ends, when the subscription becomes `unpaid`, or when it is canceled. An AWS Marketplace plan stops applying 24 hours after the end of its contract term unless AWS reports a renewal.

`scheduledChange` (`plan`, `interval`, `effectiveAt`) reports a downgrade or a yearly-to-monthly switch that the billing portal scheduled for the end of the period. It is `null` when nothing is scheduled, for marketplace subscriptions, and when Stripe can't be reached; a pending cancellation shows in `cancelAtPeriodEnd` instead. An upgrade cancels the scheduled change (the preview says so in `cancelsScheduledChange`) and a pending cancellation. `POST /billing/upgrade` charges the prorated amount at once and changes nothing when the payment fails (`402`); send the preview's `prorationDate` so the charge matches the preview.

### Certificate Lifecycle

```
awaiting_csr -> pending  (connector sends its CSR via renew)
pending -> issuing -> issued -> renewing -> issued (renewed, or renewal failed: same cert, renewalFailedAt set)
                  \-> failed  (retry or delete possible)
failed -> pending  (retry, or the connector sends a new CSR via renew)
issued -> revoking -> revoked (delete possible)
```

Issuance is asynchronous via BullMQ. Typical time: 2-5 minutes. Poll `GET /certs/tls/:id` for status. At most two requests of an account or organization run at the same time, and requests that share a name run one after another; the rest wait their turn.

Renewals replace a certificate, so they don't count toward the monthly or total active limits and are never refused for a plan limit. A started renewal takes one of the account's concurrent pending slots, shared with new requests. When they are all in use, the renewal waits: `POST /certs/tls/:id/renew` returns `202` with `"queued": true`, the status is `renewing` and `renewalQueuedAt` is set. It starts on its own, oldest first, as earlier requests finish, and nothing is sent to the CA until then. Keep polling `GET /certs/tls/:id`; don't call renew again: while a renewal runs or waits, renew returns `409`, or `200` with `"skipped": true, "reason": "in_progress"` under `?ifDue=true` (nothing changes; `krakenkey cert renew --if-due` exits 0, or with `--wait` waits for that renewal). A certificate whose renewal is still waiting can be revoked (the waiting renewal is dropped). A request whose job is lost is recovered after 30 minutes: a renewal goes back into the queue (at most twice; the third time it loses its job it is recorded as a failed renewal), a new certificate to `failed` with a reason and the usual failure email, so retry works. An interrupted revocation is finished then too; after three failed attempts the certificate goes back to `issued` with the CA's answer in `failureReason`.

A renewal never removes the current certificate: `crtPem`, `chainPem` and `expiresAt` stay readable while it runs and are only replaced on success. If it fails while the current certificate is still valid, the status goes back to `issued` with the same PEM, `renewalFailedAt` set and the error in `failureReason`; if the renewal used a new CSR, the CSR of the kept certificate is put back. Downloads, expiry alerts and ARI checks keep working, and the next automatic attempt is not before 20 hours after the failure, or a quarter of the time left until expiry (or the end of a CA early-replacement window) when that is sooner, but at least 2 hours after it; an hourly job renews it again then if it is due (`renewAfter` shows that time, and `?ifDue=true` skips as `not_due` with `retryAfter` until then). Requesting a renewal, or revoking, clears both fields, so after renewing, treat `issued` with `renewalFailedAt` set (and an unchanged `crtPem`) as a failed renewal, not a success. `POST /certs/tls/:id/retry` on such a certificate renews it again (`certs:renew` for a scoped key). Only a renewal whose certificate had already expired ends `failed`. Renew and retry need every name to be under a verified domain of the owner or their organization.

Renewal timing follows the plan's renewal window (10 days before expiry on Starter, the free plan; 30 days on Pro, Business and Enterprise). The API also checks ACME Renewal Information (ARI, RFC 9773) hourly: if the CA asks for early replacement, for example ahead of a mass revocation, the certificate is renewed early and the user gets a `cert.replacement_requested` alert. ARI never delays a renewal the plan window would trigger. Expiry warnings go out daily while a certificate is inside the window, whoever renews it; with auto-renewal off, on the window's first day and 14, 7, 3, 2, 1 and 0 days before expiry.

Every certificate reports `renewAfter`, the time it will be renewed. A certificate marked `managedBy: "connector"` is never renewed by KrakenKey itself: a customer-hosted connector renews it with a new key and CSR once `renewAfter` passes, using a window of at least 30 days that also follows the CA's suggested ARI window. A pending certificate (`awaiting_csr`, created with `names` and no CSR) is issued by the connector's first `renew` call with its own CSR; the names must match `requestedNames`. When issuance fails, the connector's next `renew` with a new CSR for the same names issues it again, at most once an hour.

### Certificate Chain

An issued cert's PEM data comes from two places:

- `GET /certs/tls/:id` returns the cert record, including `crtPem` (leaf only) and `chainPem` (intermediates only).
- `GET /certs/tls/:id/chain` returns parsed chain info plus the concatenated full chain:

```json
{
  "leafCert": { "...": "parsed leaf details, same shape as /certs/tls/:id/details" },
  "intermediates": [
    { "serialNumber": "...", "issuer": "...", "subject": "...", "validFrom": "...", "validTo": "...", "fingerprint": "..." }
  ],
  "fullChainPem": "-----BEGIN CERTIFICATE-----..."
}
```

`fullChainPem` is leaf + intermediates. Most web servers (nginx, Caddy, HAProxy) expect the full chain. The CLI (`cert download --format cert|chain|fullchain`, `--chain-out`, `--fullchain-out`) and GitHub Action (`cert-path`, `chain-path`, `fullchain-path`) expose the same three forms.

### Issuance Notes for Agents

- **Retrying is safe.** Submitting the same CSR again within 15 minutes returns the original cert instead of creating a second one. If the first request is still being created, the retry gets `409 Conflict`; wait and poll.
- **CNAME delegation is checked before the ACME order.** If `_acme-challenge.<domain>` has no CNAME to KrakenKey's auth zone, or points elsewhere, the cert goes to `failed` on the first attempt with a message naming the exact record to create. Fix DNS, then `POST /certs/tls/:id/retry`. Do not loop on retry without changing DNS.
- **Failed issuances retry automatically** (3 attempts, ~5s and ~10s apart) unless the failure is permanent: invalid CSR, missing or wrong CNAME delegation, CA policy or CAA refusal, deactivated ACME account, or a CA rate limit that lasts longer than two minutes (`failureReason` says when to try again).
- **A CSR can hold at most 100 names** (`400` above that).

### PKI Advisories

Developments in the public CA/browser ecosystem relevant to agents working on cert issuance or DNS automation:

- **SC-098v2 (CAA RFC 8657)** — CA enforcement of `accounturi`/`validationmethods` CAA parameters is mandatory from March 2027. If a user's CAA record sets `validationmethods`, it must include `dns-01` for KrakenKey issuance to keep working.
- **Chrome EKU separation** — enforced 2026-06-15; public serverAuth/clientAuth intermediates split. Let's Encrypt (KrakenKey's issuer) is unaffected.
- **CT mandatory logging** — enforced 2026-06-15; all publicly-trusted certs are CT-logged with no opt-out. Already true for Let's Encrypt certs KrakenKey issues.
- **Let's Encrypt Merkle Tree Certificates** — announced 2026-06-03 as LE's post-quantum issuance path; staging late 2026, production 2027. MTC does not use the `chain.pem`/`fullchain.pem` model above — `GetCertChain()`, the CLI chain flags, and the GitHub Action `chain-path`/`fullchain-path` outputs will need a compatibility pass before LE's production MTC rollout.
- **Mozilla Root Store Policy v3.1** — effective 2026-07-01; adds mass revocation planning (ballot SC-089), CP/CPS documentation, and a five-year root key age cap. No direct action needed for KrakenKey as a Let's Encrypt subscriber, but relevant context if evaluating additional CAs.
- **HARICA CP/CPS drift, two chained mass revocations** — July 2026: a clientAuth EKU lapse forced 66,105 revocations (July 20), then a missing OCSP AIA pointer forced mass replacement by July 25. Not KrakenKey's issuer (Let's Encrypt); KrakenKey's hourly ARI checks (see Certificate Lifecycle) cover forced renewals like these. Tracked in web PR #42.
- **FreeRDP TLS certificate validation bypass (CVE-2026-66402)** — fixed in FreeRDP 3.29.0 (August 1, 2026): three flaws in FreeRDP's server-certificate matching (embedded-NUL SAN truncation, a CN fallback that ignores a non-matching SAN, and IP-literal targets checked against DNS SAN instead of `iPAddress` SAN) let a certificate that doesn't match the target host pass validation. Not a KrakenKey issuance defect — the bug is client-side matching logic, and correct issuance can't compensate for it — but relevant if any docs or examples ever point users at FreeRDP-based gateways (e.g., Guacamole, Remmina) using KrakenKey-issued certs. Tracked in web PR #44.
- **SC100 (DNSSEC validation consolidation)** — CA/Browser Forum ballot passed 2026-08-06; consolidates scattered DNSSEC validation language into BR Section 4.2.2.2 and clarifies that mandatory DNSSEC validation applies only to a CA's Primary Network Perspective, not the Remote Network Perspectives used for Multi-Perspective Issuance Corroboration. No behavior change for CAs — a reorganization and clarification of the existing SC-085v2 requirement (mandatory since March 2026). Relevant context if a user reports a DNS-01 renewal failure on a DNSSEC-signed zone: a `SERVFAIL` from the CA's primary perspective (e.g., during a DS/DNSKEY rollover) is a hard issuance block regardless of what other perspectives observe. Tracked in web PR #46.

### Probe Modes

| Mode | Auth | Endpoint Source | Results Storage | Use Case |
|------|------|----------------|-----------------|----------|
| standalone | None | Local YAML config | Local JSON state | OSS self-monitoring |
| connected | User API key (`kk_`) | API or local config | API | Customer self-hosted probe |
| hosted | Service key (`kk_svc_`) | API (by region) | API | KrakenKey-operated infrastructure |

## CLI Overview

The `krakenkey` CLI (`cli/` directory) provides terminal access to all KrakenKey API features.

### Installation

```bash
# From source
cd cli && go build -o krakenkey ./cmd/krakenkey

# Homebrew (macOS, Linux)
brew install krakenkey/tap/krakenkey

# Debian/Ubuntu and Fedora/RHEL: signed apt and dnf repositories at
# https://packages.krakenkey.io (setup steps in the docs site's CLI install guide)

# Pre-built binaries via GitHub Releases (goreleaser): krakenkey_<version>_<os>_<arch>.tar.gz, .deb, .rpm
```

### Authentication

```bash
krakenkey auth login --web               # Approve in the browser; saves a new API key
krakenkey auth login --api-key kk_...    # Save an existing API key to config
krakenkey auth status                     # Show current user
krakenkey auth logout                     # Remove stored key
```

Config stored at `~/.config/krakenkey/config.yaml`. API key can also be set via `KK_API_KEY` env var. On non-Windows systems, the CLI refuses to load or save the config file if its permissions are broader than `0600` (fix: `chmod 600 ~/.config/krakenkey/config.yaml`).

### Commands

| Command | Subcommands | Description |
|---------|-------------|-------------|
| `auth` | login (`--web` for browser approval), logout, status, keys (list; create/delete need a dashboard session) | Authentication and API key management |
| `domain` | add, list, show, check, verify, delete | Domain registration, DNS record checks and verification |
| `cert` | issue, submit, list, show, download, renew, revoke, retry, update, delete | Certificate lifecycle |
| `endpoint` | add, list, show, enable, disable, delete, scan, probes, region (add/remove), probe (add/remove) | Endpoint monitoring |
| `account` | show, plan | Account and subscription info |
| `version` | - | Print version (`dev` for unversioned builds) |

### Output Formats

```bash
krakenkey --output json domain list   # Machine-readable JSON
krakenkey domain list                  # Human-readable table (default)
krakenkey --no-color domain list       # Plain text without ANSI colors
```

### Global Flags

| Flag | Env Var | Description |
|------|---------|-------------|
| `--api-url` | `KK_API_URL` | API base URL |
| `--api-key` | `KK_API_KEY` | API key |
| `--output` | `KK_OUTPUT` | Output format: text or json |
| `--no-color` | `NO_COLOR` | Disable colored output |
| `--verbose` | - | Accepted but currently has no effect |
| `--version` | - | Print version and exit |

Global flags must come **before** the command (`krakenkey --output json domain list`). After the command they are ignored or rejected.

### Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 2 | Authentication error (401). A 403 exits 1 |
| 3 | Not found (404) |
| 4 | Rate limited (429) |
| 5 | Config error (no API key, bad config file permissions) |

Some errors are wrapped before they reach the exit handler (e.g. the submit step of `cert issue`), and those currently exit `1` instead of the specific code. Agents should read the error message too, not only the exit code.

## Key Patterns

- **Environment variables**: all prefixed `KK_` (e.g., `KK_DB_HOST`, `KK_API_PORT`)
- **Guards**: TierAwareThrottlerGuard is global (`APP_GUARD`); JwtOrApiKeyGuard, RoleGuard and ServiceOrUserKeyGuard are applied per controller or route, so a route without them is unauthenticated
- **Global pipe**: ValidationPipe (whitelist: true, transform: true -- strips unknown properties)
- **Global filter**: HttpExceptionFilter (standard error format above)
- **Migrations**: auto-run on startup (`migrationsRun: true`, `synchronize: false`)
- **ACME DNS strategy**: CloudflareDnsStrategy / Route53DnsStrategy (strategy pattern)
- **Frontend state**: React Context (AuthContext, DomainsContext) with Axios interceptors
- **CSR generation**: client-side only (Web Crypto API in browser, Go crypto stdlib in CLI)
- **Endpoint monitoring**: Go probe binary scans TLS endpoints; NestJS API receives and stores results, including the negotiated key exchange group (`keyExchange`, `keyExchangePostQuantum`, true for hybrid ML-KEM groups such as `X25519MLKEM768`) and the certificate's ECDSA curve (`certKeyCurve`)
- **Dual auth**: Probe endpoints accept user API keys or service keys via ServiceOrUserKeyGuard
- **Cron jobs**: ARI renewal-info checks (hourly), expired short-lived key purge (hourly at :15), leftover ACME challenge record cleanup (hourly at :50), domain re-verification (2 AM), probe staleness detection (3 AM), old report and expired share link cleanup (3:30 AM), scan result retention cleanup (4 AM), revoked key purge (4:30 AM), cert expiry monitoring (6 AM), failed renewal retries (hourly), stuck organization deletion recovery (hourly at :35), activation reminder emails (10 AM), stale connector check (hourly), queued renewal starts and recovery of stuck requests and revocations (every minute), AWS Marketplace license reconcile (hourly at :25), funnel gauges and first payments (every 5 minutes), old funnel event cleanup (4:45 AM), funnel digest (Mondays 7:30 AM)
- **Funnel tracking**: `src/funnel/` stamps first milestones on `user` and logs events in `funnel_events` (kept 400 days, never blocks the action it records). Accounts matching `KK_INTERNAL_USER_EMAILS` are left out; `KK_OPS_NOTIFY_EMAIL` gets notices for the events in `KK_OPS_NOTIFY_EVENTS`, a Monday digest and refund notices for duplicate subscriptions
- **Alerts**: notification events (including `deploy.failed` and `connector.stale` from connectors) go to email (per-user preferences) and to alert channels (Slack, Teams, HMAC-signed webhooks); outbound URLs pass the shared SSRF check in `common/net/ssrf.ts`

## Writing Style

When generating user-facing content: avoid em dashes, "delve", "leverage", "elevate", "streamline", "robust", "seamless", and other patterns commonly associated with AI-generated text. Write naturally and directly.

## AI Agent Skills

See [tools/](tools/) for structured skill definitions that AI agents can use:

- **[krakenkey-api](tools/krakenkey-api/)** -- Tool definitions and workflows for the KrakenKey REST API: certificate lifecycle and chain download, domain verification, endpoint monitoring, connected probes, public scan, organizations, users, and billing. Its README lists the routes without a tool.
- **[krakenkey-cli](tools/krakenkey-cli/)** -- Tool definitions and workflows for the `krakenkey` CLI (v0.9.2). Covers all commands: auth, domain, cert, endpoint, account, and version.

When the API or CLI changes, update the matching `tools/` files in the same release. The definitions are checked against `app` main and the latest `cli` release, so drift shows up as wrong paths or missing flags for agents.
