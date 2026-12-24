# KrakenKey CLI Workflows

Common multi-step workflows using the `krakenkey` CLI (v0.9.2). See [README.md](README.md) for global flags, output formats, and exit codes.

Global flags (`--output`, `--api-key`, `--api-url`, `--no-color`) go **before** the command.

## 1. Install and Authenticate

```bash
# Install with Homebrew (macOS, Linux)
brew install krakenkey/tap/krakenkey
# or a .deb / .rpm package from https://github.com/KrakenKey/cli/releases
sudo apt install ./krakenkey_<version>_linux_amd64.deb
# or build it yourself
go install github.com/krakenkey/cli/cmd/krakenkey@latest

krakenkey version

# Option A: browser approval (preferred for agents working with a person).
# Prints a link and code to stderr; the user approves in the dashboard and the
# new key is saved to ~/.config/krakenkey/config.yaml. Waits up to 10 minutes,
# so run it in the background and send the user the link.
krakenkey auth login --web --no-browser > /tmp/krakenkey-login.log 2>&1 &
sleep 3; cat /tmp/krakenkey-login.log

# Option B: env var (preferred for CI; nothing is written to disk)
export KK_API_KEY=kk_abc123...

# Option C: save an existing key to the config file
# (the key is checked against the API before it is saved)
krakenkey auth login --api-key kk_abc123...

# Confirm the key works
krakenkey auth status
```

If any command fails with `config file has insecure permissions` (exit 5), the config file is readable or writable by group or other users. Fix it and rerun:

```bash
chmod 600 ~/.config/krakenkey/config.yaml
```

## 2. JSON Output for Scripting

Use `--output json` (or `export KK_OUTPUT=json`) whenever the output will be parsed. Text mode is for humans only.

```bash
# Endpoint hosts
krakenkey --output json endpoint list | jq -r '.[].host'

# Status of one certificate
krakenkey --output json cert show 42 | jq -r '.status'

# Verified domains only
krakenkey --output json domain list | jq '[.[] | select(.isVerified)]'
```

Errors are written to stderr as `{"error":"..."}` and warnings as `{"warning":"..."}`. Delete and remove commands, `auth login --api-key`, and `auth logout` print nothing on success, so check the exit code. Informational notes are not printed in JSON mode; read the fields instead (for example `skipped`, `reason`, `retryAfter` and `savedFiles` from `cert renew --if-due --wait`).

## 3. Domain Setup (TXT + CNAME)

Each domain needs two DNS records before a certificate can be issued:

1. A **TXT** record at the domain itself, proving ownership.
2. A **CNAME** from `_acme-challenge.<domain>` to KrakenKey's ACME zone, so KrakenKey can answer DNS-01 challenges. The target is the domain with dots replaced by dashes, under `acme.krakenkey.io`.

```bash
# Register the domain; JSON includes the ID and both records
krakenkey --output json domain add example.com | jq -r '.id, (.dnsRecords[] | "\(.type) \(.name) \(.value)")'
# <domain-id>
# TXT example.com krakenkey-site-verification=<hex>
# CNAME _acme-challenge.example.com example-com.acme.krakenkey.io
```

Create these records at the DNS provider:

```text
example.com.                  TXT    "krakenkey-site-verification=<hex>"
_acme-challenge.example.com.  CNAME  example-com.acme.krakenkey.io.
```

Every name in the certificate needs its own `_acme-challenge` CNAME. For example, a cert that also covers `www.example.com` needs `_acme-challenge.www.example.com. CNAME www-example-com.acme.krakenkey.io.` A wildcard (`*.example.com`) uses the same `_acme-challenge.example.com` record as its base domain.

`domain add` prints the TXT and the CNAME for the domain itself. Check every name the certificate will cover before continuing; `--wait` re-checks every 30 seconds until all records are in place:

```bash
krakenkey --output json domain check example.com www.example.com --resolver 1.1.1.1 --wait
```

