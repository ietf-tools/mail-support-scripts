# mail-support-scripts

Support scripts for IETF mail infrastructure, deployed as Kubernetes CronJobs via Helm.

## Architecture

Each CronJob uses an init container to clone this repo then run the script with
`uv run --script` against the local checkout.

## Helm Chart

```bash
helm repo add mail-support-scripts https://ietf-tools.github.io/mail-support-scripts
helm install mail-support-scripts mail-support-scripts/mail-support-scripts -n mail -f values.yaml
```

Example `values.yaml`:

```yaml
commonEnv:
  DATATRACKER_URL: https://datatracker.example.org

dtAliasSync:
  env:
    DB_HOST: db-rw
    DB_PORT: "5432"
    DB_NAME: postfix
  secrets:
    - name: DATATRACKER_TOKEN
      secretName: mail-support-scripts-env
      key: DATATRACKER_TOKEN
    - name: DB_USER
      secretName: mail-support-scripts-env
      key: POSTFIX_DB_USER
    - name: DB_PASS
      secretName: mail-support-scripts-env
      key: DB_PASS

globalAllowlistSync:
  env:
    GLOBAL_ALLOWLIST_FQDN: mailman-allowlist@example.org
    MAILMAN_API_URL: http://mailman:8001/3.1
    POSTCONFIRM_DB_HOST: db-rw
    POSTCONFIRM_DB_PORT: "5432"
    POSTCONFIRM_DB_NAME: postconfirm
    TRUSTED_SENDERS_REDIS_URL: redis://rspamd-valkey:6379/0
  secrets:
    - name: DATATRACKER_TOKEN
      secretName: mail-support-scripts-env
      key: DATATRACKER_API_TOKEN
    - name: MAILMAN_API_USER
      secretName: mail-support-scripts-env
      key: MAILMAN_API_USER
    - name: MAILMAN_API_PASSWORD
      secretName: mail-support-scripts-env
      key: MAILMAN_API_PASSWORD
    - name: POSTCONFIRM_DB_USER
      secretName: mail-support-scripts-env
      key: POSTCONFIRM_DB_USER
    - name: POSTCONFIRM_DB_PASS
      secretName: mail-support-scripts-env
      key: POSTCONFIRM_DB_PASS
```

## Scripts

### dt-alias-sync

Syncs datatracker aliases (drafts and groups) to the postfix virtual table.
Each alias is written once per domain datatracker lists for it (`ietf` → `ietf.org`,
`irtf` → `irtf.org`, `iab` → `iab.org`, `rfc-editor` → `rfc-editor.org`); unknown domains are
skipped with a warning.

```bash
dt-alias-sync --diff                              # show what would change
dt-alias-sync --apply                             # apply changes to DB
dt-alias-sync --diff --apply                      # show diff, then apply
dt-alias-sync --force --apply                     # apply, skip safety checks
dt-alias-sync --drafts-file d.json --diff         # use local JSON instead of API
dt-alias-sync --groups-file g.json --diff         # use local JSON instead of API
```

**Environment variables:**

- `DATATRACKER_URL` - Datatracker API base URL (default: `https://datatracker.ietf.org`)
- `DATATRACKER_TOKEN` - API token for authentication
- `CF_ACCESS_CLIENT_ID`, `CF_ACCESS_CLIENT_SECRET` - Cloudflare Access service token (optional)
- `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASS` - Postfix database connection
- `TEST_OVERRIDE_ADDRESSES` - Comma-separated addresses to substitute for all alias destinations (testing only)

### global-allowlist-sync

Syncs known-good senders from Datatracker and Mailman to both the Mailman global allowlist and the postconfirm senders table, and syncs postconfirm-confirmed senders to rspamd's `trusted_senders` Redis hash.

Redis fields written by this script have the value `global-allowlist-sync`; only those fields are ever removed, so entries added by other means are left alone.

For `@gmail.com` and `@googlemail.com` addresses, the Redis hash also gets the form without dots or a `+tag` (`first.last+ietf@gmail.com` → `firstlast@gmail.com`). Gmail sends with the account's own address as the envelope sender, so a member subscribed with dots posts from the dotless form, which rspamd's exact lookup would otherwise miss. Mailman and postconfirm get the addresses unchanged.

