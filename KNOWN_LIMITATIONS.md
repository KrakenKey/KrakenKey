# Known Limitations

This document tracks current limitations and planned improvements in KrakenKey. Items are organized by category and roughly ordered by impact.

---

## Certificate Management

### Auto-renewal threshold is not configurable

The renewal window is set by plan: certificates on the free Starter plan are renewed 10 days before expiry, and certificates on paid plans (Pro, Business, Enterprise) 30 days before expiry. Certificates renewed by a connector use a window of at least 30 days on every plan. The threshold cannot be changed per certificate or per user. Auto-renewal itself can still be turned on or off for each certificate.

### No certificate download endpoint

PEM data is returned as JSON fields: `crtPem` (leaf) and `chainPem` (intermediates) in the certificate record from `GET /certs/tls/:id`, and `fullChainPem` (leaf plus intermediates) from `GET /certs/tls/:id/chain`. There is no download endpoint that returns a PEM file directly with appropriate `Content-Type` and `Content-Disposition` headers. The CLI (`krakenkey cert download`) and the GitHub Action write the files from these fields.

### No real-time status updates

There are no WebSocket or Server-Sent Events endpoints for push-based status updates. Alert channels (Slack, Teams, signed webhooks) receive outcome events such as `cert.issued`, `cert.renewed` and `cert.failed`, but intermediate states (`issuing`, `renewing`, a renewal waiting for a pending slot) are only visible by polling `GET /certs/tls/:id`.

---

## Cryptographic Key Support

### Limited ECDSA curve support

Only P-256 and P-384 curves are accepted for ECDSA CSRs. P-521 and other curves are rejected. RSA keys must be >= 2048 bits.

### No Ed25519/Ed448 support

CSRs using EdDSA key types (Ed25519, Ed448) are not supported. Only RSA and ECDSA key algorithms are accepted.

---

## Authentication & Authorization

### No token refresh mechanism

The OIDC login flow does not implement refresh tokens. When the session token expires, the user must re-authenticate through the full login flow.

### No warning before an API key expires

Short-lived keys (from a GitHub Actions OIDC exchange or issued to a connector) are deleted by an hourly job once they have been expired for an hour, and revoked keys are deleted 30 days after revocation. When an expired dashboard or CLI key is presented, the request is refused and the owner gets a security email, at most once per key per day. There is no warning before a key expires, and expired dashboard and CLI keys are not deleted: they stay in the key list and count toward the plan's API key limit until the user deletes them.

---

## Domain Verification

### Transient DNS failures can revoke domain verification

Daily re-verification marks a domain as unverified if the TXT record lookup fails, including due to transient DNS errors. There is no retry or grace period.

---

## Open-Source Contributor Experience

### OAuth login requires a client secret

KrakenKey authenticates via Authentik (OIDC). The OAuth client secret is not included in the repository. Contributors cannot use SSO login without obtaining a secret from a maintainer or setting up their own Authentik instance. See [CONTRIBUTING.md](CONTRIBUTING.md) for workarounds.

**Planned:** A dev auth bypass mode for local development.
