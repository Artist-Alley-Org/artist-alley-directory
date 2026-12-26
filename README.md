# Artist Alley Federation Directory

Run a directory under a hostname you control. Artist Alley operators can add that URL to discover instances whose operators opted into listing. Each directory has its own signing identity and listings.

This Docker Compose package builds the public [Artist Alley reference server](https://github.com/Artist-Alley-Org/artist-alley/tree/d94a86578bb28dc91278697bb29c1fe50608d103/app/cmd/aa-directory) at the full commit SHA in `.env.example`. Each build uses the upstream Dockerfile from the same revision.

## Start a directory

Install Docker with Compose v2 and BuildKit. Choose a hostname you control and a persistent data directory. The examples use `./state` and container UID and GID 1000.

```sh
cp .env.example .env
sudo install -d -m 0700 -o 1000 -g 1000 state
```

Set `AA_DIRECTORY_OPERATOR_URL` in `.env` to your canonical HTTPS origin, with no path or trailing slash. Set your operator name and optionally a public contact. If you change the data path, UID, or GID, create the directory with matching ownership before starting.

```sh
docker compose up -d --build --wait
curl -fsS http://127.0.0.1:8090/healthz
```

Point an HTTPS reverse proxy or tunnel at the listener and verify `/v1/operator` and `/v1/listing` through your public hostname. The listener binds to loopback by default. If the proxy runs in a different container or on another machine, set `AA_DIRECTORY_BIND` to an address that the proxy can reach on your private network. For a public directory, rate-limit `POST /v1/challenge` and `POST /v1/register` at the proxy.

Add the public URL under **Admin → Federation → Directories** in Artist Alley. The directory verifies DNS TXT records when operators elect to list their servers.

## Maintain the directory

The state directory holds the listing store, signing key, and administrative token. Keep it private and outside version control. Back up the entire directory securely so restores preserve the signing identity seen by subscribers. To upgrade, back up the state, update `AA_DIRECTORY_REVISION` to a reviewed upstream commit, and rebuild with `docker compose up -d --build --wait`.

For backup and recovery instructions, see the [upstream operations guide](https://github.com/Artist-Alley-Org/artist-alley/blob/d94a86578bb28dc91278697bb29c1fe50608d103/infra/docker/directory/README.md). The [directory protocol specification](https://github.com/Artist-Alley-Org/artist-alley/blob/d94a86578bb28dc91278697bb29c1fe50608d103/docs/spec/federation-directory/v1.md) describes signed listings and registration.

Licensed under [AGPL-3.0](LICENSE).
