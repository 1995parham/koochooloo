# Accounts, roles and API keys

The admin panel is at `/admin`. It is a React application inside the Go binary, and it uses the API under `/admin/api`.

## Roles

Three tiers, increasing in privilege: `user` < `admin` < `superadmin`.

- **user** — manages only their own short URLs.
- **admin** — manages every short URL and can view users.
- **superadmin** — additionally creates users, changes roles and deletes users.

Each short URL created through the panel is owned by its creator; anonymous shorts made via the public `POST /api/urls` have no owner.

## Creating the first admin

There is no public sign-up. Bootstrap accounts with the CLI:

```bash
./koochooloo user create --username root --superadmin   # prompts for a password
./koochooloo user list
./koochooloo user set-role --id 2 --role admin
```

Then sign in at `http://127.0.0.1:1378/admin`.

## Authentication

Two mechanisms coexist:

- **Local** — username + password (bcrypt), issuing a session JWT.
- **OIDC** — optional federated login (e.g. Keycloak). Enable it under `[auth.oidc]` in the config (see `configs/config.example.toml`). On first login an account is provisioned just-in-time, with its role mapped from a configurable token claim (e.g. Keycloak's `realm_access.roles`). Both paths end up with the same koochooloo JWT.

Set a strong `auth.jwt_secret` in production.

## API keys

A service that creates links for its users (a team panel, a bot) uses an API key instead of a password login. A key belongs to a user and acts with that user's role, so the usual choice is a dedicated `user`-role account: the service then sees and deletes only its own links. Send it as `Authorization: Bearer kch_…` anywhere a session JWT works.

```bash
./koochooloo user create --username links-bot             # prompts for a password nobody needs to use
./koochooloo apikey create --username links-bot --name links-bot   # prints the key once, on stdout
./koochooloo apikey list                                     # id, owner, name, prefix, last used, revoked
./koochooloo apikey revoke --id 1                            # stops working on the next request
```

A key is `kch_` followed by 40 random base62 characters. Only its SHA-256 hash and the first few characters are stored, so a lost key cannot be shown again: revoke it and create another. `last_used_at` is updated at most once a minute per key.

## Build information

The panel footer shows which build is running, served by `GET /admin/api/version`. Everyone signed in sees the version tag (or `devel` for an untagged build); admins additionally see the commit hash, the commit time and whether the working tree was dirty at build time. The values come from the VCS stamp Go embeds at build time, so they are only populated for binaries built from the git checkout (not with `-buildvcs=false`).

## Rebuilding the SPA

`web/dist` is committed so `go build` needs no Node toolchain. After changing anything under `web/src`, rebuild with:

```bash
just web   # cd web && pnpm install && pnpm run build
```
