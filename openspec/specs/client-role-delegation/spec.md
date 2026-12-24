## Purpose

What a client role made by `mkClientTooling` hands to each downstream Home Manager program: Claude Code, agent-skills, agent-deck, OpenClaw, and the client's own command. It defines how each enable flag of a client maps to options of those programs. In the scenarios, `bookmarks` is a service, and `personal` and `work` are clients of it. The UXC target has its own specs.

## Requirements

### Requirement: Keys of a client's entries
Every entry that a client adds to a downstream program SHALL be keyed by the client's `name` option, which defaults to the client's attribute name. An MCP entry SHALL be keyed `<name>`. A skill entry SHALL be keyed `<service>-<name>` when the service has one skill, and `<service>-<name>-<skill>` when it has more than one.

#### Scenario: Service with one skill
- **WHEN** service `bookmarks` has one skill and client `work` sets `name = "bookmarks-work"`
- **THEN** its skill entries SHALL be keyed `bookmarks-bookmarks-work`

#### Scenario: Service with several skills
- **WHEN** service `bookmarks` has the skills `search` and `import` and client `personal` keeps its default name
- **THEN** its skill entries SHALL be keyed `bookmarks-personal-search` and `bookmarks-personal-import`

### Requirement: Skill text names the client
The SKILL.md handed to each skill target SHALL have the frontmatter line `name: <service>` replaced with `name: <name>`, and each `<service>-cli` replaced with `<name>`, where `<name>` is the client's `name`.

#### Scenario: Skill of a renamed client
- **WHEN** a skill of service `bookmarks` says `name: bookmarks` and runs `bookmarks-cli list`, and a client has `name = "bookmarks-work"`
- **THEN** the skill delivered for that client SHALL say `name: bookmarks-work` and run `bookmarks-work list`

### Requirement: Delegation of skills to programs.claude-code
When `claude-code.skill.enabled = true` for a client, the generated HM module SHALL set one entry of `programs.claude-code.skills` for each skill to a directory that holds the skill's files with the client's SKILL.md. It SHALL set none when the client also has `agent-skills.enabled = true`, since agent-skills then delivers the skill.

#### Scenario: Skill directory installed
- **WHEN** client `personal` has `claude-code.skill.enabled = true` and `agent-skills.enabled = false`
- **THEN** `programs.claude-code.skills.bookmarks-personal` SHALL be a directory with the substituted SKILL.md and the files beside it

#### Scenario: agent-skills takes over
- **WHEN** client `personal` has both `claude-code.skill.enabled = true` and `agent-skills.enabled = true`
- **THEN** the client SHALL add no entry to `programs.claude-code.skills`

### Requirement: Delegation of MCP servers to programs.claude-code
When `claude-code.mcp.enabled = true`, the generated HM module SHALL set `programs.claude-code.mcpServers.<name>` to the MCP configuration that the service declares. When `claude-code.profiles.<profile>.mcp.enabled = true`, it SHALL set the same configuration at `programs.claude-code.profiles.<profile>.mcpServers.<name>`.

#### Scenario: MCP server in one profile only
- **WHEN** client `work` has `claude-code.profiles.business.mcp.enabled = true` and `claude-code.mcp.enabled = false`
- **THEN** `programs.claude-code.profiles.business.mcpServers.work` SHALL hold the client's MCP configuration
- **AND** `programs.claude-code.mcpServers` SHALL have no entry `work`

### Requirement: Delegation of plugins to programs.claude-code
When a service declares `capabilities.plugins` and a client has `claude-code.plugins.enabled = true`, the generated HM module SHALL enable each declared plugin in `programs.claude-code.enabledPlugins`. When the service also declares `capabilities.mcp` and `claude-code.profiles.<profile>.plugins.enabled = true`, it SHALL enable them in `programs.claude-code.profiles.<profile>.enabledPlugins`.

#### Scenario: Plugin enabled in the default profile
- **WHEN** a service declares `capabilities.plugins = [ "notes@market" ]` and its client keeps `claude-code.plugins.enabled` at its default
- **THEN** `programs.claude-code.enabledPlugins."notes@market"` SHALL be true

### Requirement: Delegation to programs.agent-skills
When `agent-skills.enabled = true`, the generated HM module SHALL enable `programs.agent-skills` and its `claude` target, register the service's skill directory as the `path` of the source `agentplot-<service>`, and add one entry of `skills.explicit` for each skill. Each entry SHALL take its skill from that source and substitute the client's name through `transform`. When the service has a CLI or extra packages, the entry SHALL list the client's CLI wrapper and those packages in `packages`.

