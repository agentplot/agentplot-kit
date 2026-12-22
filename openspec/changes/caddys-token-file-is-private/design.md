# Design

## Context

See proposal.md for the motivation. `caddy-env` is a oneshot that runs as root before `caddy.service` and writes the file with a shell redirect. Two facts shape the approach:

- systemd reads `EnvironmentFile` as root, before it switches to the service's user. The Caddy user never opens the file.
- `/run` lasts until a reboot, and a redirect into an existing file keeps that file's mode. A machine that switches to this version without rebooting still has the old, readable file.

## Goals / Non-Goals

**Goals:**
- No interval in which another user can read the token's copy, on a fresh boot or on a switch from the earlier version.

**Non-Goals:**
- Changing the clan var, its generator, the file's path or how Caddy gets the token.
- Adding a check, test or script to the repository.
- Rotating tokens that were exposed on machines already deployed.

## Decisions

**Set `UMask = "0077"` on `caddy-env`.** The mask applies when the file is created, so it is never wider than `0600`. A `chmod` after the write leaves an interval in which the file is readable.

**Remove the file before writing it.** The script runs `rm -f /run/caddy-cloudflare.env` ahead of the `printf`. The mask alone does nothing for a file that already exists, and a `chmod` before the write would not stop a process that already holds the old file open from reading the new token. A new file closes both. Only root can write in `/run`, so nobody else can put a file there between the two steps.

**Leave the file owned by root, with no access for the Caddy user.** systemd is the only reader, and Caddy has the token in its environment. Giving the `caddy` user or group access would widen the file for nothing.

**Keep the path.** A private `RuntimeDirectory` would also hide the file, but it moves the path that the spec names and gains nothing over a `0600` file.

**Verify with a one-off command.** The task carries a command that evaluates the module, takes the service's own mask and script, and runs that script over a readable file in a temporary folder. It needs no NixOS machine and leaves nothing in the repository.

## Risks / Trade-offs

- [Between the removal and the write the file is absent] → `caddy.service` is ordered after `caddy-env`, and a running Caddy does not read the file again.
- [The one-off command does not run systemd] → It covers the mask and script that the module sets; applying `UMask` to a service and reading `EnvironmentFile` as root are systemd's documented behaviour.
- [A token already exposed stays valid] → This change does not rotate it; an operator can, through the clan var.

## Migration Plan

Deploying the module restarts `caddy-env`, and Caddy with it, which replaces the old file. Reverting the commit rolls it back.
