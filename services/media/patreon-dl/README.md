# patreon-dl

Runs [patreon-dl-docker](https://github.com/justinmpowers/patreon-dl-docker) as two containers:

- **patreon-dl-download**: downloads new posts from the creators you support, on `PATREON_DL_CRON_SCHEDULE` (default: daily at 12:00).
- **patreon-dl-server**: web UI for browsing the downloads, at `https://patreon.${DOMAIN}`, behind Authentik. The app has no login of its own, so no host port is published.

## First-time setup (on the Unraid host)

1. Create the config and data folders, owned by `nobody:users` (99:100, the user the containers run as):

   ```bash
   mkdir -p /mnt/user/appdata/patreon-dl /mnt/user/data/patreon
   curl -fsSL https://raw.githubusercontent.com/justinmpowers/patreon-dl-docker/main/main.conf.example \
     -o /mnt/user/appdata/patreon-dl/main.conf
   chown -R 99:100 /mnt/user/appdata/patreon-dl /mnt/user/data/patreon
   chmod 600 /mnt/user/appdata/patreon-dl/main.conf
   ```

2. Edit `main.conf`: set `target.url` (comma-separated creator URLs) and `cookie`. To get the cookie, see the [patreon-dl wiki](https://github.com/patrickkfkan/patreon-dl/wiki/How-to-obtain-Cookie). The cookie gives full access to the Patreon account, so keep it private.

3. In Authentik, create a Proxy Provider (forward auth, single application) for `patreon.${DOMAIN}`, plus an Application, and assign it to the embedded outpost.

4. In Portainer, add a Git stack `media-patreon-dl` with compose path `services/media/patreon-dl/docker-compose.yml`, and set the variables from [.env.example](.env.example).

The deploy fails with a clear error if `main.conf` is missing, because the bind mount won't create it.

## Everyday use

```bash
# Download now instead of waiting for the schedule
docker exec patreon-dl-download run-download-batch.sh

# After editing main.conf (e.g. a new cookie when patron-only posts show as locked)
docker restart patreon-dl-download
```

The web UI starts once the first download has created the database.
