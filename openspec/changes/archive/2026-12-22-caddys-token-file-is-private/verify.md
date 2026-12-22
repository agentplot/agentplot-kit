# Verification

**Outcome: the change holds and is ready to archive.** Verified at `b6a9b49` on `change/caddys-token-file-is-private`, against `bolt/caddy-keeps-its-token-file-private` at `c538f1a`.

## Checks

| Check | Outcome |
|---|---|
| `sluice exec bolt/caddy-keeps-its-token-file-private` | Passed: 1 task, `nix flake check` |
| `openspec instructions apply --change caddys-token-file-is-private --json` | `all_done`, 1 of 1 tasks complete |
| `openspec validate caddys-token-file-is-private --strict` | Valid |

`nix flake check` ran on aarch64-darwin. It checks `nixosModules.caddy-cloudflare` as a module, but no check in it covers the environment file's mode.

## Task 1.1

`modules/caddy-cloudflare.nix` sets `UMask = "0077"` on `caddy-env`, runs `rm -f /run/caddy-cloudflare.env` before the `printf`, and gives the reason for both in the comment above the service. The clan var, the path and `EnvironmentFile` are unchanged, and no check or script was added.

The service's mask and script were evaluated from the module and run as the task's command does, over files in a temporary folder with a sample token. The run was made once with no file there, and once over a file at mode `0644` that a reader held open. The task's closing assertions exited 0 with a last line that starts `-rw-------`.

## Requirement: Environment file is private from its creation

| Scenario | Outcome | Evidence |
|---|---|---|
| Copy is created private | Met | With no file there, the script created it at `0600`. The mask applies at creation and nothing widens the mode after. The unit sets no `User`, so it runs as root, which owns the file. |
| Readable copy from an earlier version is replaced | Met | Over a `0644` file, the script left a new file (a different inode) at `0600`. The reader that held the old file open read nothing from it. |
| Caddy still receives the token | Met | `caddy.service` runs as `caddy` and loads `/run/caddy-cloudflare.env`. `caddy-env` is ordered before it and required by it, and the file holds `CLOUDFLARE_API_TOKEN` with the value at the clan var's path. |

## Limits

The script ran on macOS as an ordinary user, not under systemd on a NixOS machine. Root ownership, the application of `UMask` to the unit, and the reading of `EnvironmentFile` before the switch to the `caddy` user rest on the evaluated unit and systemd's documented behaviour, as design.md accepts.
