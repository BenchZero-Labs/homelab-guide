# A control panel for your apps

Files for [A control panel for your apps](https://benchzerolabs.com/homelab/stack-manager/).

[Arcane](https://getarcane.app/) runs against your `apps` folder: each folder
with a `compose.yaml` shows up as a project in its web page.

- `apps/arcane/` runs Arcane itself.
- `apps/karakeep/` is Karakeep from the previous chapter, so there's a project
  to look at straight away.

```bash
cp -r apps ~/apps
cd ~/apps/arcane
cp .env.example .env   # APPS_DIR = the full path of your apps folder (run pwd in it); ENCRYPTION_KEY = openssl rand -hex 32
docker compose up -d
```

Open `http://<your server's address>:3552` and log in as `arcane`. The first
password is made up on first start; Arcane's own container has no `cat`, so
read it with a throwaway container:

```bash
docker run --rm -v arcane-data:/data alpine cat /data/initial-admin-password
```

Arcane makes you change it, then lists the apps in your `apps` folder under
Projects.

On rootless Podman, use Arcane's [instance generator](https://getarcane.app/generator)
for the socket path and settings, and switch on Podman's socket once with
`systemctl --user enable --now podman.socket`.
