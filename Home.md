# Uptime-Canary

Start with **[Setup and first test](Setup-and-Testing)** for Docker Compose,
Portainer, token generation, owner-account setup and an outage/recovery test.
For NetBird, Tailscale, Traefik or another proxy, read
**[VPN and reverse-proxy setup](VPN-and-Reverse-Proxy-Setup)**.

The container dashboard owns its accounts and one shared node list with
administrator, editor and viewer roles. Sign in once, select the automatically
added bundled node or add private nodes, and let the dashboard server reach
them. The browser connects only to the dashboard. Node accounts and HA peering
remain independent.

These guides describe development checkpoint `103f5c4` (protocol 18), merged
from [PR #11](https://github.com/Narehood/Uptime-Canary/pull/11). Container images
are Linux amd64 and pulled from GitHub Container Registry. This is a testing
checkpoint, not a tagged release or complete HA parity sign-off. The optional
Vite source-development mode still connects directly to a node.

Further documentation:

- [Repository and quickstart](https://github.com/Narehood/Uptime-Canary#quickstart)
- [Portainer stacks](https://github.com/Narehood/Uptime-Canary/blob/main/docs/portainer.md)
- [Dashboard account and registry contract](https://github.com/Narehood/Uptime-Canary/blob/main/docs/dashboard-control-plane.md)
- [Backups and restore](https://github.com/Narehood/Uptime-Canary/blob/main/docs/backups.md)
- [Authentication](https://github.com/Narehood/Uptime-Canary/blob/main/docs/authentication.md)
- [Notification channels](https://github.com/Narehood/Uptime-Canary/blob/main/docs/notifications.md)
- [Published container images](https://github.com/Narehood/Uptime-Canary/packages)
