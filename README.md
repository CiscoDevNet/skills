# Cisco Agent Skills

Reusable [Agent Skills](https://agentskills.io) for Cisco products, Splunk
platforms, AppDynamics, Observability, and adjacent operational workflows.
Each skill is a self-contained folder with a `SKILL.md` file that compatible
coding agents load only when a request matches its description.

The migrated catalog adds skills in the following namespaces:

- `sccfm/` - Cisco Security Cloud Control Firewall Manager skills
- `cisco-ios-patterns/` - Cisco IOS and IOS XE skills
- `splunk-platform/` — Splunk Platform, Cloud Platform, Enterprise, collectors,
  applications, Cisco integrations, and data-source add-ons (87).
- `splunk-observability-cloud/` — Splunk Observability Cloud, Galileo, Lemonade,
  and telemetry integrations (36).
- `splunk-enterprise-security/` — Enterprise Security, security portfolio, and
  WideField workflows (18).
- `appdynamics/` — AppDynamics administration, agents, monitoring, and
  integrations (20).
- `thousandeyes/` — ThousandEyes and cross-product integrations (3).
- `splunk-itsi/` — ITSI lifecycle and configuration (2).
- `isovalent/` — Isovalent platform installation (1).

The existing Cisco namespaces remain available alongside the migrated catalog.
The migration manifest and source attribution are recorded in
[`MIGRATION_MANIFEST.json`](MIGRATION_MANIFEST.json) and [`SOURCES.md`](SOURCES.md).

You can check the skills installation and usage process in this video: [https://youtu.be/cvwnvjARp7w](https://youtu.be/cvwnvjARp7w)

## Installation

The remote for this project is
[`CiscoDevNet/skills`](https://github.com/CiscoDevNet/skills). The `npx` and
marketplace options require that repository to be published and accessible.

### Option 1: `npx skills`

Use the community installer with any Agent Skills-compatible client:

```bash
# Preview discovered skills
npx skills add CiscoDevNet/skills --list

# Install one skill
npx skills add CiscoDevNet/skills --skill cisco-ios-patterns

# Install all skills
npx skills add CiscoDevNet/skills --all
```

The installer puts each skill in the directory that your client reads. To
choose the client, add `-a`, for example `-a claude-code`. Skills install into
the current project by default. Add `-g` to make them available in every
project.

### Option 2: Claude Code Marketplace

```text
/plugin marketplace add CiscoDevNet/skills
/plugin install ios@cisco-skills
/plugin install sccfm@cisco-skills
/plugin install splunk-platform@cisco-skills
/plugin install splunk-observability-cloud@cisco-skills
/plugin install appdynamics@cisco-skills
```

Other product plugins can be installed with
`/plugin install <product>@cisco-skills` after that product contains a reviewed
skill.

### Option 3: Clone and copy manually

```bash
git clone https://github.com/CiscoDevNet/skills.git cisco-agent-skills

# Copy one product catalog into a project-level skills directory
cp -R cisco-agent-skills/skills/ios/* .agents/skills/

# Or copy one skill
cp -R cisco-agent-skills/skills/sccfm/sccfm-cli .agents/skills/
```

Use the directory that your client reads. The table in the next section lists
the common ones.

### Where each client reads skills

| Client | Project directory | Personal directory |
| --- | --- | --- |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| GitHub Copilot (VS Code) | `.github/skills/` | `~/.copilot/skills/` |
| Cursor | `.cursor/skills/` | `~/.cursor/skills/` |
| Codex and clients that use the cross-agent layout | `.agents/skills/` | `~/.agents/skills/` |

A project directory applies to one repository. A personal directory applies to
all of your projects. Check your client's documentation if it is not in the
table.

## Use a skill

Installing a skill does not run it. Your agent loads a skill when your request
matches the skill's `description`, so describe the task and the product.

- **Let the agent match it.** Write a request that names the task and the
  product, for example: "Review this Cisco IOS XE configuration for common
  mistakes." If the request matches a skill's description, the agent loads that
  skill.
- **Name the skill.** To make sure that the agent uses a skill, say so in the
  request, for example: "Use the `cisco-ios-patterns` skill to review this
  configuration."
- **Call it from the menu.** In Claude Code, type `/` followed by the skill
  name. Skills from a plugin use the form `/plugin-name:skill-name`. In VS Code
  chat, type `/` and select the skill from the list.

## Check that a skill is installed

- **`npx skills`:** run `npx skills list` to list installed skills. To remove a
  skill, run `npx skills remove <skill>`.
- **Claude Code:** type `/skills` to see the available skills, or ask "What
  skills are available?". Type `/plugin` to manage marketplace plugins.
- **VS Code:** type `/` in chat. Installed skills appear in the list.
- **Any client:** check that `<skills directory>/<skill>/SKILL.md` exists in the
  directory from the table above.

If a skill is installed but the agent does not use it, name the skill in your
request, and compare your wording with the skill's `description`.

## Choose a skill

The `--list` output shows each skill's name and description. To choose:

1. **Start from the product.** Use the namespaces at the top of this file, such
   as `sccfm/` for Security Cloud Control Firewall Manager or `appdynamics/` for
   AppDynamics.
2. **Read the description.** It says what the skill does and when the agent
   should use it. Pick the skill whose description matches your task.
3. **Open `SKILL.md` before you install.** Skills can include scripts and
   commands. Read them, and scan them with
   [Skill Scanner](https://github.com/cisco-ai-defense/skill-scanner) if you
   want an automated check.
4. **Install only what you need.** Prefer `--skill <name>` over `--all`. Every
   installed skill adds its description to the agent's context, so a long list
   leaves less room for your task and can make skill selection less precise.

## Repository layout

```text
.
├── .agents/plugins/marketplace.json    # cross-agent marketplace catalog
├── .claude-plugin/marketplace.json     # Claude Code marketplace catalog
├── plugins/<product>/                  # installable product plugin packages
│   ├── .claude-plugin/plugin.json
│   └── skills/<skill>/SKILL.md
├── skills/<product>/<skill>/SKILL.md   # portable canonical catalog
├── spec/authoring-guide.md
├── template/skill-template/SKILL.md
└── scripts/validate_skills.py
```

The `skills/` tree is optimized for open-standard discovery and manual
installation. The `plugins/` tree packages the same reviewed content for
marketplace clients. Run the repository validation before opening a pull
request to ensure mirrored copies have not drifted.

## Authoring and security

Read [the authoring guide](spec/authoring-guide.md) before adding a skill.
Examples must use placeholders instead of real credentials, default to
read-only discovery, and require explicit review before potentially disruptive
changes.

This repository follows the open
[Agent Skills specification](https://github.com/agentskills/agentskills).
Security guidance should also be checked against
[CoSAI Project CodeGuard](https://github.com/cosai-oasis/project-codeguard).
CodeGuard is linked as an upstream reference; vendoring or running its MCP
server is optional and is not required to use these skills.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md), and
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). Imported material and source commits
are recorded in [SOURCES.md](SOURCES.md).

## License

Licensed under Apache 2.0. See [Apache License 2.0. LICENSE](LICENSE). Third-party source attribution is
recorded in [SOURCES.md](SOURCES.md).
