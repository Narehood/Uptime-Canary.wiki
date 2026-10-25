# Agent-assisted setup

Use this guide with an AI assistant that can read public documentation. It can
prepare your stack and walk you through Portainer, Docker Compose and your
reverse proxy. If you grant it deployment tools, it can also make the authorized
changes. You keep control of credentials and the first owner account.

For the normal installation, choose the **combined dashboard + node stack**.
The images are pulled from GitHub Container Registry; the Docker host does not
need a source build, Go, Node.js or a browser service installed.

## What to have ready

Give your assistant these non-secret details, reusing anything you already told it:

| Detail | Example |
| --- | --- |
| Deployment method | Portainer, Linux Docker Standalone |
| New or existing installation | Fresh install with a new stable stack name |
| Docker host architecture | `linux/amd64` (`x86_64`); published images are not arm64 |
| Node ID | `canary-main`; unique and persistent |
| Dashboard URL | `https://canary.example.com` |
| Proxy/VPN | NetBird, Tailscale Serve, Traefik, Caddy, or none |
| Where the proxy runs | On the Docker host, in a container, or on another host |
| Docker host's reachable private IP | A LAN or VPN interface assigned to that host |
| Dashboard host port | `18347`, unless already in use |

Do not paste tokens, passwords, setup codes, `.env` contents or unredacted
container logs into an ordinary chat. Use the tool's private secret entry if
available, or enter the values yourself in Portainer or a local editor. The
assistant can work with placeholders. Existing installations keep their node
IDs, tokens, stack name and all four persistent volumes.

## Starting prompt

Copy this into your assistant. Fill in the non-secret details you know; leave
unknown items as `unknown`. Do not add credentials to the prompt.

```text
Help me install Uptime-Canary using its published container images.
Use the combined dashboard + node stack unless I say otherwise.

My setup:
- Deployment method: Portainer / Docker Compose / unknown
- Fresh install or existing installation: unknown
- Stack/project name: unknown
- Docker host OS and architecture: unknown
- Persistent node ID: canary-main
- External dashboard URL: unknown
- Reverse proxy or VPN: unknown
- Proxy runs on the Docker host, in a container, or remotely: unknown
- Docker host private IP reachable by that proxy: unknown
- Dashboard host port: 18347
- I will enter credentials privately; do not ask me to paste them into chat.

Read these first:
https://github.com/Narehood/Uptime-Canary/wiki/Agent-Assisted-Setup
https://github.com/Narehood/Uptime-Canary/wiki/Setup-and-Testing
https://github.com/Narehood/Uptime-Canary/wiki/VPN-and-Reverse-Proxy-Setup
https://github.com/Narehood/Uptime-Canary/blob/main/deploy/portainer-stack.yml

1. Reuse details I already provided. Ask only for missing information that
   affects the deployment. Confirm whether this is fresh or existing before
   proposing credential generation, volume changes or an upgrade.
2. Check the actual current template, published tags and supported platform.
   Normal stacks pull ghcr.io/narehood/uptime-canary-node and
   ghcr.io/narehood/uptime-canary-web. Do not use development image names or
   invent a local build step. Use matching source tags for the node and web,
   and matching versions across HA peers. Explain any publication prerequisite.
3. Prepare a complete environment example with placeholders for secrets:
   CANARY_NODE_ID, CANARY_ADMIN_TOKEN, CANARY_CLUSTER_TOKEN,
   CANARY_CORS_ORIGINS, CANARY_WEB_BIND_ADDRESS, CANARY_WEB_PORT and
   CANARY_BIND_ADDRESS. Explain which are required and which have defaults.
   Use my exact browser origin, without a path or trailing slash. Bind the web
   port to a Docker-host interface reachable by my proxy; use host loopback
   only when that access path can actually reach it. Keep the node's published
   API on loopback for the bundle unless remote dashboards or HA peers need it.
4. For a fresh installation, help me generate two separate random tokens
   locally and enter them privately. Never read or print an existing .env,
   dump the resolved Compose environment, or expose setup codes or passwords.
   For an existing installation, preserve credentials and persistent state.
5. Use the template's internal dashboard-to-node connection. The browser
   connects only to the dashboard. For NetBird or a similar proxy, configure
   one root / target to the dashboard host port, normally 18347, preserve the
   full path and remove old /api or /api/ targets to node port 3100. Keep proxy
   sign-in on the whole origin and preserve Canary's Authorization header.
   Do not disable authentication or TLS verification to make it work.
6. Show the concrete configuration and deploy commands or Portainer steps.
   If deployment tools are available, use them within my authorized scope;
   otherwise guide me through the UI. Do not delete volumes, reset accounts,
   change unrelated services or regenerate existing credentials as a fix.
   Environment and host-port changes require redeployment, not just restart.
7. Guide me to obtain the private first-owner code from the web container's
   logs or /identity/setup.code and enter it directly in the dashboard. I create
   a dashboard account and password; the node admin token is not my password.
   The bundled node should register automatically. Dashboard login works
   independently of node availability. Proxy sign-in remains separate.
8. Verify image identity, container health, dashboard auth-status routing,
   owner login and fresh observations from the bundled node. Distinguish
   tests you actually ran from steps I performed or still need to perform.
   Do not send real notifications, create paid measurements or restart a
   running installation just to test it without my explicit instruction.
9. If this is an upgrade, use the repository's coordinated upgrade and backup
   guides first. Protocol 18 and 19 peers cannot exchange snapshots; upgrade
   all peers together and preserve databases plus their retained identities.
10. Finish with my URLs, image versions, non-secret settings, retained volume
    names, exact checks completed and any unresolved issue. Do not call one
    installation a complete HA or production-release certification.
```