#### Scenario: Skill delivered with its command
- **WHEN** service `bookmarks` declares a CLI and client `personal` has `agent-skills.enabled = true`
- **THEN** `programs.agent-skills.sources.agentplot-bookmarks.path` SHALL be the service's skill directory
- **AND** `programs.agent-skills.skills.explicit.bookmarks-personal` SHALL list the client's CLI wrapper in `packages`

#### Scenario: Service without packages
- **WHEN** a service declares neither a CLI nor extra packages and its client has `agent-skills.enabled = true`
- **THEN** the client's entry of `skills.explicit` SHALL set no `packages`

### Requirement: Delegation to programs.agent-deck
When `agent-deck.mcp.enabled = true`, the generated HM module SHALL set `programs.agent-deck.mcps.<name>` to the client's MCP configuration. When `agent-deck.skill.enabled = true`, it SHALL set one entry of `programs.agent-deck.skillSources` for each skill to the directory with the client's SKILL.md.

#### Scenario: Two clients of one service
- **WHEN** clients `personal` and `work` both have `agent-deck.mcp.enabled = true`
- **THEN** `programs.agent-deck.mcps` SHALL hold the entries `personal` and `work`, each with its own client's configuration

#### Scenario: Skill in the pool
- **WHEN** client `personal` has `agent-deck.skill.enabled = true`
- **THEN** `programs.agent-deck.skillSources.bookmarks-personal` SHALL be a directory with the substituted SKILL.md

### Requirement: Delegation to programs.openclaw
When `openclaw.skill.enabled = true`, the generated HM module SHALL add one entry to `programs.openclaw.skills` for each skill, with `mode = "inline"`, the substituted SKILL.md as its `body`, and the `description` of the skill's frontmatter.

#### Scenario: OpenClaw skill added
- **WHEN** client `work` has `openclaw.skill.enabled = true`
- **THEN** `programs.openclaw.skills` SHALL contain an entry with `name = "bookmarks-work"` and `mode = "inline"`

### Requirement: Per-client CLI wrapper script
When `cli.enabled = true`, the generated HM module SHALL add to `home.packages` a wrapper that exports the environment variables of `capabilities.cli.envVars` and runs the service's CLI with the arguments it is given. The wrapper's name SHALL be the client's `name`, unless the service sets `capabilities.cli.wrapperName`. A file-backed secret SHALL reach `envVars` as the path of its file, through `tokenPath` and `secretPaths`, so that a wrapper can read the secret when it runs.

#### Scenario: Two clients on one machine
- **WHEN** clients `personal` and `work` of a service with a CLI both have `cli.enabled = true`
- **THEN** `home.packages` SHALL contain a wrapper `personal` and a wrapper `work`, each with its own client's environment

#### Scenario: Token read when the command runs
- **WHEN** a service sets `envVars = client: { TOKEN = "$(cat ${client.tokenPath})"; }` and a user runs the client's wrapper
- **THEN** the wrapper SHALL read the token from the file at that path in that run
- **AND** the wrapper's text SHALL hold the path and not the token

### Requirement: Flags exist only for what a service declares
A client SHALL have the skill flags only when its service has a skill, the MCP flags only when it declares `capabilities.mcp`, the default-profile plugin flag only when it declares `capabilities.plugins`, and the CLI flag only when it declares `capabilities.cli`. `claude-code.skill.enabled`, `claude-code.plugins.enabled` and `cli.enabled` SHALL default to true, and every other flag of these targets to false.

#### Scenario: MCP flag on a service without an MCP server
- **WHEN** a service declares no `capabilities.mcp` and a client of it sets `claude-code.mcp.enabled = true`
- **THEN** evaluation SHALL fail, since the option does not exist

#### Scenario: Client with no flag set
- **WHEN** a service declares a skill, a CLI and an MCP server, and a client sets no flag
- **THEN** the client SHALL get the Claude Code skill and the CLI wrapper, and no MCP entry

### Requirement: Enable flags are independent
Enabling one target SHALL NOT enable another. The one flag that changes another's effect is `agent-skills.enabled`, which takes over the delivery of the Claude Code skill.

#### Scenario: CLI only
- **WHEN** a client has `cli.enabled = true` and every other flag false
- **THEN** the client SHALL add its wrapper to `home.packages` and configure no downstream program

#### Scenario: MCP without skill
- **WHEN** a client has `claude-code.mcp.enabled = true` and `claude-code.skill.enabled = false`
- **THEN** `programs.claude-code.mcpServers` SHALL have the client's entry and `programs.claude-code.skills` SHALL have none of the client's
