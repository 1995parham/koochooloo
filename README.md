# koochooloo

<p align="center">
<img alt="koochooloo: your own tiny links. A panda holds a tiny panda on its palm, and the tiny one holds a golden chain of two links beside a big pile of iron chain." src=".github/assets/banner.webp" width="100%">
</p>

[![ci](https://img.shields.io/github/actions/workflow/status/1995parham/koochooloo/test.yaml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=ci)](https://github.com/1995parham/koochooloo/actions/workflows/test.yaml)
[![coverage](https://img.shields.io/codecov/c/gh/1995parham/koochooloo?style=flat-square&logo=codecov&logoColor=white)](https://codecov.io/gh/1995parham/koochooloo)
[![Go version](https://img.shields.io/github/go-mod/go-version/1995parham/koochooloo?style=flat-square&logo=go&logoColor=white&color=00ADD8)](go.mod)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-F472B6?style=flat-square)](LICENSE)

Koochooloo (کوچولو) means tiny in Persian. It is a URL shortener that you run yourself: it makes a long address short, sends visitors on, and counts the clicks. It is one Go program with its admin panel inside, and it starts with no other service.

- 🔗 **Short links your way.** A random key of six characters, or a name that you choose, with an end date if you want one.
- 📊 **Clicks counted** for each link.
- 🖥️ **An admin panel inside the program**, at `/admin`. There is nothing else to host.
- 👥 **Accounts with three roles**, a login with a password or with OpenID Connect (Keycloak, for example), and API keys for your other services.
- 🗄️ **SQLite, PostgreSQL or MySQL.** SQLite is the default and needs no setup.
- 🔭 **Prometheus metrics and OpenTelemetry traces.**

<p align="center">
<picture>
<source media="(prefers-color-scheme: dark)" srcset=".github/assets/panel-dark.webp">
<img alt="The admin panel: a list of four short links with their targets and hits, and the form that makes a new one." src=".github/assets/panel-light.webp" width="88%">
</picture>
</p>

## Quick start

**1. Build it.** You need [Go](https://go.dev/dl/). The panel is already built, so you don't need Node.js.

```bash
git clone https://github.com/1995parham/koochooloo.git
cd koochooloo
go build ./cmd/koochooloo
```

**2. Make the database and your account.** The second command asks for a password.

```bash
./koochooloo migrate
./koochooloo user create --username root --superadmin
```

**3. Start it.**

```bash
./koochooloo server
```

**4. Make a link**, in the panel at <http://127.0.0.1:1378/admin> or from another terminal:

```bash
curl -X POST http://127.0.0.1:1378/api/urls \
  -H 'Content-Type: application/json' \
  -d '{"url": "https://github.com/1995parham/koochooloo", "name": "tiny"}'
```

Now <http://127.0.0.1:1378/tiny> goes to this page. Leave out `name`, and the answer is a random key.

<details>
<summary><b>With Docker</b></summary>

<br>

There is no published image, so build your own. The volume keeps the links.

```bash
docker build -f build/package/Dockerfile -t koochooloo .
docker run --rm -p 1378:1378 \
  -v koochooloo:/home/nonroot \
  -e koochooloo_database__url=/home/nonroot/koochooloo.db \
  -e koochooloo_database__migrate_on_start=true \
  koochooloo
```

Files for Kubernetes are in [`deployments/k1s`](deployments/k1s).

</details>

> [!WARNING]
> Before you put it on a public domain, set two things: your own `koochooloo_auth__jwt_secret`, because the default one is in this repository, and `koochooloo_http__anonymous_create=false`, because otherwise anyone can make links under your name.

## How it works

```mermaid
flowchart LR
    V(["visitor"]) -->|"GET /tiny"| K
    A(["you, in /admin"]) -->|"password or SSO"| K
    B(["your services"]) -->|"API key"| K
    subgraph one [one program]
        K["koochooloo"]
    end
    K --> D[("SQLite, PostgreSQL<br/>or MySQL")]
    K -.-> M["metrics on :8080<br/>traces over OTLP"]

    classDef who fill:#F9A8D4,stroke:#9D174D,color:#3B0420
    classDef app fill:#FBBF24,stroke:#92400E,color:#1F1300
    classDef data fill:#5EEAD4,stroke:#0F766E,color:#04211D
    class V,A,B who
    class K app
    class D,M data
```

| You want to | Call |
| --- | --- |
| make a link | `POST /api/urls` with `url`, and if you like `name` and `expire` |
| follow a link | `GET /tiny` |
| see its clicks | `GET /api/count/$tiny` (a name that you chose has a `$` in the API) |
| manage links and users | `/admin/api`, with a login or an API key |

[docs/api.md](docs/api.md) has every call, and [docs/admin.md](docs/admin.md) explains the roles, OpenID Connect and the API keys.

## Settings

Koochooloo reads `config.toml` from the folder it runs in, and then environment variables. Start from [`configs/config.example.toml`](configs/config.example.toml). In a variable, two underscores go one level deeper:

```bash
export koochooloo_database__dialect="postgres"
export koochooloo_database__url="host=127.0.0.1 user=koochooloo password=secret dbname=koochooloo port=5432 sslmode=disable"
```

That address is the PostgreSQL of `just dev up`, which also starts Jaeger for the traces. At the start koochooloo prints the settings it uses, without the secrets.

## A Go project to learn from

Koochooloo is also my reference for a Go service: `cmd` and `internal`, [fx](https://github.com/uber-go/fx) for the wiring, [koanf](https://github.com/knadh/koanf) for the settings, [Echo](https://echo.labstack.com) for HTTP. [docs/design.md](docs/design.md) gives the reason for each choice, and the result of a load test.

## Development

You need [just](https://just.systems), and Docker for the tests.

```bash
just test   # start PostgreSQL, then run the tests
just lint   # golangci-lint
just web    # build the panel again after a change in web/src
```

## Dedication

<img alt="A gopher with sunglasses, a black bow with yellow flowers, a coffee and an orange heart." src="assets/koochooloo.png" height="160">

I want to dedicate this project to my love ❤️

## License

[GPL-3.0](LICENSE). The illustration in the banner was made with an image model.
