# Setup and first test

This guide gets one Uptime-Canary node and its dashboard running, then checks
that monitoring, notifications and restart persistence work for you.

The container instructions describe development checkpoint
[`34442cc`](https://github.com/Narehood/Uptime-Canary/commit/34442cc040f2b00f17ba45b3a6bfb338d0552b14),
which merged [PR #12](https://github.com/Narehood/Uptime-Canary/pull/12).
The tested PR head `75866ec` passed native Windows amd64, Linux amd64 and
Linux arm64 packaging with 23/23 process proofs on each platform, actual PM2
and sandboxed Chromium on both Linux architectures, both published-baseline
upgrade cases on Linux amd64, Alpine runtime/race/Compose checks and all three
image builds. CodeRabbit skipped source review because of file and usage
limits. Protocol **19** requires a coordinated upgrade of older peers.
Published containers are **Linux amd64 only**;
native arm64 binary validation does not establish an arm64 container image.
This is a testing checkpoint, not a tagged production release.

The [publication run](https://github.com/Narehood/Uptime-Canary/actions/runs/40187171737)
published the node, dashboard and optional GameDig service images and passed
credential-free Docker pulls. Their `latest` and
`sha-34442cc040f2b00f17ba45b3a6bfb338d0552b14` tags were also checked
independently for anonymous registry access and the matching revision. The
normal bundle uses only the node and dashboard images.

**The normal container flow is now:** open the dashboard, create its first
owner account, sign in, then select or add nodes. The bundled local node is
added automatically. Dashboard accounts share one node list with
administrator, editor and viewer permissions. The browser contacts only the
dashboard; its server contacts the nodes. Node accounts remain separate.

For NetBird, Tailscale or another reverse proxy, also read
[VPN and reverse-proxy setup](VPN-and-Reverse-Proxy-Setup). An existing
installation should use the upgrade steps below before changing its routes.

For a fresh bundle, start with the [complete environment example](#bundle-environment-settings-env)
below. To use an AI agent, follow [Agent-assisted setup](Agent-Assisted-Setup)
and copy its starting prompt.

Use a new test checkout for your first run. An existing checkout may already
contain a private configuration and database; the initialization script leaves
an existing `.env` unchanged rather than creating a separate test installation.

## Choose a setup

| Setup | Install on your computer | Dashboard |
| --- | --- | --- |
| Local source on Windows amd64 or Linux amd64/arm64 (optional direct-mode development) | Git, Go 1.27.3, Node.js 24.13 or newer within version 24, and npm | `http://127.0.0.1:5173` |
| Docker Compose | Git, Docker with Compose, and Node.js 24 for the one-time secret-generation helper below | `http://127.0.0.1:18347` |
| Portainer | A Linux amd64 Docker Standalone environment; images are pulled from GitHub | Your stack's published address, port `18347` by default |

Node.js is used by the local setup tools and dashboard build. The compiled
monitoring node runs independently of Node.js, PM2, the dashboard and its peers.
GitHub Actions builds the published images; Portainer deployments need neither
Go nor Node.js on the Docker host. The Compose option uses Node.js only for
its one-time configuration helper. Portainer users can generate tokens with
PowerShell or OpenSSL as described below.

## Option 1: Run locally from source

This optional Vite workflow uses direct node accounts and a browser-reachable
node URL. To test dashboard-owned accounts and server-side node connections,
use the Docker/Portainer options instead.

Use PowerShell/Git Bash on Windows or a shell on Linux, with the prerequisites
above installed. Native macOS operation is not an established supported profile;
use Docker with Linux containers on macOS. Checks that depend on an
operating-system manager have their own platform requirements.

### 1. Get the tested source

```sh
git clone https://github.com/Narehood/Uptime-Canary.git Uptime-Canary-testing
cd Uptime-Canary-testing
git checkout 34442cc040f2b00f17ba45b3a6bfb338d0552b14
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

Generate the local configuration, then pull and start the published services:

```sh
npm run init
docker compose --env-file .env -f deploy/portainer-stack.yml pull
docker compose --env-file .env -f deploy/portainer-stack.yml up -d
docker compose --env-file .env -f deploy/portainer-stack.yml ps
```

No `npm ci` is needed just to run the initializer: it uses Node's built-in
modules. Node.js and npm are only needed on the host for that helper. If you
prefer to supply secrets through Portainer instead, use option 3.

For a custom domain, LAN access or a remote proxy, edit your private `.env`
locally using the [bundle environment settings](#bundle-environment-settings-env)
before running Compose. The initializer's localhost origins do not allow your
external HTTPS domain automatically. Keep its generated tokens.

Open the dashboard at <http://127.0.0.1:18347>. The node's optional health
endpoint is <http://127.0.0.1:3100/healthz>; its URL is **not** entered in the
container dashboard's sign-in form. The bundle already supplies its private
Docker destination to the dashboard server.

Read the private setup code from the **web/dashboard** container's logs:

```sh
docker compose --env-file .env -f deploy/portainer-stack.yml logs --tail 100 web
```

Create the owner account using that code, an account name and a 12-to-128-character
password. The UI signs in automatically. The code also lives at
`/identity/setup.code` inside the web container and stops working once an owner
exists. Do not post that code or the logs containing it publicly. Later accounts
are created by a dashboard administrator in **Accounts**.

The node admin token enrolls the bundled node; it is not a dashboard login
password. An existing node account does not become a dashboard account.
Sign-in and account management work even while all monitoring nodes are down.

Useful commands:

```sh
docker compose --env-file .env -f deploy/portainer-stack.yml logs --tail 100 node
docker compose --env-file .env -f deploy/portainer-stack.yml logs --tail 100 web
docker compose --env-file .env -f deploy/portainer-stack.yml stop
docker compose --env-file .env -f deploy/portainer-stack.yml start
```

There are four named volumes in the bundle:

| Volume | Retained state |
| --- | --- |
| `canary-data` | Monitoring node database and history |
| `canary-identity` | Monitoring node identity/sequence state |
| `canary-dashboard-data` | Dashboard accounts, sessions and encrypted node registry |
| `canary-dashboard-identity` | Dashboard decryption key and setup/identity material |

Keep the Compose project/directory name stable so restarts select those same
volumes. Ordinary `docker compose down` keeps them; `down --volumes` removes
persistent data and is not a restart. Retain the dashboard database and its
matching key, protecting the identity volume separately from database backups.
Do not delete volumes to fix sign-in or enrollment.

The root `compose.yaml` remains an optional source-build setup:
`docker compose --profile web up --build -d`.

## Option 3: Portainer

Follow the detailed
[Portainer and separate stacks guide](https://github.com/Narehood/Uptime-Canary/blob/main/docs/portainer.md).
It covers registry images, the exact stack variables, separate node/dashboard
stacks, LAN access and reverse proxies.

Each monitoring host needs a unique node ID and its own database and identity
volumes. Published development images are available from GitHub Container
Registry; there is no local image build step and no registry login is needed.

<a id="build-both-images-before-deploying-the-bundle"></a>

### Pull the bundle images from GitHub

The combined stack pulls these defaults automatically:

| Service | Image |
| --- | --- |
| Node | `ghcr.io/narehood/uptime-canary-node:latest` |
| Dashboard | `ghcr.io/narehood/uptime-canary-web:latest` |

In Portainer, select the target environment, then **Stacks → Add stack →
Repository**. Use these values:

- Repository: `https://github.com/Narehood/Uptime-Canary`
- Repository reference: `refs/heads/main`
- Compose path: `deploy/portainer-stack.yml`

Enter the node ID, tokens, browser origin and bind addresses below, then deploy
the stack. Keep its stack name stable so existing data and identity volumes
remain attached. Portainer pulls the images from GHCR; it does not build them.

### Bundle environment settings (.env)

Use this with **`deploy/portainer-stack.yml`**, the combined node and dashboard
stack. The four required values are the node ID, admin token, cluster token and
dashboard origin. The other three values below make the network bindings
explicit, which matters when NetBird or another proxy runs on a different host.

In Portainer, enter these under the stack's **Environment variables**, either
as separate name/value fields or with **Load variables from .env file**. With
Docker Compose, save them in a private `.env` and use `--env-file .env` as in
option 2. Do not add an `env_file` entry to the template or commit the file.
Portainer documents both input methods under
[adding a stack](https://docs.portainer.io/user/docker/stacks/add).

```dotenv
CANARY_NODE_ID=canary-main
CANARY_ADMIN_TOKEN=REPLACE_WITH_YOUR_RANDOM_ADMIN_TOKEN
CANARY_CLUSTER_TOKEN=REPLACE_WITH_YOUR_SEPARATE_RANDOM_CLUSTER_TOKEN
CANARY_CORS_ORIGINS=https://canary.example.com

CANARY_WEB_BIND_ADDRESS=192.168.1.20
CANARY_WEB_PORT=18347
CANARY_BIND_ADDRESS=127.0.0.1
```

**Replace the example domain, private IP and token placeholders before deploying.**
Use an IP assigned to the **Docker host** and reachable by your proxy. For
NetBird, that can be the Docker host's NetBird IP. It is not the browser's IP,
the proxy server's IP, or a Docker container's IP.

| Variable | What to enter | Required or default |
| --- | --- | --- |
| `CANARY_NODE_ID` | A stable, unique identity such as `canary-main`; each additional node needs a different one. | Required |
| `CANARY_ADMIN_TOKEN` | A random node administrator/enrollment token. Keep the current value for an existing node. | Required |
| `CANARY_CLUSTER_TOKEN` | A different random token; share it only among that cluster's HA peers. | Required |
| `CANARY_CORS_ORIGINS` | The exact address in the browser, such as `https://canary.example.com`, without a path or trailing slash. For direct LAN access use `http://192.168.1.20:18347`. | Required |
| `CANARY_WEB_BIND_ADDRESS` | The Docker host interface the proxy or browser can reach. Use `127.0.0.1` for host-local access or host-local Tailscale Serve. A remote proxy needs a reachable private interface. | Defaults to `127.0.0.1` |
| `CANARY_WEB_PORT` | An available dashboard **host** port; use this same port in the proxy target. | Defaults to `18347` |
| `CANARY_BIND_ADDRESS` | The node API's host binding. Keep `127.0.0.1` for a bundled local node unless a remote dashboard or HA peer needs private access. | Defaults to `127.0.0.1` |

Generate the two tokens with the [PowerShell or OpenSSL commands below](#generate-the-portainer-tokens).
Never deploy the placeholder text. In separate Portainer fields, put only the
value in the value box, without the variable name or `=`.

No separate `CANARY_LOCAL_NODE_URL`, `CANARY_LOCAL_NODE_TOKEN` or
`CANARY_DASHBOARD_ORIGINS` entry is needed for this bundle. The template supplies
`http://node:3100`, uses the admin token for enrollment, and passes your CORS
origin to the dashboard server. The internal node listener also stays at
`0.0.0.0:3100`; the bind variables above control published host ports.
The owner account and password are created on the dashboard after deployment.

For a **standalone dashboard**, use `deploy/portainer-dashboard.yml`, set its
origin and web binding, and leave both local-node variables blank to begin with
no nodes. A **node-only** deployment uses `deploy/portainer-node.yml` and has no
dashboard web port. See [separate stacks](https://github.com/Narehood/Uptime-Canary/blob/main/docs/portainer.md#deploy-separate-dashboard-and-node-stacks).

Changing an environment value requires **redeploying the stack**. A restart
alone keeps the existing environment and host bindings. For a new application
version in Portainer, enable **Re-pull image** when redeploying. Retain the same
stack name, node ID, credentials and all four data/identity volumes.

### One proxy target for the whole dashboard

For a dashboard behind NetBird or another reverse proxy, configure:

| Setting | Value |
| --- | --- |
| Public address | `https://canary.example.com` |
| Location/path | `/` |
| Backend | `http://192.168.1.20:18347` (your Docker host's reachable private IP) |
| Preserve Full Path | **Enabled** |
| Separate `/api` or `/api/` target | **Remove it** |

The root target handles the page **and** `/api/`. An old `/api/` target to port
3100 overrides that route and can break dashboard sign-in even when the page
loads. Keep proxy authentication on the whole dashboard. Read the
[NetBird instructions](VPN-and-Reverse-Proxy-Setup#netbird-reverse-proxy).

### Choose an image version

`latest` follows `main`. To select this guide's published source checkpoint
for both services, set this optional stack variable:

```text
CANARY_IMAGE_TAG=sha-34442cc040f2b00f17ba45b3a6bfb338d0552b14
```

Use the same image tag on all cluster nodes and upgrade them together. A commit
tag identifies source; use a full image digest override for fixed image bytes.
Available tags appear in [GitHub Packages](https://github.com/Narehood/Uptime-Canary/packages),
and the [Container images workflow](https://github.com/Narehood/Uptime-Canary/actions/workflows/container-images.yml)
records publishing and anonymous-pull checks.

### Upgrade an existing static-dashboard stack

1. Keep the same stack/project name, node ID, admin/cluster tokens, and existing
   `canary-data` and `canary-identity` volumes. Use the updated
   `deploy/portainer-stack.yml` from `main`; pulling only a new web image does
   not add its new environment settings and named volumes.
2. Remove old `uptime-canary-*:development` image overrides and an old
   `CANARY_PULL_POLICY=never`, unless deliberately using your own preloaded
   images. Pull both matching GHCR images. The updated bundle supplies the
   local node URL/token and declares both new dashboard volumes.
3. Set `CANARY_CORS_ORIGINS` to the exact browser origin and redeploy the stack.
   A container restart alone retains old environment values and port mappings.
4. Create the separate dashboard owner using the setup code from the **web**
   container's log. Your existing monitoring node accounts and data remain.
5. After the new images are running, route the complete HTTPS origin, including
   `/api/`, to the dashboard's port 18347. Remove any earlier separate `/api/`
   target to the node's port 3100. Keep proxy authentication protecting the
   complete origin. See the [proxy guide](VPN-and-Reverse-Proxy-Setup).

Do not regenerate credentials or replace identity/database volumes as an
upgrade step. Updating environment values requires redeployment of the affected
stack with its existing name and volumes.

For a protocol-18 installation, upgrade all peers to protocol 19 together using
the [coordinated upgrade procedure](https://github.com/Narehood/Uptime-Canary/blob/main/docs/upgrades.md).
Mixed versions refuse peer exchange. Preserve the original state and take the
documented backups before upgrading; these are not fresh-install instructions.

### Create the first dashboard owner

Open the dashboard container's **Logs** in Portainer and read its private setup
code. On the dashboard page, enter that code, choose an account name and a
12-to-128-character password, and confirm the password. The UI signs in after
setup. Only the first owner uses this code; administrators create later users
on **Accounts**, choosing administrator, editor or viewer.

The shared **Nodes** list shows the bundled node automatically. Select it to
open its monitors. A standalone dashboard can start with no nodes: sign in,
then use **Nodes > Add node**. The node address must be reachable from the
dashboard server/container, rather than from the browser device. Verification
is read-only; confirm the returned node ID before adding it. Selecting another
saved node needs no additional sign-in.

If a local enrollment token was wrong, correct the deployment value and
redeploy; unfinished enrollment retains its registration and retries. Its
address can also be corrected before identity discovery. Disabling or moving
an already proved local destination exposes Remove; provisioned credentials
still require confirmed revocation at the old endpoint. Keep it reachable
until removal completes. Do not wipe dashboard volumes. The detailed
[deployment guide](https://github.com/Narehood/Uptime-Canary/blob/main/docs/portainer.md)
describes recovery and adoption of a node registered manually.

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
CANARY_BIND_ADDRESS=127.0.0.1
CANARY_CORS_ORIGINS=http://192.168.1.20:18347
```

Then open `http://192.168.1.20:18347`. No node API address is needed on the
container dashboard's sign-in page. The example keeps the node's published
API on host loopback; the bundled dashboard reaches it through Docker's private
service network. Publish the node on a private interface only if remote
dashboard servers or HA peers need to reach it.

The dashboard bind address defaults to `127.0.0.1`, so changing only its port
does not make it reachable from another computer. Keep loopback when accessing
it locally or through a host-local reverse proxy. With a remote proxy, bind to
the intended reachable private host interface.

When the dashboard host port or hostname changes, update its exact external
origin in `CANARY_CORS_ORIGINS` and redeploy the dashboard (or the combined
bundle). The template passes this to `CANARY_DASHBOARD_ORIGINS`. Server-to-node
requests send no browser Origin. Only a legacy direct/static dashboard needs
the browser origin allowed on each monitoring node too. Relaunch native
processes or redeploy affected containers; a plain restart keeps old settings.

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
Use the admin token as a node enrollment credential for the container
dashboard. Dashboard sign-in uses its own owner account and password. Share
the cluster token with future HA peers, while giving each node its own admin
token. A standalone dashboard with no bundled node needs no enrollment token
until you add a node.

For your first node, `CANARY_NODE_ID=canary-main` is a valid choice. Choose it
before the first startup, keep it stable and use a different ID for every
additional node. `CANARY_NODE_NAME` is the friendly display name.

## First monitoring and notification test

Use a dedicated test notification destination that you control.

1. In the container dashboard, select the intended registered node first.
   In **Monitors**, choose **New monitor** and select **Manual**. Name it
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

For the container dashboard, the browser reaches the **dashboard only**. Give
`CANARY_WEB_BIND_ADDRESS` the private host interface reachable from your LAN/VPN
or reverse proxy, and allow the exact browser origin through
`CANARY_CORS_ORIGINS`. Do not enter the browser's `127.0.0.1` as a remote host.
Docker-internal `http://node:3100` belongs to the dashboard-to-node hop; the
browser does not need to resolve it.

Use HTTPS for the external dashboard, and HTTPS or a trusted encrypted private
network for server-to-node traffic. An HTTPS page can use a private HTTP node
through the dashboard server without a browser mixed-content request. The
dashboard container must still have working DNS and network routes to its
registered nodes. Protect the complete external origin with your proxy policy.
See [NetBird, Tailscale and other proxies](VPN-and-Reverse-Proxy-Setup).

For the optional Vite/direct-mode workflow, the browser contacts a node
directly. That workflow still requires a browser-reachable node API URL,
matching node CORS origins, and an HTTPS node when the page uses HTTPS.
Node APIs carry credentials and private configuration; use private/VPN access
or a properly secured HTTPS endpoint.

## Adding more nodes

Start with one node working, then distinguish dashboard registration from HA
peering:

1. Give every node a unique persistent `CANARY_NODE_ID`, its own database and
   identity volumes, and its own administrator credentials.
2. In the dashboard's shared **Nodes > Add node**, verify the node using its
   private server-reachable origin and administrator enrollment credential.
   Confirm the proved ID. The dashboard provisions dedicated role credentials
   and stores them encrypted. All dashboard users see the same list; their
   roles control access. No browser-side private route or extra login is needed.
3. To make monitoring nodes HA peers as well, configure the same
   `CANARY_CLUSTER_TOKEN` on them, distinct from their account tokens.
4. Set reciprocal `CANARY_PEERS` entries using node-reachable API origins, for
   example `[{"id":"canary-office","url":"http://10.0.0.12:3100"}]` from
   `canary-home`, and a matching entry back from `canary-office`. Redeploy
   affected containers after changing the environment.
5. Assign the intended nodes to each monitor. Registering a node does not
   configure peering, change its identity or copy an unrelated cluster's
   monitoring configuration. A selected entry node shows its own cluster's
   replicated view; the dashboard does not combine unrelated monitor lists.
6. Use matching versions across peers. Protocol 19 rejects another peer
   protocol. The published images here are amd64; use the validated native
   arm64 profile when appropriate rather than assuming an arm64 image exists.

An outage recovers only when all assigned nodes have fresh Up observations.
During a partition, independent sides may each send an alert. Duplicates are
permitted; the system does not promise global exactly-once notification delivery.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Go is missing or too old | Install Go 1.27.3 for this checkpoint. The wrapper checks `CANARY_GO`, then `.canary/tools/go`, then `go` on `PATH`. |
| Node/npm version error | Use Node.js 24.13 or newer within version 24. |
| Initializer says `.env` already exists | It preserved your existing settings. Use those credentials for that installation, or choose a separate test checkout. |
| Portainer says `No such image: uptime-canary-node:development` or `uptime-canary-web:development` | Select the current `main` repository reference and `deploy/portainer-stack.yml`. Remove old local-development image overrides and `CANARY_PULL_POLICY=never`, then redeploy. The updated stack pulls both GHCR images automatically. |
| Node health URL does not open | Check the node terminal/container logs, port 3100 availability, bind address and firewall. |
| Container dashboard loads but says "This dashboard isn't ready" or its sign-in status cannot be read | Remove any separate `/api` or `/api/` proxy target, particularly one to port 3100. Keep one `/` target to dashboard port 18347 with Preserve Full Path enabled. Then retry or reload. Also check the exact allowed origin and proxy session. Dashboard sign-in does not depend on node availability. |
| A registered node cannot be reached | Check its saved URL, DNS, private routing, certificate and enrollment credential from the dashboard container. Browser VPN access alone is insufficient. |
| Admin token is rejected | A node enrollment token is not a dashboard login. Use the dashboard account/password for sign-in and a current node administrator token for enrollment. Bootstrap variables only initialize an empty account database; editing them does not reset existing credentials. See the authentication recovery documentation. |
| A monitor remains Pending | Check its required local service/socket/account and worker availability. For PM2, only version 6.0.8 is in the tested profile; actual Windows PM2 interoperability remains unverified. |
| Recovery does not arrive | First confirm a down notification was accepted for that destination and every assigned node now has fresh Up observations. |
| Data seems missing after a container restart | Check the Compose project name and that the original database and identity volumes are attached. |

## Keep data and upgrades deliberate

Retain node databases and identity state, the dashboard account database and
its matching retained decryption key, and your private deployment configuration.
Use the documented
[backup and restore procedure](https://github.com/Narehood/Uptime-Canary/blob/main/docs/backups.md)
rather than copying an active SQLite file or rolling identity state back with
an old database. Upgrade cluster members together.

Further reference:

- [README quickstart](https://github.com/Narehood/Uptime-Canary#quickstart)
- [VPN and reverse-proxy setup](VPN-and-Reverse-Proxy-Setup)
- [Dashboard accounts and node registry](https://github.com/Narehood/Uptime-Canary/blob/main/docs/dashboard-control-plane.md)
- [Authentication and account recovery](https://github.com/Narehood/Uptime-Canary/blob/main/docs/authentication.md)
- [Notification configuration and delivery](https://github.com/Narehood/Uptime-Canary/blob/main/docs/notifications.md)
- [PM2 deployment prerequisites](https://github.com/Narehood/Uptime-Canary/blob/main/docs/pm2-monitors.md)
- [Protocol 19 checkpoint](https://github.com/Narehood/Uptime-Canary/pull/12)
- [Agent-assisted setup and starting prompt](Agent-Assisted-Setup)
