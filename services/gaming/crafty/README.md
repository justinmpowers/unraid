# Crafty Controller (standby)

[Crafty Controller 4](https://craftycontrol.com/) is a web panel for running Minecraft servers. On Unraid this
stack is a **standby**: it is not deployed. The Minecraft server normally runs on the separate `mc-server` box
(10.10.1.17, `~/crafty`), and this stack is only for when that box can't keep up (for example, a busy launch
week).

Unraid has many more cores and much more RAM than `mc-server`, but each core is only about 30–40% faster. Moving
the server here helps with world generation and memory headroom more than with lag from the main game thread.

## Deploying it

Portainer Git stack, as usual:

| Field | Value |
|---|---|
| **Name** | `gaming-crafty` |
| **Compose path** | `services/gaming/crafty/docker-compose.yml` |
| **Env vars** | `TZ`, `CACHE_PATH`, `DOMAIN` |

It needs the external `mc_net` and `internal_net` networks (part of the one-time network setup in the root README).

First login: Crafty writes it to `${CACHE_PATH}/crafty/config/default-creds.txt`. Log in at
`https://crafty.azuleluna.xyz` (see below), change the password, then delete the file.

## Web UI: Traefik

The UI is served at `https://crafty.azuleluna.xyz` behind CrowdSec, with Crafty's own login. Both Crafty
instances sit behind that one hostname. A Traefik health check sends traffic only to the instance that is running: mc-server normally,
or Unraid when this stack is deployed. Switching hosts needs no proxy changes.

The route lives in Traefik's file provider (`${APPDATA_PATH}/traefik/dynamic.yml`, not in git), because mc-server
is a different machine and has no Docker labels Traefik can read. Merge this into that file:

```yaml
http:
  routers:
    crafty:
      rule: Host(`crafty.azuleluna.xyz`)
      entryPoints: [web]
      middlewares: [crowdsec@file]
      service: crafty
    crafty-lan:
      rule: Host(`crafty.azuleluna.xyz`)
      entryPoints: [websecure]
      middlewares: [crowdsec@file]
      service: crafty
  services:
    crafty:
      loadBalancer:
        serversTransport: crafty-selfsigned
        healthCheck:
          path: /          # Crafty answers 302 -> /panel/dashboard, which Traefik counts as healthy
          interval: 30s
          timeout: 5s
        servers:
          - url: https://10.10.1.17:8443   # mc-server (primary)
          - url: https://crafty:8443       # this stack, reached over internal_net (standby)
  serversTransports:
    crafty-selfsigned:
      insecureSkipVerify: true             # Crafty only serves its own self-signed cert
```

As with every other `-lan` router, `crafty-lan` gets no TLS settings, so it inherits the wildcard cert.

While this stack is down, Traefik logs a failing health check for `https://crafty:8443` every 30 s. That is
expected.

Then:

1. **Cloudflare Tunnel:** add the public hostname `crafty.azuleluna.xyz` → `http://traefik:80`, unless a wildcard
   already covers it.
2. **UDM Pro:** add the A and AAAA records for `crafty.azuleluna.xyz` (see the Traefik README) so LAN clients use
   `crafty-lan`.

There is no Authentik in front, to avoid a second login, so Crafty's own login is the only gate. Crafty can edit
server files and run commands, so give every account a strong password. If the UI is only needed at home, skip
the tunnel hostname (and drop the `crafty` router) so only `crafty-lan` exists.

## Moving the server between mc-server and Unraid

Run the server in only one place at a time. Both use the same world, so running two copies at once splits it into
two different worlds.

1. In the source Crafty, stop the server and take a backup.
2. Copy the server's folder (`servers/<server-id>/`) to the target's `import/` folder, e.g.
   `rsync -a jpowers98@10.10.1.17:crafty/data/servers/<server-id>/ ${CACHE_PATH}/crafty/import/<name>/`.
3. In the target Crafty: **Create → Import a server (folder)**. Point it at the imported folder, then set the
   server jar, Java version and memory again.
4. Move the router's 25565 port forward to the target machine. If friends connect by DNS name, update that
   record instead.

## Notes

- Memory: set the server's `-Xmx` in Crafty (8–10G is plenty for a modpack). Keep it a few GB under the 14G
  container limit.
- Only 25565–25570 are published. The UI is reached through Traefik only (see above).
- The image bundles Java 8, 11, 17, 21 and 25, so any modpack version is covered.