## Deployment checklist for the agent

Read the public [stack template](https://github.com/Narehood/Uptime-Canary/blob/main/deploy/portainer-stack.yml)
and [variable table](Setup-and-Testing#bundle-environment-settings-env) before
building the configuration. The bundle already maps the admin token and origin
to the dashboard's local enrollment and allowed-origin settings. Extra
dashboard credentials or browser-visible node addresses are not required.

| Stage | What to establish |
| --- | --- |
| Preflight | Correct Docker host, supported architecture, fresh/existing state, stable project name, available port and a usable proxy-to-host route |
| Configuration | Four required variables, deliberate web binding, separate random secrets entered privately, exact external origin |
| Images | Published GHCR node/web images from matching source; `latest` can move, source tags can be rebuilt, digest overrides pin exact bytes |
| Deployment | Portainer environment fields or a private Compose `.env`; template provisions the service network and four retained volumes |
| Proxy | One root target to the dashboard, full path preserved, no separate API target, proxy identity and Canary identity kept separate |
| First owner | User enters the private setup code and a 12-to-128-character password on the dashboard; later users are added by an administrator |
| Node | Bundled node appears automatically; other nodes are verified and added from the dashboard server's network perspective |
| Handoff | Current image versions, non-secret URLs/settings, volume names, performed checks and remaining manual checks |

For Portainer, use repository `https://github.com/Narehood/Uptime-Canary`,
reference `refs/heads/main`, and Compose path `deploy/portainer-stack.yml`.
Enter the environment values before Deploy. For an update, redeploy with
**Re-pull image** enabled, keeping the same project and volumes. With Compose,
use the explicit `--env-file .env -f deploy/portainer-stack.yml` commands in
[Setup and first test](Setup-and-Testing#option-2-run-with-docker-compose).
Do not run `docker compose config` into chat: its resolved output can contain
the tokens. `docker compose config --quiet` checks the configuration without
printing it. See the [Docker CLI reference](https://docs.docker.com/reference/cli/docker/compose/config/).

Keep `canary-data`, `canary-identity`, `canary-dashboard-data` and
`canary-dashboard-identity`. Actual Docker volume names normally include the
project/stack prefix. Do not use `down --volumes` or volume pruning for a
restart or troubleshooting step. For upgrades, read
[coordinated upgrades](https://github.com/Narehood/Uptime-Canary/blob/main/docs/upgrades.md)
and [backups](https://github.com/Narehood/Uptime-Canary/blob/main/docs/backups.md).

## Read-only routing check

From the user's authenticated browser at the dashboard's origin, a GET to
`/api/auth/status` should return the dashboard's JSON sign-in status, including
`dashboard: true`. It must go to the dashboard server, not the node on 3100.
Do not submit the owner form, send login credentials or read the setup code to
perform this check. A command-line client without the proxy's session may be
redirected or refused even when the user's browser works; do not remove proxy
authentication to accommodate it.

For the symptom **"This dashboard isn't ready"**, check old `/api` targets,
path preservation, the chosen dashboard port and the exact allowed origin.
For **"No such image: uptime-canary-web:development"**, replace the old stack
with the current GHCR template and remove obsolete image overrides.

## Machine-readable source

The wiki pages are ordinary Markdown. Agents can read the
[raw guide](https://raw.githubusercontent.com/wiki/Narehood/Uptime-Canary/Agent-Assisted-Setup.md)
and [raw setup page](https://raw.githubusercontent.com/wiki/Narehood/Uptime-Canary/Setup-and-Testing.md)
without rendering the wiki UI. The application repository remains authoritative
for current template defaults, feature support and upgrade instructions.

This is an installation guide. Published containers are currently Linux amd64;
native arm64 testing is not an arm64-image claim. Tailscale networking and a
Tailscale-ping monitor are separate capabilities: publishing the dashboard on
a tailnet does not install a Tailscale client inside the node container.