Each record comes back as `ok`, `missing`, `wrong` (with the current target in `found`), `conflict` (TXT records where the CNAME must go), `unregistered` or `skipped` (no API key, so the TXT isn't checked). The command exits 1 until everything is `ok`.

Then verify ownership:

```bash
krakenkey domain verify <domain-id>
```

`domain verify` checks the TXT record only. It exits 1 if the record is not found yet; wait for DNS propagation and run it again. The CNAME is checked later, when a certificate is issued (see section 5).

## 4. Issue a Certificate

The CLI generates the private key and CSR locally. The key never leaves the machine. Issuance usually takes a few minutes.

### Issue and wait

```bash
krakenkey cert issue --domain example.com --san www.example.com --wait
```

This writes, in the current directory:

| File | Contents |
|------|----------|
| `example.com.key` | Private key (mode 0600) |
| `example.com.csr` | CSR |
| `example.com.crt` | Leaf certificate, written after issuance |
| `example.com.chain.crt` | Intermediate chain, written after issuance |
| `example.com.fullchain.crt` | Leaf + intermediates, written after issuance |

The key and CSR are written before the request is sent, unless there is already a key at `--key-out`. In that case (CLI v0.9.2 and later) the new key waits at `<key-out>.pending` and all files are installed together once the certificate is issued, so a server keeps working until then. If the request is refused, the old key stays and the pending one is removed; if issuance fails or the wait times out, the error gives the command that finishes the job.

Most web servers (nginx, Caddy, HAProxy) want the full chain. Override paths as needed:

```bash
krakenkey cert issue --domain example.com --wait \
  --key-out /etc/ssl/private/example.com.key \
  --fullchain-out /etc/ssl/certs/example.com.fullchain.crt
```

`--wait` polls every 15s for up to 10m (`--poll-interval`, `--poll-timeout`). If it times out, the CLI exits 1 but does not cancel anything; keep polling with `cert show` and fetch the files with `cert download`.

Files are replaced only once all of them are ready; if one can't be written, none is replaced and the command exits 1. If you pass `--chain-out` or `--fullchain-out` and that file can't be fetched, the command exits 1 after saving the leaf, and the error gives the `cert download` command to fetch the chain later. Without those flags a missing chain file is only a warning.

Auto-renewal is on by default. To turn it off at issuance, pass `--auto-renew=false` (CLI v0.8.1 and later). Always use the `=` form: `--auto-renew false` with a space turns it on.

### Issue, poll, download (scripted)

Without `--wait`, only the key and CSR are written; a key that was already there is kept as `<key-out>.bak`. Poll the status and download when it reaches `issued`:

```bash
export KK_OUTPUT=json

CERT_ID=$(krakenkey cert issue --domain example.com | jq -r '.id')

while :; do
  STATUS=$(krakenkey cert show "$CERT_ID" | jq -r '.status')
  case "$STATUS" in
    issued) break ;;
    failed|revoked) echo "certificate $CERT_ID is $STATUS" >&2; exit 1 ;;
  esac
  sleep 15
done

krakenkey cert download "$CERT_ID" --format fullchain --out ./example.com.fullchain.crt
krakenkey cert download "$CERT_ID" --out ./example.com.crt
```

### Submit an existing CSR

```bash
krakenkey cert submit --csr ./my-request.csr --wait \
  --out ./my-cert.crt --fullchain-out ./my-cert.fullchain.crt
```

Default output names use the CSR's CN (`<cn>.crt`, `<cn>.chain.crt`, `<cn>.fullchain.crt`).

## 5. When Issuance Fails

Before contacting the CA, KrakenKey checks that `_acme-challenge.<name>` is a CNAME to the expected target for every name in the CSR. If the CNAME is missing or points somewhere else, the certificate fails right away, with no retries, and the failure notification email names the exact record to create or fix:

```text
ACME challenge delegation missing: no CNAME found at _acme-challenge.example.com. Create a CNAME record from _acme-challenge.example.com to example-com.acme.krakenkey.io, then request the certificate again (if you just created it, allow a few minutes for DNS to update).
```

A CNAME that points to the wrong target fails with `ACME challenge delegation mismatch: ... points to ..., expected ...` instead.

The CLI shows the same reason: `cert issue --wait` exits 1 with `certificate issuance failed for example.com: <reason>`, and `cert show` prints a `Reason:` line (`failureReason` in JSON).

To recover:

```bash
# 1. Fix the CNAME and confirm it is in place
krakenkey domain check example.com --resolver 1.1.1.1

# 2. Retry the same certificate (same CSR and key), wait, and save the files
krakenkey cert retry <cert-id> --wait \
  --out ./example.com.crt --fullchain-out ./example.com.fullchain.crt
```

The private key from the original `cert issue` stays valid, because retry reuses the same CSR. `retry --wait` writes the certificate, chain and full chain once issuance finishes (default names `<cn>.crt`, `<cn>.chain.crt`, `<cn>.fullchain.crt`), so no `cert download` is needed. It writes nothing and exits 1 if the certificate is for another key than the one in place. If it fails again, nothing is written and it exits 1 with the reason. CLI releases before v0.7.1 wrote nothing after `retry --wait`; with those, run `cert download` afterward.

## 6. Renewal

New certificates have auto-renewal on by default. To renew by hand:

```bash
krakenkey cert renew 42 --wait \
  --out ./example.com.crt --fullchain-out ./example.com.fullchain.crt
```

Renewal reuses the stored CSR, so the existing private key keeps working (to change the key, see [Renew with a new key](#renew-with-a-new-key)). With `--wait`, the renewed certificate, chain and full chain are written once the renewal finishes, replacing the files already there, and `--output json` prints the renewed certificate record. Without `--wait`, nothing is written; poll `cert show` until the status is back to `issued` with no `renewalFailedAt`, then use `cert download`. CLI releases before v0.7.0 wrote nothing after `renew --wait` either.

When the account's concurrent pending slots are full (for example many certificates renewing at once), the renewal is accepted and waits its turn, starting on its own as earlier requests finish; the status is `renewing` the whole time and the JSON response has `"queued": true`. `--wait` keeps polling, so for a large batch raise `--poll-timeout` rather than running `renew` again. While a renewal is running or waiting, `cert renew` without `--if-due` fails with the API's `409` (exit 1).

### Scheduled renewal with `--if-due`

For cron jobs and systemd timers, use `--if-due`. The API then renews only when the certificate is inside the plan's renewal window; otherwise it skips, and the command exits 0. With `--wait`, a run that isn't due also saves KrakenKey's current certificate over output files that are missing or outdated, so files stay current when KrakenKey renewed on its own (CLI v0.9.2 and later; with older releases, run `cert download` after it). Pass explicit output paths: the default `./<cn>.crt` paths depend on the working directory, and default files are only updated if they exist.

```bash
krakenkey --output json cert renew 42 --if-due --wait \
  --out /etc/ssl/krakenkey/example.crt \
  --fullchain-out /etc/ssl/krakenkey/example.fullchain.crt
```

What the JSON output looks like:

| Case | Output |
|------|--------|
| Not due | `{"id": 42, "status": "issued", "skipped": true, "reason": "not_due", "expiresAt": "...", "renewalWindowDays": 30}`. With `--wait`, plus `"savedFiles": ["/etc/ssl/krakenkey/example.crt", ...]` when files were missing or outdated |
| Not due, last renewal failed recently | As above, plus `"retryAfter": "..."`: `--if-due` skips until then. Renew without `--if-due` to try sooner |
| Renewal already running or waiting | `{"id": 42, "status": "renewing", "skipped": true, "reason": "in_progress", "queued": ...}`; no second renewal is started. With `--wait` the CLI waits for that renewal instead and prints the certificate (or exits 1 if it failed) |
| Renewed | With `--wait`, the renewed certificate record. Without it, the renew response with `"skipped": false` |

Reload the server when a certificate record comes back or `savedFiles` is set. A run that isn't due exits 1 and writes nothing when KrakenKey's certificate is for another private key than the one in place, a file also holds a private key, or the current certificate can't be fetched.

Branch on `skipped`, `reason` and `savedFiles`, not on text output. Text mode prints a note instead, such as `Certificate 42 is not due for renewal (expires 2026-12-01, renewal window 30 days)` or `A renewal of certificate 42 is already running; not starting another`. An API without `ifDue` support renews anyway, and the CLI prints a note saying so. CLI releases before v0.8.2 report an `in_progress` skip as "not due" and do not wait for it.

### Renew with a new key

CLI v0.9.0 and later can renew with a newly generated private key, for example to move a P-256 certificate to P-384 without issuing a new one. Renewals don't count toward the certificate limits.

```bash
krakenkey cert renew 42 --new-key --wait \
  --key-out /etc/ssl/krakenkey/example.key \
  --out /etc/ssl/krakenkey/example.crt \
  --fullchain-out /etc/ssl/krakenkey/example.fullchain.crt
```

`--key-type` picks the key (default `ecdsa-p384`; also `ecdsa-p256`, `rsa-2048`, `rsa-3072`, `rsa-4096`). `--new-key` requires `--wait`, and `--key-type`, `--key-out` and `--csr-out` are only accepted with it. The new key waits at `<key-out>.pending` until the renewal succeeded and the certificate is checked to use it; then the key, CSR, certificate, chain and full chain are put in place together. If the renewal is refused, not due (`--if-due`) or fails while the current certificate is kept, the new key is removed and no file changes. If the wait times out or the certificate ends `failed`, the pending key stays, and running the same command again finishes the rotation. Point `--key-out` at the key your server uses, so the key and certificate files always match.

### Failed renewals

A renewal that fails while the certificate is still valid keeps the current certificate: the status goes back to `issued` with `renewalFailedAt` set and the error in `failureReason`, and the files you already have keep working. `cert renew --wait` and `cert retry --wait` then write nothing and exit 1:

```text
Error: renewal failed for certificate 42: <reason>; the current certificate is still in place (expires 2026-11-20)
```

`cert show 42` prints `Renewal: failed <time>, current certificate kept` and a `Reason:` line (`renewalFailedAt` and `failureReason` in JSON). Fix the cause, then run `cert retry 42 --wait` (or `cert renew 42 --wait`); `--if-due` skips until the next automatic attempt (`retryAfter` in the skip response). A renewal whose certificate had already expired ends `failed` instead, which `--wait` also reports with exit 1.

CLI releases before v0.8.2 treat the kept `issued` certificate as done, so `cert renew --wait` and `cert retry --wait` can exit 0 and save the current certificate again after a failed renewal. With those versions, check `krakenkey --output json cert show 42` after `--wait`: a set `renewalFailedAt` (or an unchanged certificate) means the renewal failed.

## 7. Certificate Management

```bash
# List all certificates, or filter by status
krakenkey cert list
krakenkey cert list --status issued

# Details, including the intermediate chain for issued certs (text mode)
krakenkey cert show 42

# Download a specific format: cert (default), chain, or fullchain
krakenkey cert download 42 --format chain --out ./example.com.chain.crt

# Turn auto-renewal off or on. Use the = form: "--auto-renew false" with a
# space turns it ON, because the false is read as a separate argument
krakenkey cert update 42 --auto-renew=false
krakenkey cert update 42 --auto-renew=true

# Revoke (optional RFC 5280 reason code 0-10)
krakenkey cert revoke 42 --reason 4

# Delete a failed or revoked certificate
krakenkey cert delete 42
```

## 8. Endpoint Monitoring

```bash
# Add endpoints
krakenkey endpoint add example.com --label "Production"
krakenkey endpoint add api.example.com --port 8443 --sni api.example.com --label "API Gateway"

# List and inspect
krakenkey endpoint list
krakenkey endpoint show <endpoint-id>

# Connected probes (your own probe running in connected mode)
krakenkey endpoint probes
krakenkey endpoint add internal.example.com --probe <probe-id>
krakenkey endpoint probe add <endpoint-id> <probe-id>
krakenkey endpoint probe remove <endpoint-id> <probe-id>

# Hosted probe regions (1 hosted endpoint on the free plan, 25 on Pro, 150 on Business)
krakenkey endpoint region add <endpoint-id> us-east-1
krakenkey endpoint region remove <endpoint-id> us-east-1

# Request an on-demand scan
krakenkey endpoint scan <endpoint-id>

# Pause and resume monitoring
krakenkey endpoint disable <endpoint-id>
krakenkey endpoint enable <endpoint-id>

# Delete
krakenkey endpoint delete <endpoint-id>
```

The CLI does not display scan results. Read them in the dashboard or through the API (`GET /endpoints/:id/results`).

## 9. API Key Management

```bash
krakenkey --output json auth keys list
```

The text table has ID, Name, Access, Created, Expires and Last used columns. Access is `full`, a dashboard preset (`read-only`, `cert-renewal`, `probe`) or `custom: <scopes>`, followed by any domain, certificate or IP limits. The JSON adds `lastUsedAt`, `lastUsedIp`, `scopes`, `allowedDomainIds`, `allowedCertIds` and `allowedIps` (`null` when not limited).

API keys can't create or delete keys: the API answers `auth keys create` and `auth keys delete` with a 403 unless the caller has a dashboard session, and the CLI only ever has a key. To get a key for another machine or a CI job, ask the user to create it under **API Keys** in the dashboard (app.krakenkey.io/dashboard/api-keys), or run `krakenkey auth login --web` on that machine and have the user approve it. Revoking a key is also done in the dashboard.

## 10. Account and Billing

```bash
# Profile and resource counts
krakenkey account show

# Subscription plan, status, period end, and cancellation state (not plan limits)
krakenkey account plan
```
