# Your first app: install it, or run it in a container

Files for [Your first app: install it, or run it in a container](https://benchzerolabs.com/homelab/first-app-docker/).

Run [Karakeep](https://karakeep.app/), a bookmark manager, with one command.
Make a random secret first:

```bash
openssl rand -base64 36
```

Docker (with Podman, type `podman` instead of `docker`):

```bash
docker run -d \
  --name karakeep \
  --restart=unless-stopped \
  -p 9090:3000 \
  -v karakeep-data:/data \
  -e DATA_DIR=/data \
  -e NEXTAUTH_SECRET=your-random-string \
  ghcr.io/karakeep-app/karakeep:release
```

Then open `http://<your server's address>:9090` and sign up. The first account
is the admin.

Updating:

```bash
docker pull ghcr.io/karakeep-app/karakeep:release
docker stop karakeep && docker rm karakeep
# then the same docker run command as above, with the same secret
```