```bash
global-allowlist-sync                    # dry-run, show what would change
global-allowlist-sync --apply            # apply changes
global-allowlist-sync --apply --verbose  # apply with detailed output
global-allowlist-sync --skip-mailman     # skip Mailman sync
global-allowlist-sync --skip-postconfirm # skip Postconfirm sync
global-allowlist-sync --skip-datatracker # use Mailman only
global-allowlist-sync --skip-redis       # skip rspamd trusted_senders sync
```

**Environment variables:**

- `DATATRACKER_URL` - Datatracker API base URL
- `DATATRACKER_TOKEN` - API token for authentication
- `CF_ACCESS_CLIENT_ID`, `CF_ACCESS_CLIENT_SECRET` - Cloudflare Access service token (optional)
- `MAILMAN_API_URL` - Mailman REST API URL
- `MAILMAN_API_USER` - Mailman API username
- `MAILMAN_API_PASSWORD` - Mailman API password
- `GLOBAL_ALLOWLIST_FQDN` - Mailman list for global allowlist
- `POSTCONFIRM_DB_HOST`, `POSTCONFIRM_DB_PORT`, `POSTCONFIRM_DB_NAME`, `POSTCONFIRM_DB_USER`, `POSTCONFIRM_DB_PASS` - Postconfirm database connection
- `TRUSTED_SENDERS_REDIS_URL` - rspamd Redis/Valkey URL (default: `redis://rspamd-valkey:6379/0`)
- `TRUSTED_SENDERS_REDIS_KEY` - Redis hash rspamd reads trusted senders from (default: `trusted_senders`)

### client-jail

Blocks spam networks on port 25. It reads inbound rspamd scans from Elasticsearch and writes networks that only send spam to the `client_blocks` table in the postfix database, which Postfix checks with `check_client_access` (container-postfix chart 1.6.0+, schema in its `sql/schema.sql`). Inbound scans are those from `ES_HOSTNAME` with no `rspamd_settings_id`.

| Rule | Unit | Fires over the last 24 h when | Action | TTL |
|---|---|---|---|---|
| R1 spam network | /24 (IPv4), /64 (IPv6) | ≥ 20 scans, ≥ 95% rejected, no `no action`, no ham signal, and ≥ 3 sender domains or ≥ 10 recipients | `R1_ACTION` (`550 …`) | 7 days |
| R2 leaking sprayer | /32 (IPv4), /64 (IPv6) | ≥ 5 scans, ≥ 5 recipients, ≥ 80% scored ≥ 6, at least one not rejected, no ham signal | `R2_ACTION` (`450 …`) | 3 days |

Ham signals are `JEV_HAM`, `BAYES_HAM`, `TRUSTED_ENVELOPE_FROM_AUTH`, `WHITELIST_SENDER_DOMAIN_AUTH`, `IP_WHITELIST` and `RCVD_IN_DNSWL_*`. A candidate is skipped when it is not a global address, overlaps a `client_block_exempt` network, sent ham in the last 30 days (by IP, /24 or /64), or is inside an active block. Rows whose source isn't `jail:*` are never changed. A network jailed before gets `times_blocked + 1` and a doubled TTL (up to 90 days). At most 25 new blocks per run and 1,000 active jail rows: R2 addresses (and an R1 network containing one) come first, then the busiest R1 networks.

The mode is the `mode` column of `client_jail_state`: `off` records the run and stops, `dry-run` decides and logs without writing blocks, `enforce` writes them. Each run records its result there (`last_run_ok`, `last_error` such as `es_stale`, `es_error` or `cap_reached`, `last_added`, `last_would_add`). It stops with `es_stale` when the newest scan in Elasticsearch is more than 30 minutes old. Once a day it refreshes the SPF ranges of `SPF_DOMAINS` in `client_block_exempt` (source `spf:<domain>`). Jail rows that expired more than 180 days ago are deleted.

Each decision is one JSON line on stdout (`block`, `extend`, `would_block`, `would_extend`, `skip:<why>`, `spf`, `spf_error`), followed by a `run` summary. Every line carries the run's id (`run`). The summary also counts the blocks in force and expiring within 24 hours by source (`active_blocks`, `expiring_24h`: `manual`, `jail_r1`, `jail_r2`) and the exemptions (`exempt_rows`, `exempt_by_source`), the same numbers as the CNPG metrics.

