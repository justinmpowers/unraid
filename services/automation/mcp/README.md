# MCP Stack

This stack runs multiple MCP servers behind a single internal Nginx gateway.
The gateway's endpoints require a bearer token and are intended for internal clients only.

Two parts are public and use OAuth, so Claude on the web and phone can reach them:

- `mcp-auth-proxy` publishes selected gateway servers. See
  [Gateway servers over OAuth](#gateway-servers-over-oauth-public).
- `mcp-nextcloud` does not go through the gateway. See
  [Nextcloud (OAuth, public)](#nextcloud-oauth-public).

## Services

Core services (enabled by default):
- mcp-gateway
- mcp-filesystem
- mcp-github
- mcp-postgres
- mcp-fetch
- mcp-grafana ([mcp-grafana](https://github.com/grafana/mcp-grafana), read-only)
- mcp-unraid ([unraid-mcp](https://github.com/dinglebear-ai/unraid), LAN only)
- mcp-auth-proxy ([mcp-auth-proxy](https://github.com/sigbit/mcp-auth-proxy))
- mcp-nextcloud ([nextcloud-mcp-server](https://github.com/cbcoutinho/nextcloud-mcp-server))

Optional services (enabled with profile `optional`):
- mcp-sqlite
- mcp-docker
- mcp-playwright
- mcp-search

Optional PostgreSQL fanout services (enabled with profile `postgres-all`):
- mcp-postgres-manyfold
- mcp-postgres-authentik
- mcp-postgres-tandoor
- mcp-postgres-wikijs
- mcp-postgres-nextcloud
- mcp-postgres-j3d

> There is no git server in this stack. `mcp-server-git` depends on GitPython,
> which needs the `git` binary, and the `supercorp/supergateway` images do not
> ship one - the server exited with `Bad git executable` on every start.
> `mcp-filesystem` already exposes the same workspace path and `mcp-github`
> covers remote repositories. Note that `GIT_PYTHON_REFRESH=quiet`, which that
> error suggests, only hides the import failure: the server would report healthy
> and fail every git call.

## Required Environment Variables

Copy values from `.env.example` into your root `.env`:

- `APPDATA_PATH` (base for the gateway config mount, e.g. `/mnt/user/appdata`)
- `MCP_GATEWAY_TOKEN`
- `MCP_WORKSPACE_PATH`
- `MCP_MODELS_PATH`
- `MCP_GITHUB_TOKEN`
- `MCP_POSTGRES_URL`
- `MCP_OAUTH_CLIENT_ID`
- `MCP_OAUTH_CLIENT_SECRET`
- `MCP_GRAFANA_TOKEN`
- `MCP_UNRAID_API_KEY`
- `MCP_NEXTCLOUD_OIDC_CLIENT_ID`
- `MCP_NEXTCLOUD_OIDC_CLIENT_SECRET`
- `MCP_NEXTCLOUD_ENCRYPTION_KEY`

Optional core variables:
- `MCP_UNRAID_API_URL` (default `http://host.docker.internal:4080/graphql`)
- `MCP_NEXTCLOUD_DISABLED_TOOLS` (comma-separated tool names to remove)

Optional profile variables:
- `MCP_SQLITE_HOST_DIR`
- `MCP_SQLITE_PATH`
- `MCP_TAVILY_API_KEY`

Optional postgres-all variables:
- `MCP_POSTGRES_URL_MANYFOLD`
- `MCP_POSTGRES_URL_AUTHENTIK`
- `MCP_POSTGRES_URL_TANDOOR`
- `MCP_POSTGRES_URL_WIKIJS`
- `MCP_POSTGRES_URL_NEXTCLOUD`
- `MCP_POSTGRES_URL_J3D`

Recommended data root:
- Keep MCP data under `/mnt/user/appdata/mcp`.
- Example subfolders: `/mnt/user/appdata/mcp/workspace`, `/mnt/user/appdata/mcp/models`, `/mnt/user/appdata/mcp/sqlite`.

## Deploy

The gateway's nginx config is mounted from an absolute path
(`${APPDATA_PATH}/mcp/nginx/default.conf.template`), not a relative one. Copy it
into place before deploying:

```bash
mkdir -p /mnt/user/appdata/mcp/nginx
cp nginx/default.conf.template /mnt/user/appdata/mcp/nginx/default.conf.template
```

This matters for Portainer. A Git-backed stack is cloned inside the Portainer
container, so a relative mount resolves to a `/data/compose/...` path that does
not exist on the host; Docker then creates an empty directory there, nginx finds
no template, and silently serves its stock config on port 80. The `:8080/healthz`
healthcheck fails and the gateway shows as unhealthy with nothing in its log.
`APPDATA_PATH` must also be set in the Portainer stack's environment, or the
mount resolves to `/mcp/nginx/...` and fails the same way.

Confirm the template was rendered after deploying:

```bash
docker logs mcp-gateway 2>&1 | grep envsubst
```

From this folder:

```bash
docker compose up -d
```

To include optional services:

```bash
docker compose --profile optional up -d
```

To include all Postgres endpoints:

```bash
docker compose --profile postgres-all up -d
```

To include both optional tools and all Postgres endpoints:

```bash
docker compose --profile optional --profile postgres-all up -d
```

## Access Pattern

Gateway listens on port `8080` inside `internal_net`. Containers on that
network reach it directly at `http://mcp-gateway:8080`.

From the LAN it is served over HTTPS at `https://mcp.${DOMAIN}` by Traefik,
via a router on the `websecure` entrypoint only. There is deliberately no
`web` router: `web` is the entrypoint cloudflared forwards to, so adding one
would publish an endpoint that grants filesystem writes, a GitHub PAT and
Postgres access to the internet.

`mcp.${DOMAIN}` must resolve to the Unraid host's LAN address. Do not attach
`authentik@file` to this router - forward-auth redirects to a login page and
breaks bearer-token clients.

No host port is published. To probe locally without Traefik, uncomment the
loopback `ports` binding in `docker-compose.yml`.

MCP endpoint format:

```text
/<service>/mcp
```

Examples:
- `/filesystem/mcp`
- `/github/mcp`
- `/postgres/mcp`
- `/fetch/mcp`
- `/grafana/mcp`
- `/unraid/mcp`

Postgres fanout endpoints (profile `postgres-all`):
- `/postgres-manyfold/mcp`
- `/postgres-authentik/mcp`
- `/postgres-tandoor/mcp`
- `/postgres-wikijs/mcp`
- `/postgres-nextcloud/mcp`
- `/postgres-j3d/mcp`

Optional:
- `/sqlite/mcp`
- `/docker/mcp`
- `/playwright/mcp`
- `/search/mcp`

All requests must include:

```text
Authorization: Bearer <MCP_GATEWAY_TOKEN>
```

## Unraid

`mcp-unraid` talks to the Unraid API on the host. It can do whatever its API key
allows, so the key's role is the real access control:

1. In the Unraid web GUI, go to Settings > Management Access > API Keys and create a
   key with only the Viewer role. Set it as `MCP_UNRAID_API_KEY` in Portainer.
2. Copy `nginx/default.conf.template` into place again (see [Deploy](#deploy)),
   redeploy, and restart `mcp-gateway`.
3. Add it to Claude Code:

   ```bash
   claude mcp add --transport http --scope user mcp-unraid \
     https://mcp.azuleluna.xyz/unraid/mcp \
     --header "Authorization: Bearer <MCP_GATEWAY_TOKEN>"
   ```

The tool still lists actions that change things; with a Viewer key, Unraid refuses
them. If the container is unhealthy, the API key or `MCP_UNRAID_API_URL` is wrong.

## Gateway servers over OAuth (public)

`mcp-auth-proxy` serves selected gateway servers at
`https://mcp-oauth.${DOMAIN}/<service>/mcp`, signed in through Authentik. Today that
is only `grafana`. Only members of the Authentik group `MCP Users` get in.

Setup:

1. In Authentik, create a group named exactly `MCP Users` and add yourself.
2. Create an application with the slug `mcp` and an OAuth2/OpenID provider:
   confidential client, redirect URI
   `https://mcp-oauth.azuleluna.xyz/.auth/oidc/callback`, scopes `openid`, `email`
   and `profile`. Its client ID and secret are `MCP_OAUTH_CLIENT_ID` and
   `MCP_OAUTH_CLIENT_SECRET`.
3. In Grafana, go to Administration > Users and access > Service accounts, add one
   with the Viewer role and create a token for `MCP_GRAFANA_TOKEN`.
4. Create the data folder. It holds the proxy's signing keys:

   ```bash
   mkdir -p /mnt/user/appdata/mcp/auth-proxy
   chown 99:100 /mnt/user/appdata/mcp/auth-proxy
   chmod 700 /mnt/user/appdata/mcp/auth-proxy
   ```

5. Copy `nginx/default.conf.template` into place again (see [Deploy](#deploy)), set
   the variables in Portainer, redeploy, and restart `mcp-gateway`.
6. Add `mcp-oauth.azuleluna.xyz` -> `http://traefik:80` to the Cloudflare Tunnel, and
   the matching A and AAAA records on the UDM Pro.

To publish another server, add its name to the port 8081 `location` in the nginx
template. Loki logs can contain sensitive data, and anyone in `MCP Users` can read
them through Grafana.

To sign everyone out, delete the contents of the data folder and restart the
container. Access tokens otherwise last 24 hours.

## Nextcloud (OAuth, public)

`mcp-nextcloud` is served at `https://nextcloud-mcp.${DOMAIN}/mcp`, on the LAN and
over the Cloudflare Tunnel, so Claude on the web, on a phone and in Claude Code can
all use it. Users sign in with their Nextcloud account. Only the MCP and OAuth
paths are routed, and only clients identified by `claude.ai` may sign in.

Setup, on the Unraid host:

1. Install the OpenID Connect provider app and check that discovery works. The
   second command should print JSON containing `"issuer"`:

   ```bash
   docker exec -u 33 Nextcloud php occ app:install oidc
   curl -fsSL https://nextcloud.azuleluna.xyz/.well-known/openid-configuration
   ```

2. Register the MCP server. The output includes `client_id` and `client_secret`:

   ```bash
   docker exec -u 33 Nextcloud php occ oidc:create "Claude MCP" \
     https://nextcloud-mcp.azuleluna.xyz/oauth/callback \
     --token_type=jwt \
     --resource_url=https://nextcloud-mcp.azuleluna.xyz/mcp
   ```

3. Create the data folder, which the container writes to as uid 1000, and an
   encryption key:

   ```bash
   mkdir -p /mnt/user/appdata/mcp/nextcloud
   chown 1000:0 /mnt/user/appdata/mcp/nextcloud
   openssl rand -base64 32 | tr '+/' '-_'
   ```

4. Set the three `MCP_NEXTCLOUD_*` variables on the Portainer stack and redeploy.
5. Add the public hostname `nextcloud-mcp.azuleluna.xyz` -> `http://traefik:80` to
   the Cloudflare Tunnel, and the matching A and AAAA records on the UDM Pro (see
   `services/networking/traefik/README.md`).
6. Connect a client, sign in, then ask Claude to run `nc_auth_provision_access`
   and open the link it returns. That grants the server an app password, once per
   user.

Revoke access in Nextcloud under Settings > Security > Devices & sessions.

## Troubleshooting

**502 from every `/<service>/mcp` request, while `/healthz` returns 200.**
`proxy_pass` interpolates a variable, so nginx resolves backends per request
and needs a `resolver`. The template takes it from `NGINX_LOCAL_RESOLVERS`,
which the image only exports when `NGINX_ENTRYPOINT_LOCAL_RESOLVERS` is set in
the gateway's environment. Check for `no resolver defined to resolve mcp-...`
in `docker logs mcp-gateway`. A 502 reading `connect() failed` or
`Connection refused` instead means that backend container is down.

**404 from `https://mcp.<domain>/...` on the LAN.** The hostname is resolving
to Cloudflare, so the request arrives over the tunnel at the `web` entrypoint,
where this stack deliberately has no router. Unlike every other service here,
this one has no tunnel fallback, so the UDM Pro local DNS records are required,
not just a faster path - see `services/networking/traefik/README.md`. Both A
and AAAA are needed, or dual-stack clients prefer Cloudflare's IPv6 answer.
Confirm the route independently of DNS with
`curl --resolve mcp.<domain>:443:<lan-ip> https://mcp.<domain>/healthz`.

**401 on every request.** `MCP_GATEWAY_TOKEN` is empty, so the check rendered
as `"Bearer "`. Verify with
`docker exec mcp-gateway grep -q '"Bearer "' /etc/nginx/conf.d/default.conf`.

## Security Notes

- Keep the gateway on `internal_net` and off the `web` entrypoint. Only
  `mcp-auth-proxy` publishes it, through port 8081, which serves just the servers
  named in that block of the nginx template. Never add filesystem, github,
  postgres, docker or unraid there.
- `mcp-nextcloud` is public. Any Nextcloud user can sign in to it, and by default
  Claude then has that user's full read/write access. Limit the OAuth client to
  a group in Nextcloud, and use `MCP_NEXTCLOUD_DISABLED_TOOLS` to remove tools.
- Use read-only credentials where possible (GitHub token, Postgres user,
  Unraid API key).
- Rotate `MCP_GATEWAY_TOKEN` periodically.
- Keep optional services disabled unless needed.
