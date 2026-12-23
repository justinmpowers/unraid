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
| **Env vars** | `TZ`, `CACHE_PATH` |

It needs the external `mc_net` network (part of the one-time network setup in the root README).

First login: Crafty writes it to `${CACHE_PATH}/crafty/config/default-creds.txt`. Log in at
`https://<unraid-ip>:8443` (expect a self-signed certificate warning), change the password, then delete the file.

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
- Only 8443 and 25565–25570 are published. Nothing here is behind Traefik, so the UI is LAN-only.
- The image bundles Java 8, 11, 17, 21 and 25, so any modpack version is covered.
