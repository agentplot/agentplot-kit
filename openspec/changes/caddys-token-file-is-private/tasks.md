# Tasks

## 1. Private environment file

- [x] 1.1 In `modules/caddy-cloudflare.nix`, set `UMask = "0077"` in `caddy-env`'s `serviceConfig`, and make its script run `rm -f /run/caddy-cloudflare.env` before the `printf` that writes the file. Say in the comment above the service why both are there: the mask makes the file private from its creation, and the removal keeps the token out of a readable file left by an earlier version. Leave the clan var, the path and `EnvironmentFile` as they are. Verify with the command below, run in bash from the repository root: it runs the service's own script under its own mask over a file that starts at mode `0644`, and is done when it exits 0 with a last line that starts `-rw-------`. Add the command to no file.

  ```bash
  d=$(mktemp -d) && nix eval --json --impure --expr 'let l = (builtins.getFlake "git+file://${toString ./.}").inputs.nixpkgs.lib; s = (l.nixosSystem { system = "x86_64-linux"; modules = [ ./modules/caddy-cloudflare.nix { options.clan = l.mkOption { type = l.types.anything; }; config = { system.stateVersion = "26.05"; services.caddy.enable = true; clan.core.vars.generators.cloudflare-dns-token.files.api-token.path = "@token@"; }; } ]; }).config.systemd.services; in { umask = s.caddy-env.serviceConfig.UMask or "0022"; script = s.caddy-env.script; env = l.toList s.caddy.serviceConfig.EnvironmentFile; }' > "$d/unit.json" && echo sample > "$d/token" && touch "$d/env" && chmod 644 "$d/env" && (umask "$(jq -r .umask "$d/unit.json")" && jq -r .script "$d/unit.json" | sed "s|/run/caddy-cloudflare.env|$d/env|g; s|@token@|$d/token|g" | bash -eu) && jq -e '.env | index("/run/caddy-cloudflare.env") != null' "$d/unit.json" && grep -qx 'CLOUDFLARE_API_TOKEN=sample' "$d/env" && ls -l "$d/env" | grep '^-rw-------'
  ```
