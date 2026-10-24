# Setup and first test

This guide gets one Uptime-Canary node and its dashboard running, then checks
that monitoring, notifications and restart persistence work for you.

The starting point is development commit
[`13420f9`](https://github.com/Narehood/Uptime-Canary/commit/13420f9a0c99aec61f98b90c1b73acf34e300e68),
which merged [PR #9](https://github.com/Narehood/Uptime-Canary/pull/9) and retains
protocol 18. Its identical tested PR head `03d8279` passed all eight checks, including
22 process proofs on Windows amd64, Linux amd64, Linux arm64 and Alpine.
Actual PM2 interoperability passed on both native Linux architectures.
This is a testing checkpoint, not a tagged production release.

Use a new test checkout for your first run. An existing checkout may already
contain a private configuration and database; the initialization script leaves
an existing `.env` unchanged rather than creating a separate test installation.

## Choose a setup

| Setup | Install on your computer | Dashboard |
| --- | --- | --- |
| Local source on Windows amd64 or Linux amd64/arm64, recommended for a first test | Git, Go 1.27.3, Node.js 24.13 or newer within version 24, and npm | `http://127.0.0.1:5173` |
| Docker Compose | Git, Docker with Compose, and Node.js 24 for the one-time secret-generation helper below | `http://127.0.0.1:18347` |
| Portainer | A Linux Docker Standalone environment; build the node and dashboard images on the target Docker host | Your stack's published address |

Node.js is used by the local setup tools and dashboard build. The compiled
monitoring node runs independently of Node.js, PM2, the dashboard and its peers.
The Docker images build their own Go and web dependencies; Go is not needed on
the Docker host. The Portainer instructions also explain setup without a local
Node.js installation.

## Option 1: Run locally from source

Use PowerShell/Git Bash on Windows or a shell on Linux, with the prerequisites
above installed. Native macOS operation is not an established supported profile;
use Docker with Linux containers on macOS. Checks that depend on an
operating-system manager have their own platform requirements.

### 1. Get the tested source

```sh
git clone https://github.com/Narehood/Uptime-Canary.git Uptime-Canary-testing
cd Uptime-Canary-testing
git checkout 13420f9a0c99aec61f98b90c1b73acf34e300e68
```

The checkout command selects the tested checkpoint. It is normal for Git to
report a detached HEAD when you check out a commit for testing.

### 2. Install dependencies and start the node

In your first terminal:

```sh
npm ci
npm run init
npm run dev
```

The initializer generates a private `.env` with random admin and cluster tokens.
The development command builds the Go executable and starts the API at
`http://127.0.0.1:3100`. The first build downloads Go dependencies and can take
longer than later starts. Leave this terminal running.

Open <http://127.0.0.1:3100/healthz>. A running node returns:

```json
{"ok":true}
```

The default node ID is `canary-1`. Its database is `.canary/canary.db`, and its
separately retained identity state defaults to `.canary/.canary-identities`.

### 3. Start the dashboard

Open a second terminal in the same test checkout:

```sh
npm run dev:web
```

Open <http://127.0.0.1:5173>. Keep both terminals open while testing.

### 4. Sign in for the first time

1. Enter the node API address: `http://127.0.0.1:3100`.
2. Choose account-token sign-in for the first connection.
3. Open your generated `.env` locally in your editor. Copy the value of
   `CANARY_ADMIN_TOKEN` into the dashboard's token field. The cluster token is
   for peer synchronization and cannot be used to sign in.
4. Follow the password-setup prompt, or open **Your account** to set a password.
   You can then use password sign-in and optionally enable an authenticator.

There is no shared default password. Keep the generated tokens private; do not
paste them into issues, screenshots or source control. Accounts belong to one
node and do not automatically appear on another node.

### 5. Check the CLI, optionally

In another terminal in the same checkout:

```sh
npm run canary -- status
npm run canary -- monitors
```

The wrapper reads local CLI credentials from your `.env`. You do not need to
put a token into the command line. Each wrapper invocation builds its CLI
executable before contacting the node.

## Option 2: Run with Docker Compose

Use Docker Desktop with Linux containers on Windows/macOS, or Docker Engine and
Compose on Linux. Use a new checkout, as in option 1, and select the same commit.

Generate the local configuration, then build and start both services:

```sh
npm run init
docker compose --profile web up --build -d
docker compose ps
```

No `npm ci` is needed just to run the initializer: it uses Node's built-in
modules. Node.js and npm are only needed on the host for that helper. If you
prefer to supply secrets through Portainer instead, use option 3.

Open:

- Dashboard: <http://127.0.0.1:18347>
- Node health: <http://127.0.0.1:3100/healthz>
- Node API address to enter in the dashboard: `http://127.0.0.1:3100`

Use the generated admin token to sign in, then set a password as described
above. The browser connects directly to the node; the static dashboard does
not proxy API calls or hold the node's credentials.

Useful commands:

```sh
docker compose logs --tail 100 node
docker compose --profile web logs --tail 100 web
docker compose --profile web stop
docker compose --profile web start
```

The node uses separate named volumes for its database (`canary-data`) and
identity state (`canary-identity`). Keep your Compose project/directory name
stable so a later start selects the same volumes. Ordinary `docker compose down`
keeps them; adding `--volumes` removes persistent data and is not a restart.

## Option 3: Portainer

Follow the detailed
[Portainer and separate stacks guide](https://github.com/Narehood/Uptime-Canary/blob/main/docs/portainer.md).
It covers image builds, the exact stack variables, separate node/dashboard
stacks, LAN access and reverse proxies.

There are no published release images to pull. Build the images from the
intended commit on the Docker host where the stack will run, or supply images
through your own registry. Each monitoring host needs a unique node ID and
its own database and identity volumes.

### Build both images before deploying the bundle

The combined stack uses `uptime-canary-node:development` and
`uptime-canary-web:development`. These are local image names, not published
images. The stack does not build them or pull them from a registry. Build
both images on the same Docker host/environment where you deploy the stack.

In Portainer:

1. Select the environment that will run the stack.
2. Open **Images**, then **Build a new image**.
3. Select the URL build method (under **Upload** in some versions).
4. Use this repository URL for both builds, pinned to the tested checkpoint:

   ```text
   https://github.com/Narehood/Uptime-Canary.git#13420f9a0c99aec61f98b90c1b73acf34e300e68
   ```

5. Build each image with the corresponding values:

   | Image name/tag | Dockerfile path |
   | --- | --- |
   | `uptime-canary-node:development` | `Dockerfile.node` |
   | `uptime-canary-web:development` | `Dockerfile.web` |

6. Wait for each build to finish successfully and confirm both tags appear
   in **Images** on the target environment.
7. After setting the variables below, deploy or redeploy the combined stack with Compose path
   `deploy/portainer-stack.yml`. Keep the same node ID, tokens and stack name.

Use the full repository URL as the build context, not a raw Dockerfile URL:
the Dockerfiles need the application files from that repository. Portainer's
[image-build instructions](https://docs.portainer.io/user/docker/images/build)
describe its URL and Dockerfile-path fields.

If you have terminal access to the target Docker host instead, these are the
equivalent build steps:

```sh
git clone https://github.com/Narehood/Uptime-Canary.git Uptime-Canary-build
cd Uptime-Canary-build
git checkout 13420f9a0c99aec61f98b90c1b73acf34e300e68
docker build -f Dockerfile.node -t uptime-canary-node:development .
docker build -f Dockerfile.web -t uptime-canary-web:development .
```

An image built on your desktop or the Portainer server is not automatically
available to a different remote Docker environment. Build on the target host,
or publish to your registry and pull it there. If you choose different image
names, set `CANARY_NODE_IMAGE` and `CANARY_WEB_IMAGE` in the stack to those names.

### Choose the dashboard host port

The default dashboard host port is `18347` in the pinned checkpoint above.
Set `CANARY_WEB_PORT` explicitly to select another available host port. An
existing value, including `8080`, remains in effect until you change it and
redeploy. The default change is recorded in
[PR #9](https://github.com/Narehood/Uptime-Canary/pull/9).
The dashboard still listens on port `8080` inside its container.

For example, if your Docker host's LAN address is `192.168.1.20`, set these
stack environment variables in Portainer. Replace the example IP with your
actual Docker host's LAN address:

```text
CANARY_WEB_PORT=18347
CANARY_WEB_BIND_ADDRESS=192.168.1.20
CANARY_BIND_ADDRESS=192.168.1.20
CANARY_CORS_ORIGINS=http://192.168.1.20:18347
```

Then open the dashboard at `http://192.168.1.20:18347` and enter
`http://192.168.1.20:3100` as its node API address. Both host bind-address
settings default to `127.0.0.1`, so changing only the port does not make a
loopback-only installation reachable from another computer. Keep loopback
bindings if you are accessing it locally or through a host-local reverse proxy.

An existing `CANARY_WEB_PORT` override remains in effect. Update the exact
`CANARY_CORS_ORIGINS` browser origin on every node whenever the dashboard's
host port or address changes, then redeploy the affected Portainer stack(s).
For the combined bundle, redeploy it once. With separate stacks, redeploy the
node stack for CORS changes and the dashboard stack for host-port changes.
A plain container restart retains its previous environment and port bindings.
Compose users should use `docker compose up -d` with the same Compose file,
project name and environment values originally used. Do not regenerate tokens
or replace database/identity volumes to change a dashboard port.

### Generate the Portainer tokens

For either the combined dashboard/node stack or a node-only stack, generate
two independent random tokens: one for `CANARY_ADMIN_TOKEN` and one for
`CANARY_CLUSTER_TOKEN`. The commands below produce 32-byte tokens written as
64 hexadecimal characters.

**Windows PowerShell:** this generates both values, labelled with their field
names. It works without Node.js or OpenSSL:

```powershell
$rng = [Security.Cryptography.RandomNumberGenerator]::Create()
foreach ($name in 'CANARY_ADMIN_TOKEN', 'CANARY_CLUSTER_TOKEN') {
    $bytes = New-Object byte[] 32
    $rng.GetBytes($bytes)
    "$name=$([BitConverter]::ToString($bytes).Replace('-', '').ToLowerInvariant())"
}
$rng.Dispose()
```

**Linux with OpenSSL:** run this command twice, using the first result for the
admin token and the second result for the cluster token:

```sh
openssl rand -hex 32
```

In Portainer's stack environment variables, paste only the generated value
into each matching field; do not include the `CANARY_ADMIN_TOKEN=` or
`CANARY_CLUSTER_TOKEN=` label in the value box. Keep the tokens private.
Use the admin token for the first dashboard sign-in. Share the cluster token
with future peer nodes, while giving each node its own admin token.

For your first node, `CANARY_NODE_ID=canary-main` is a valid choice. Choose it
before the first startup, keep it stable and use a different ID for every
additional node. `CANARY_NODE_NAME` is the friendly display name.

## First monitoring and notification test

Use a dedicated test notification destination that you control.

1. In **Monitors**, choose **New monitor** and select **Manual**. Name it
   `Setup test`, assign it to `canary-1` (or your configured node), select **Up**
   and save. Wait for its observation to become Up.
2. In **Channels**, create a notification channel for your test destination.
   The channel's test action sends a real message; run it when you want to
   verify that destination.
3. Edit the manual monitor and attach the channel before starting the outage.
   Leave retries at zero and repeats off for this first test.
4. Edit its manual status to **Down** and save. Wait for a Down observation,
   an open incident and an accepted down notification in the delivery view.
5. Edit its manual status back to **Up**. Wait for the incident to resolve and
   the corresponding recovery notification to be accepted.
6. Stop and start the node, using `Ctrl+C` and `npm run dev` locally or the
   Compose stop/start commands. Reconnect the dashboard. The monitor,
   configuration and retained history should still be there.
7. Add an HTTP monitor for a service you intend to monitor. Assign the correct
   node and notification channel, then confirm it receives actual observations.

A provider accepting a notification is different from delivery to an inbox or
device. Check both the delivery view and your test destination. A Pending or
Unknown observation is not a healthy result and does not recover an outage.

## Access from another computer

The default listeners are loopback-only. A browser on another computer cannot
reach your node using that browser's `127.0.0.1`.

For a LAN or VPN deployment:

- Give the node an intended reachable interface: `CANARY_HOST` for a local
  binary, or `CANARY_BIND_ADDRESS` for the container's published host port.
- For the dashboard container, configure `CANARY_WEB_BIND_ADDRESS` as needed.
  The local Vite development server also binds loopback by default; use the
  container/static dashboard deployment for a shared installation.
- Put the exact browser origin, including scheme and port, in
  `CANARY_CORS_ORIGINS`. Relaunch a native node, or redeploy the container stack
  to apply the changed environment. A URL path is not part of an
  origin. `http://localhost:18347` and `http://127.0.0.1:18347` are different origins.
- Enter a browser-reachable node URL in the dashboard. A Docker service name
  such as `node` is not normally an address your browser can resolve.
- Use HTTPS for traffic outside a trusted private network. An HTTPS dashboard
  also needs an HTTPS node URL; otherwise browsers block mixed content.

The node API carries bearer credentials and private configuration. Keep it on a
trusted network/VPN or behind a properly configured HTTPS reverse proxy.

## Adding more nodes

Start with one node working before adding HA:

1. Give each node a unique persistent `CANARY_NODE_ID`, its own database and
   identity directory/volumes, and its own admin/account credentials.
2. Configure the same `CANARY_CLUSTER_TOKEN` on every peer. Keep it different
   from the nodes' account tokens.
3. Set `CANARY_PEERS` on each node to list the other nodes' IDs and API URLs.
   For example, node `canary-home` could list
   `[{"id":"canary-office","url":"http://10.0.0.12:3100"}]` on a trusted VPN.
   Configure the reciprocal entry on `canary-office`.
4. Use addresses each node can reach; `127.0.0.1` refers to that node's own
   host/container. Relaunch native nodes after environment changes; for
   containers, redeploy the stack so the containers receive the new settings.
5. Assign the intended nodes to each monitor. Connecting a dashboard to two
   nodes does not configure peering between them.
6. Run matching versions: protocol 18 nodes reject peers using another protocol.

An outage recovers only when all assigned nodes have fresh Up observations.
During a partition, independent sides may each send an alert. Duplicates are
permitted; the system does not promise global exactly-once notification delivery.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Go is missing or too old | Install Go 1.27.3 for this checkpoint. The wrapper checks `CANARY_GO`, then `.canary/tools/go`, then `go` on `PATH`. |
| Node/npm version error | Use Node.js 24.13 or newer within version 24. |
| Initializer says `.env` already exists | It preserved your existing settings. Use those credentials for that installation, or choose a separate test checkout. |
| Portainer says `No such image: uptime-canary-node:development` or `uptime-canary-web:development` | Build both images on the target Docker environment using the image-build steps above, then redeploy. The stack does not build or pull them automatically. |
| Node health URL does not open | Check the node terminal/container logs, port 3100 availability, bind address and firewall. |
| Dashboard loads but cannot connect | Check the browser-reachable API URL, CORS origin, HTTPS/mixed content and node health. |
| Admin token is rejected | Use the account token for that node. Bootstrap variables only initialize an empty account database; editing them does not reset existing credentials. See the authentication recovery documentation. |
| A monitor remains Pending | Check its required local service/socket/account and worker availability. For PM2, only version 6.0.8 is in the tested profile; actual Windows PM2 interoperability remains unverified. |
| Recovery does not arrive | First confirm a down notification was accepted for that destination and every assigned node now has fresh Up observations. |
| Data seems missing after a container restart | Check the Compose project name and that the original database and identity volumes are attached. |

## Keep data and upgrades deliberate

Retain the database, its separately stored identity state and your private
configuration. Use the documented
[backup and restore procedure](https://github.com/Narehood/Uptime-Canary/blob/main/docs/backups.md)
rather than copying an active SQLite file or rolling identity state back with
an old database. Upgrade cluster members together.

Further reference:

- [README quickstart](https://github.com/Narehood/Uptime-Canary#quickstart)
- [Authentication and account recovery](https://github.com/Narehood/Uptime-Canary/blob/main/docs/authentication.md)
- [Notification configuration and delivery](https://github.com/Narehood/Uptime-Canary/blob/main/docs/notifications.md)
- [PM2 deployment prerequisites](https://github.com/Narehood/Uptime-Canary/blob/main/docs/pm2-monitors.md)
- [Protocol 18 acceptance record](https://github.com/Narehood/Uptime-Canary/pull/8)
