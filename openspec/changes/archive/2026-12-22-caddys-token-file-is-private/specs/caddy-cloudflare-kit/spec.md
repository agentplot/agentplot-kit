# Spec Delta

## ADDED Requirements

### Requirement: Environment file is private from its creation
The copy of the Cloudflare API token at `/run/caddy-cloudflare.env` SHALL be readable only by root and by the process that needs it, from the moment the copy exists. At no point SHALL the token be in a file at that path that another user can read.

#### Scenario: Copy is created private
- **WHEN** `caddy-env.service` writes `/run/caddy-cloudflare.env` and no file is there
- **THEN** the file SHALL be created owned by root with mode `0600`, with no interval in which its mode is wider

#### Scenario: Readable copy from an earlier version is replaced
- **WHEN** `caddy-env.service` runs and `/run/caddy-cloudflare.env` already exists with a mode that lets other users read it
- **THEN** the token SHALL be written to a new file with mode `0600`, and not into the existing file

#### Scenario: Caddy still receives the token
- **WHEN** the Caddy service starts, running as its own unprivileged user
- **THEN** its environment SHALL hold `CLOUDFLARE_API_TOKEN` with the value of the `cloudflare-dns-token` clan var