With `LOG_URL` set, a scheduled run also sends its lines to that Logstash http input (the one the mail charts' vector sidecars use), as gzipped JSON arrays of filebeat-shaped events: `program: client-jail`, `host.name: client-jail`, `hostname` = `LOG_HOSTNAME`, `tags` = `LOG_TAGS`, and the line's fields under `client_jail.*` (a block's network also as `client_jail.network_range`, for an `ip_range` mapping). Its decisions and health can then be searched in Elasticsearch next to the scans, without the database or the metrics. `--dry-run` and `--end` runs never send. A failed send is retried twice and then only logged: the blocks are already written.

```bash
client-jail                          # one run, as client_jail_state.mode says
client-jail --dry-run                # decide and log only; no database writes at all
client-jail --end 2026-12-14T19:00Z  # evaluate a past 24 h window (implies --dry-run)
client-jail --refresh-spf            # refresh the SPF exemptions now
```

Example values. It uses the same `postfix` role as dt-alias-sync, which owns the client_blocks tables; a separate role would need `SELECT, INSERT, UPDATE, DELETE` on `client_blocks` and `client_block_exempt`, `SELECT, UPDATE` on `client_jail_state` and `USAGE` on `client_blocks_id_seq`. The Elasticsearch API key needs `read` on `logs-*`:

```yaml
clientJail:
  enabled: true
  env:
    ES_URL: https://es.example.org
    ES_HOSTNAME: mx
    DB_HOST: db-rw
    R1_ACTION: "550 Blocked for spam. https://example.org/contact/"
    R2_ACTION: "450 Blocked for spam. https://example.org/contact/"
    LOG_URL: https://logs.example.org/logstash
    DB_PORT: "5432"
    DB_NAME: postfix
  secrets:
    - name: ES_API_KEY
      secretName: client-jail
      key: ES_API_KEY
    - name: DB_USER
      secretName: mail-support-scripts-env
      key: POSTFIX_DB_USER
    - name: DB_PASS
      secretName: mail-support-scripts-env
      key: POSTFIX_DB_PASS
```

**Environment variables:**

- `ES_URL` - Elasticsearch URL (default: `https://my-es`)
- `ES_INDEX` - index pattern (default: `logs-*`)
- `ES_HOSTNAME` - the Postfix `hostname` whose scans count (default: `mx`)
- `ES_API_KEY` - Elasticsearch API key (`ES_BASIC_AUTH`, `user:password`, is for running by hand)
- `CF_ACCESS_CLIENT_ID`, `CF_ACCESS_CLIENT_SECRET` - Cloudflare Access service token for `ES_URL` (optional)
- `ES_MAX_LAG_MINUTES` - newest scan may be at most this old (default: 30)
- `LOG_URL` - Logstash http input to send the run's JSON lines to (optional; unset sends nothing). It gets no credentials: the network or a proxy in front must allow the job
- `LOG_HOSTNAME` - `hostname` of the sent events (default: `ES_HOSTNAME`); `LOG_TAGS` - comma-separated tags (default: `client-jail`); `LOG_BATCH` - events per request (default: 500)
- `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASS` - postfix database (default host `db`, database `postfix`)
- `SPF_DOMAINS` - comma-separated SPF names whose ranges are exempt. Setting it replaces the default list: big shared senders (Google, Microsoft, Amazon SES, SendGrid, Mailgun and others) and the email security gateways Mimecast, Proofpoint Essentials, Barracuda, Sophos and Trend Micro
- Thresholds: `R1_MIN_SCANS`, `R1_MIN_REJECT_SHARE`, `R1_MIN_SENDER_DOMAINS`, `R1_MIN_RECIPIENTS`, `R1_ACTION`, `R1_TTL_DAYS`, `R2_MIN_SCANS`, `R2_MIN_RECIPIENTS`, `R2_MIN_SCORE`, `R2_MIN_HIGH_SHARE`, `R2_ACTION`, `R2_TTL_DAYS`, `MAX_TTL_DAYS`, `WINDOW_HOURS`, `CLEAN_DAYS`
- Caps and housekeeping: `MAX_NEW_PER_RUN` (25), `MAX_ACTIVE_JAIL` (1000), `PRUNE_DAYS` (180), `SPF_REFRESH_HOURS` (24)
