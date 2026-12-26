# Your own photos and videos

Files for [Your own photos and videos](https://benchzerolabs.com/homelab/own-photos/).

`apps/immich/` is Immich's own compose file and `.env` example, unchanged,
saved as `compose.yaml` so Arcane lists it with the other apps. Immich changes
these between versions, so for a new install it's better to download fresh
copies (the commands are in the chapter).

```bash
cp -r apps/immich ~/apps/immich
cd ~/apps/immich
cp .env.example .env   # DB_PASSWORD = openssl rand -hex 16; uncomment TZ and set yours
docker compose up -d
```

Open `http://<your server's address>:2283` and create the first account,
which becomes the admin.

Your photos land in `./library` and the database in `./postgres`, next to
`compose.yaml`. Change `UPLOAD_LOCATION` in `.env` before the first start if
you want the photos on a bigger disk.
