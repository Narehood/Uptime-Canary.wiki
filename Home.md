# Uptime-Canary

Start with **[Setup and first test](Setup-and-Testing)** to run a node and its
dashboard, sign in, create a monitor, and check outage/recovery notifications.

The guide covers Windows/Linux source setup, Docker Compose, Portainer, adding
HA peers, persistence and common connection problems. Its starting point is
development checkpoint `187afae` (protocol 18), not a tagged production release.
The Portainer bundle pulls its node and dashboard images from GitHub Container
Registry; building images manually is not required.

Further documentation:

- [Repository and quickstart](https://github.com/Narehood/Uptime-Canary#quickstart)
- [Portainer stacks](https://github.com/Narehood/Uptime-Canary/blob/main/docs/portainer.md)
- [Backups and restore](https://github.com/Narehood/Uptime-Canary/blob/main/docs/backups.md)
- [Authentication](https://github.com/Narehood/Uptime-Canary/blob/main/docs/authentication.md)
- [Notification channels](https://github.com/Narehood/Uptime-Canary/blob/main/docs/notifications.md)
- [Protocol 18 acceptance](https://github.com/Narehood/Uptime-Canary/pull/8)
- [Published container images](https://github.com/Narehood/Uptime-Canary/packages)
