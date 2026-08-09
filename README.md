# SkyOS Releases

This is the official public release channel for SkyOS, a base-management system for
ComputerCraft/CC:Tweaked.

This repository contains released, versioned distribution artifacts. It does not
contain SkyOS development history, development branches, tests, or internal project
documentation. Development occurs in a separate private repository. The self-contained
installer includes the released runtime source needed by each supported SkyOS role.

## Installation and updates

For a normal installation, download the required release's
`skybase_installer.lua`, copy it to a CC:Tweaked computer, and run:

```text
skybase_installer.lua
```

The guided installer handles role and identity setup. After installation, run `/help`
for role-aware operator guidance.

Online update checks use this official public channel and occur only when requested by
an operator. Manual and fully offline installer updates remain supported. Releases are
versioned; `latest.json` points only to an already-published complete release.

## Security boundary

A SkyOS deployment ID provides routing isolation, not authentication or authorization.
Privileged remote control remains disabled until authenticated messaging, replay
protection, and controller-side authorization are implemented.

This repository is distribution-only. Do not commit credentials, deployment secrets,
private-repository tokens, GitHub access tokens, player credentials, or trusted-node
credentials here. Feature development and development branches do not belong here.
