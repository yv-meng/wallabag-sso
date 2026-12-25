# Wallabag Reading Hub (wallabag-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for Wallabag.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/status` probes the configured upstream Wallabag
  `/status` endpoint (default `http://127.0.0.1:8080`).
- **Webhook bridge**: `POST /v2/proxy/wallabag-sso/api/webhook` normalizes Wallabag event payloads
  (`type`/`action` or `event` strings; `entry`/`tag`/`user`/`data` blocks):
  - entries: `entry-created`/`entry-updated`/`entry-archived`/`entry-starred`/`entry-read` (low),
    `entry-deleted`/`entry-event` (medium), `entry-failed` (high)
  - tags: `tag-created`/`tag-updated` (low), `tag-deleted` (medium)
  - users / auth: `user-created`/`user-updated` (medium), `user-deleted`/`login-failed` (high),
    `login-success` (low), `fetch-failed` (high)
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=wallabag-sso --name="Wallabag Reading Hub" \
  --adapter=wallabag --upstream=http://127.0.0.1:8080 \
  --repo=https://github.com/yv-meng/wallabag-sso --version=1.0.0
python3 test_deb_local.py wallabag-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/wallabag-sso.sock` | TOS platform proxy |
| `/usr/local/wallabag-sso/data`, `logs` | config + audit logs |
| system user/group `wallabag-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
