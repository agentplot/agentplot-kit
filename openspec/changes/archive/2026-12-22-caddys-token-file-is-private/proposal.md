# Proposal

## Why

`caddy-env` copies Caddy's Cloudflare API token to `/run/caddy-cloudflare.env` without setting permissions, so the copy is created with systemd's default mask and every local user can read it. That token can edit DNS for the zones it covers.

## What Changes

- The copy of the token made for Caddy at startup is readable by root alone, from the moment the copy exists. systemd reads it as root and hands the token to the Caddy process in its environment.
- A readable copy left by an earlier version of the module is replaced, not written into, so a machine that takes this change without a reboot is protected too.
- The token still comes from its clan var, and Caddy still loads it from the same path.
- No check or script is added to the repository.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `caddy-cloudflare-kit`: adds a requirement that the environment file holding the token is private from its creation.

## Impact

- `modules/caddy-cloudflare.nix`: the `caddy-env` service.
- Machines that import `nixosModules.caddy-cloudflare`: `caddy-env` changes, so Caddy restarts once when they deploy it. No option or path changes.
