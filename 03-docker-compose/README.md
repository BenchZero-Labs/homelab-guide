# Apps that come back after a restart

Files for [Apps that come back after a restart](https://benchzerolabs.com/homelab/docker-compose/).

[Karakeep](https://karakeep.app/) with its full setup (the app, Meilisearch for
search, and Chrome for page screenshots) as a compose file, plus the Podman
quadlet version.

```bash
cd karakeep
cp .env.example .env   # set your server's address and two random strings (openssl rand -base64 36 | tr -dc 'A-Za-z0-9')
docker compose up -d
```

Open `http://<your server's address>:9090` and sign up; the first account is
the admin. Then set `DISABLE_SIGNUPS=true` in `.env` and run
`docker compose up -d` again. Bookmarks are stored in the `karakeep-data` named volume, the search index in
`karakeep-search`.

Podman quadlet: copy the four files in `quadlet/` to
`~/.config/containers/systemd/`, put the `.env` from above in
`~/apps/karakeep/`, then:

```bash
systemctl --user daemon-reload
systemctl --user start karakeep
loginctl enable-linger $USER
```
