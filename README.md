# gluck-calendar — CLI

A CLI for [gluck-calendar](https://github.com/jack-work/gluck-calendar),
mirroring [`gluck-todo-cli`](https://github.com/jack-work/gluck-todo-cli):
authenticated against Authelia via OIDC's RFC 8628 device authorization
flow, with the resulting refresh token stored in the
[hush](https://github.com/jack-work/hush) agent.

```
cal login                                      # RFC 8628 device flow
cal whoami
cal ls [--from DATE] [--to DATE]
cal add "Dentist" --at "2026-07-30 09:00" --loc "Peachtree Smiles"
cal get <id>
cal mv <id> --at "2026-07-30 10:00" --loc "…"
cal rm <id>
cal share <id> <user> Read,Write,Delete,Share
cal logout
```

## Auth model

Identical to `gluck-todo-cli`:

1. `cal login` → device flow against Authelia. Open the printed URL on
   any device with a browser, confirm the user code, done.
2. Access + refresh tokens land in hush (`gluck-calendar` provider).
3. Every API call adds `Authorization: Bearer <jwt>`; Caddy's bearer
   bypass hands the request straight to gluck-calendar, which validates
   the JWT against Authelia's JWKS.
4. On 401 the CLI asks hush to refresh once and retries; if the refresh
   token is rejected outright, it says `cal login` again.

## Configuration

| Env var                     | Default                          |
|-----------------------------|----------------------------------|
| `GLUCK_CALENDAR_API`        | `https://cal.kelliher.info`      |
| `GLUCK_CALENDAR_ISSUER`     | `https://auth.kelliher.info`     |
| `GLUCK_CALENDAR_CLIENT_ID`  | `gluck-calendar-cli`             |
| `GLUCK_CALENDAR_HUSH_NAME`  | `gluck-calendar`                 |
| `GLUCK_CALENDAR_TOKEN`      | *(escape hatch; skips hush)*     |

## Date/time input

`--at` and `--end` accept RFC 3339 (`2026-07-30T09:00:00-04:00`) or the
looser `YYYY-MM-DD HH:MM` (interpreted in your local zone). Bare dates
work too and roll to 00:00 local.

## Prerequisites

- `hush up -d` running.
- Membership in `gluck-calendar-create` to create events.
