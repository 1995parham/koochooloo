# HTTP API

The OpenAPI description is in [`api/swagger.yml`](../api/swagger.yml), and [`api.http`](../api.http) has requests that are ready to send.

## Public

| Method | Path              | Description                                                              |
| ------ | ----------------- | ------------------------------------------------------------------------ |
| `POST` | `/api/urls`       | Create a short URL. Body: `{"url": …, "name"?: …, "expire"?: …}`. Returns the key. `403` when `http.anonymous_create` is off. |
| `GET`  | `/api/:key`       | Resolve the key and `302` redirect to the target, incrementing its count. |
| `GET`  | `/api/count/:key` | Visit count for a short URL.                                             |
| `GET`  | `/:key`           | The same redirect at the host root, for a dedicated short host (`go.example.com/abc`). |
| `GET`  | `/healthz`        | Liveness probe — `204 No Content`.                                       |

Passing `name` creates a custom alias, stored and returned prefixed with `$` (so `{"name": "google"}` becomes `$google`). Omitting it generates a random 6-character key.

At the host root an alias resolves without its `$`: `/google` tries the generated key `google` first and then the alias `$google`, and `/$google` still works. Static routes (`/healthz`, `/admin`) always win over a key. Links created through the public endpoint are anonymous — they have no owner.

Anyone who can reach the server can use `POST /api/urls`, which on a public domain makes it a free redirector for whoever wants a link under your name. Set `http.anonymous_create = false` (env `koochooloo_http__anonymous_create=false`) to switch it off: it then answers `403`, redirects and counts stay public, and links are created through `POST /admin/api/urls` by signed-in users and [API keys](admin.md#api-keys).

## Admin

Everything under `/admin/api` other than the login endpoints requires an `Authorization: Bearer <jwt>` header, or `Authorization: Bearer kch_…` with an [API key](admin.md#api-keys).

| Method   | Path                          | Role         | Description                          |
| -------- | ----------------------------- | ------------ | ------------------------------------ |
| `POST`   | `/admin/api/auth/login`       | —            | Local login; returns a session JWT.  |
| `GET`    | `/admin/api/auth/info`        | —            | Which login methods are enabled.     |
| `GET`    | `/admin/api/auth/oidc/login`  | —            | Start the OIDC authorization-code flow. |
| `GET`    | `/admin/api/auth/oidc/callback` | —          | OIDC redirect target.                |
| `GET`    | `/admin/api/auth/me`          | `user`       | The signed-in user.                  |
| `GET`    | `/admin/api/version`          | `user`       | Running build (commit shown to admins). |
| `GET`    | `/admin/api/urls`             | `user`       | Own links; every link for `admin`+.  |
| `POST`   | `/admin/api/urls`             | `user`       | Create a link owned by the caller.   |
| `DELETE` | `/admin/api/urls/:key`        | `user`       | Delete an own link; any link for `admin`+. |
| `GET`    | `/admin/api/users`            | `admin`      | List users.                          |
| `POST`   | `/admin/api/users`            | `superadmin` | Create a user.                       |
| `PUT`    | `/admin/api/users/:id/role`   | `superadmin` | Change a user's role.                |
| `DELETE` | `/admin/api/users/:id`        | `superadmin` | Delete a user.                       |

Prometheus metrics are served by a **separate** HTTP server, `:8080/metrics` by default, so you can keep it off the public interface.
