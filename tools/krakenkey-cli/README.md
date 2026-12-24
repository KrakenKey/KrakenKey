# KrakenKey CLI Tools for AI Agents

Structured tool definitions for AI agents to use the `krakenkey` CLI (v0.9.2) for TLS certificate management and endpoint monitoring.

## Files

- `tool-definitions.json` -- Machine-readable tool definitions with commands, flags, defaults, and examples.
- `workflows.md` -- Common multi-step workflows using the CLI.

## Installation

```bash
# Homebrew (macOS and Linux); update with `brew upgrade krakenkey`
brew install krakenkey/tap/krakenkey

# Debian/Ubuntu or RHEL/Fedora: .deb and .rpm packages (amd64, arm64) are attached
# to each GitHub release and install the binary to /usr/bin/krakenkey
sudo apt install ./krakenkey_<version>_linux_amd64.deb
sudo dnf install ./krakenkey_<version>_linux_amd64.rpm

# go install
go install github.com/krakenkey/cli/cmd/krakenkey@latest

# From source (Go 1.27)
git clone https://github.com/KrakenKey/cli.git && cd cli
go build -o krakenkey ./cmd/krakenkey

# Container image
docker pull ghcr.io/krakenkey/cli:latest
```

Pre-built archives are on [GitHub Releases](https://github.com/KrakenKey/cli/releases) for Linux and macOS (amd64, arm64) and Windows (amd64). Names include the version, so there is no `releases/latest/download/krakenkey_linux_amd64.tar.gz`: archives are `krakenkey_<version>_<os>_<arch>.tar.gz` (`.zip` on Windows), for example `krakenkey_0.9.2_linux_amd64.tar.gz`, and `checksums.txt` covers the archives and packages.

`krakenkey version` prints `krakenkey-cli <version>` (for example `krakenkey-cli 0.9.2`). Source builds without `-ldflags "-X main.version=..."` report `dev`. `version` only works as the first argument; with global flags in front, use `krakenkey --version`.

## Authentication

Every API command needs a user API key (`kk_...`). Provide it one of four ways:

```bash
# 1. Environment variable (good for CI and agents)
export KK_API_KEY=kk_...

# 2. Global flag, per invocation
krakenkey --api-key kk_... domain list

# 3. Save it to the config file (checked against the API before saving)
krakenkey auth login --api-key kk_...
krakenkey auth login            # prompts for the key on stdin

# 4. Browser approval: prints a link and code to stderr, the user approves in the
#    dashboard, and a new key named "CLI login: <hostname>" is saved to the config file
krakenkey auth login --web --no-browser
```

Precedence, highest first: flag, env var, config file, default.

A key created in the dashboard can be limited to scopes (presets `read-only`, `cert-renewal`, `probe`, or custom), to specific domains or certificates, and to source IPs. `auth keys list` shows this in its **Access** column. A command outside the key's limits fails with the API's `403` message (exit 1), and a certificate or domain outside them is reported as not found (exit 3). A `cert-renewal` key limited to the certificate's domain is enough for `cert show`, `cert renew --wait` and `cert download`. Keys cannot create or delete keys (`auth keys create` and `auth keys delete` get a `403`), so those two commands are left out of the tool definitions.

### Config file

`~/.config/krakenkey/config.yaml` (or `$XDG_CONFIG_HOME/krakenkey/config.yaml`), written with mode `0600`:

```yaml
api_url: https://api.krakenkey.io
api_key: kk_...
output: text
```

On non-Windows systems the CLI refuses to load or save this file if its permissions are broader than `0600` (any group or other bits set). Commands then fail with exit code 5 before contacting the API. Fix it with:

```bash
chmod 600 ~/.config/krakenkey/config.yaml
```

## Global Flags

Global flags must come **before** the command: `krakenkey --output json cert list`, not `krakenkey cert list --output json`.

| Flag | Env var | Default | Description |
|------|---------|---------|-------------|
| `--api-url` | `KK_API_URL` | `https://api.krakenkey.io` | API base URL |
| `--api-key` | `KK_API_KEY` | | API key |
| `--output` | `KK_OUTPUT` | `text` | `text` or `json` |
| `--no-color` | `NO_COLOR` (any value) | off | Disable ANSI colors |
| `--verbose` | | off | Accepted but currently has no effect |
| `--version` | | | Print version and exit |

## Output Formats

- **JSON** (`--output json` or `KK_OUTPUT=json`): indented JSON on stdout, nothing else. Command errors go to stderr as `{"error":"..."}` and warnings (for example a chain file that could not be fetched) as `{"warning":"..."}`; a config load failure is printed as plain text. Informational notes are not printed, so read the JSON fields instead (for example `skipped`, `reason` and `savedFiles` from `cert renew --if-due --wait`). Commands that have no response body (`auth login --api-key`, `auth logout`, `domain delete`, `cert delete`, `endpoint delete`, `endpoint region remove`, `endpoint probe remove`) print nothing on success; check the exit code. `auth login --web` prints `{"keyId", "keyName"}`.
- **Text** (default): status lines, aligned tables, and a spinner on stderr while `--wait` polls. It is meant for people and may change between releases.

Agents should always use `--output json` (or set `KK_OUTPUT=json`) and parse stdout with `jq` or a JSON parser.

The JSON is re-encoded from the CLI's own types, so it can leave out fields the API returns. A certificate record from the CLI has `id`, `rawCsr`, `parsedCsr`, `crtPem`, `chainPem`, `status`, `expiresAt`, `lastRenewedAt`, `autoRenew`, `renewalCount`, `failureReason`, `renewalFailedAt`, `createdAt` and `userId`; fields such as `renewAfter` and `renewalQueuedAt` are not included. Use the API (see [krakenkey-api](../krakenkey-api/)) when you need them.

`--help` on any command or subcommand prints its usage and exits 0 (CLI v0.8.0 and later; older releases exit 1, and some of them ignored `--help` and called the API).

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success, including `--help` and `cert renew --if-due` skips (`not_due`, `in_progress`) |
| 1 | General error: API errors other than 401/404/429 (validation, plan limits, `403` for a key without the scope, `409` while a renewal runs), network failures, unknown or bad flags, unknown command or subcommand, issuance or renewal failed (including a failed renewal that kept the current certificate), `--wait` timed out, a requested file not saved, or a certificate not saved because it is for another private key than the one in place |
| 2 | API returned 401 (API key rejected), or `auth login --web` was denied or expired |
| 3 | API returned 404 |
| 4 | API returned 429 (rate limited) |
| 5 | Configuration or usage error: insecure config file permissions, missing required flag or argument, `auth status` with no key configured, `auth login` with both `--api-key` and `--web` |

`--wait` keeps polling through network errors, `429` and `5xx` answers until `--poll-timeout` (v0.9.2 and later).

`cert issue` and `cert submit` wrap errors from the submit request, so a 401, 404, or 429 at that step exits 1, not 2, 3, or 4. Read the error message as well as the exit code.

A certificate ID that is not an integer exits 5 with `certificate ID must be an integer, got "<value>"` for every cert command that takes one. In v0.8.2 and v0.9.0, `cert show`, `cert download`, `cert revoke` and `cert delete` crash on one instead (a Go panic, exit 2), so with those releases an exit 2 from those commands is not always an auth error. Pass numeric IDs.

Without an API key, only `auth status` stops with exit 5; other commands call the API without credentials and get a 401 (exit 2). `domain check` still checks the CNAMEs and reports the TXT row as `skipped`.
