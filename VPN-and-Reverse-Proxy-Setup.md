# VPN and reverse-proxy setup

The browser signs into the dashboard. The dashboard server reaches registered
monitoring nodes using its own private network connections:

```text
Browser -> HTTPS/VPN entry -> dashboard server :18347
                              -> private node A :3100
                              -> private node B :3100
```

One shared node list serves every dashboard account. Administrators manage
accounts and node enrollment, editors manage monitoring configuration, and
viewers read with the node's own secret redaction. Selecting a node needs no
additional sign-in. Registering nodes does not join their HA clusters or change
peer settings. Monitoring and alerts continue when the dashboard is stopped.

**Version requirement:** this guide uses the dashboard account server from
[PR #11](https://github.com/Narehood/Uptime-Canary/pull/11), merged as `103f5c4`.
Use matching node and dashboard image tags; the pinned checkpoint is
`sha-103f5c45f64d788f02df0a6393ac2b3fdbd42f0b`.
The original `187afae` images used direct browser
connections. Check the [publishing workflow](https://github.com/Narehood/Uptime-Canary/actions/workflows/container-images.yml)
and published tags before changing a working proxy route. These are development
images; a passing component or proxy fixture is not release approval.
Both images passed anonymous Docker pulls in the
[publication run](https://github.com/Narehood/Uptime-Canary/actions/runs/40146550582).

## Deploy and create the dashboard owner

For the bundle, deploy `deploy/portainer-stack.yml` with the usual persistent
node ID, separate random admin/cluster tokens, and exact browser origin:

```text
CANARY_NODE_ID=canary-main
CANARY_CORS_ORIGINS=https://canary.example.com
CANARY_WEB_PORT=18347
```

Generate independent secrets using the [setup guide](Setup-and-Testing#generate-the-portainer-tokens).
Keep the existing node ID, tokens, `canary-data` and `canary-identity` volumes
when upgrading. The bundle automatically supplies the dashboard with its local
node's private Docker address and enrollment credential. Its node is added
without a browser-side private address.

The new dashboard also retains **canary-dashboard-data** and
**canary-dashboard-identity**. The first contains accounts, sessions and encrypted
node credentials. The second contains the decryption key and setup/identity
material. Retain both; protect the identity volume separately from database
backups. A database without its matching key refuses to start. Never delete a
volume to solve a sign-in problem.

Open the dashboard URL. On first use, read the private setup code in the
**dashboard container's logs**, or `/identity/setup.code` inside that container.
Create the owner with that code, an account name and a 12–128-character password.
The code stops working once the first owner exists. Administrators create all
later accounts; there is no continuing public sign-up.

The node's `CANARY_ADMIN_TOKEN` authorizes enrollment. It is not the dashboard
owner's password, and an account on a monitoring node is not a dashboard account.
Proxy/VPN identity is separate from the Canary dashboard account as well.

## Separate dashboard and monitoring hosts

Deploy `deploy/portainer-dashboard.yml` with its exact browser origin in
`CANARY_CORS_ORIGINS`. Leave the optional local-node URL/token empty to start
with no nodes. Create the dashboard owner and sign in; no node needs to be
answering.

Deploy `deploy/portainer-node.yml` on each monitoring host with a unique stable
node ID and its own retained data/identity volumes. Make port 3100 reachable
from the **dashboard container** over the intended private interface, VPN or
HTTPS endpoint. Private Docker names do not resolve across independent Docker
hosts or networks automatically.

In **Nodes → Add node**, enter a label, the server-reachable node origin and an
admin enrollment credential. Origins contain only HTTP(S), host and optional
port: no credentials, path, query or fragment. Verification checks the actual
node ID and changes no node account. Confirm Add only after checking that ID.

The dashboard then creates its own admin/editor/viewer role credentials on the
node and keeps them encrypted on its server. It never sends them back to the
browser. Interrupted enrollment or revocation stays visible and can be retried.
An unavailable node does not prevent dashboard login or access to other nodes.

Use HTTPS for remote connections, or HTTP only within a trusted encrypted
private network. Certificates are verified; redirects and arbitrary browser
proxy URLs are refused. The dashboard container itself must have the route and
DNS resolution needed for each private origin.

## NetBird reverse proxy

Use one root target with the full path preserved:

```text
https://canary.example.com/ -> http://<dashboard-host-private-IP>:18347
```

In NetBird's service target, select the peer hosting the dashboard, set Location
to `/`, enable **Preserve Full Path**, and keep **Use service authentication**.
Select the intended SSO/service access policy. NetBird documents that path
prefixes are normally stripped unless preservation is enabled; see
[path routing](https://docs.netbird.io/manage/reverse-proxy#path-based-routing).

After updating to the account-server images, remove an earlier separate `/api/`
target to port 3100: that would bypass the dashboard's account service. Both UI
and API now go through port 18347. Keep the entire dashboard protected. Set
`CANARY_CORS_ORIGINS` to the exact external URL origin, without a trailing slash,
and **redeploy** the dashboard after changing it. A restart alone retains the
old container environment and port mappings.

Use SSO/session authentication without consuming Canary's `Authorization`
header. NetBird's header authentication strips the header that matched before
forwarding, which conflicts with Canary's own bearer header if both use it.
See [NetBird authentication](https://docs.netbird.io/manage/reverse-proxy/authentication).

The dashboard sends the proxy session cookie only to its own origin. Its server
validates the separate Canary account and contacts private nodes with role
credentials, without the proxy cookie. If the proxy session expires, reload
and authenticate to the proxy again. Canary sign-out does not sign out of the
proxy. Identity headers alone do not grant a Canary role.

## Tailscale Serve

When Tailscale runs directly on the dashboard Docker host, keep the dashboard's
published bind address at `127.0.0.1` and test:

```sh
tailscale serve 18347
```

Use the HTTPS URL printed by Serve as `CANARY_CORS_ORIGINS`, then redeploy the
dashboard. The normal command runs in the foreground. Consult your installed
client's `tailscale serve --help` for persistent/background operation.

Serve shares the service within the tailnet and honors its access rules;
Funnel is the separate public-internet feature. See
[Tailscale Serve](https://tailscale.com/docs/features/tailscale-serve).
Canary still requires its own dashboard account and does not treat Tailscale
identity headers as a Canary login.

If Tailscale or the proxy runs in another container, that container's loopback
is not the Docker host. Give it an explicit route to the published dashboard
port. Likewise, enrollment needs a route from the dashboard container to each
node; having Tailscale only on the browser device is insufficient.

## Push heartbeats and public links

The Push monitor form generates commands for the selected registered node,
using `/api/push?registration=<id>` and the monitor's own `Authorization: Push`
capability. The dashboard forwards that capability without a dashboard login,
role credential or proxy cookie. The sending machine still has to reach the
dashboard and satisfy any front proxy policy. A dedicated machine-access
header can be separate from Canary's Authorization header, or the sender can
use the node's private API directly without the `registration` selector.
Do not exempt all of `/api/` from the proxy to enable heartbeats.

Published Canary status pages and badges also remain behind any front proxy
policy. External badge fetchers cannot use a private proxy login. Publishing
a Canary projection does not make the protected origin public.

## Other proxies and troubleshooting

Use the same single-origin pattern with Traefik, Caddy, Nginx Proxy Manager or
a cookie-gated proxy. Preserve paths, query strings, request bodies and Canary's
Authorization header. Keep TLS verification enabled on HTTPS node connections.

- **UI loads, sign-in status fails:** verify that `/api/` reaches the dashboard
  server on 18347, not the monitoring node on 3100.
- **Origin is not allowed:** correct the dashboard's exact allowed origin and
  redeploy it. Node CORS allowances apply separately to older direct/static
  browser access; server-to-node requests send no browser Origin.
- **Server cannot verify a node:** test DNS, routing, certificate trust and the
  node's credential from the dashboard container's network perspective.
- **Different node at this address:** correct the registered address/identity;
  do not disable the identity check.
- **Local node settings corrected:** redeploy after correcting the token or an
  unproved address. Disabling or moving a proved local destination exposes
  Remove; keep the old endpoint reachable until its role credentials are
  revoked. Do not delete the dashboard volumes.
- **Enrollment/removal unfinished:** inspect its fixed error and retry. A lost
  response does not prove that remote credentials were never created or revoked.
- **Proxy session ended:** reload to the proxy sign-in page, then sign into
  Canary again. API calls deliberately refuse login redirects.
- **Public badge/status link needs proxy sign-in:** protecting the origin also
  protects those links. External image fetchers cannot authenticate to that
  private site; a public Canary projection does not override the proxy policy.

These provider instructions describe configuration. Synthetic cookie-proxy
checks do not establish interoperability with every NetBird or Tailscale
version, account policy or network layout.
