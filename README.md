# NaviPartner BC Tools - Claude Code Plugin Marketplace

A Claude Code plugin marketplace for Business Central AL development at NaviPartner.

## Installation

Add this marketplace to Claude Code:

```bash
claude /plugin add-marketplace https://github.com/navipartner/claude_plugin_marketplace
```

Then install the plugins you need:

```bash
# AL ID Manager
claude plugin install al-id-manager@navipartner-bc-tools

# BC Dev CLI (universal - works on all platforms)
claude plugin install bcdev-cli@navipartner-bc-tools

# BC Dev Container (provision Crane environments)
claude plugin install bc-devcontainer@navipartner-bc-tools
```

## Plugins

### AL ID Manager

Allows the LLM to grab next AL object ID or next AL table/tableextension/enum/enumextension field/value ID from the NaviPartner AL ID Manager service.

**Use when:** Creating new AL objects, adding fields to tables/tableextensions, or adding values to enums/enumextensions.

**Skill:** `al-id-manager:get-next-id`

#### Configuration

Create a config file at:
- macOS/Linux: `~/.al-id-manager/config.json`
- Windows: `%USERPROFILE%\.al-id-manager\config.json`

```json
{
  "apiKey": "your-api-key-here",
  "baseUrl": "https://al-id-manager.npretail.io"
}
```

#### Docker sandboxes (sbx)

Store the key as an sbx secret instead of a config file. Sandboxes then get `AL_ID_MANAGER_API_KEY` with a placeholder, and the sandbox proxy swaps in the real key on requests to the service. Sandboxes already running need a restart to get the variable.

```bash
printf '%s' "$API_KEY" | sbx secret set-custom --host al-id-manager.npretail.io --env AL_ID_MANAGER_API_KEY --value-stdin
```

### BC Dev CLI

Allows the LLM to download symbols, compile, publish apps and run tests against Business Central environments.

**Use when:** Working with BC development workflows - downloading dependencies, compiling, deploying, or testing.

**Supported platforms:** macOS (arm64, x64), Linux (x64, arm64), Windows (x64)

The CLI binary is automatically downloaded and cached on first use. No manual setup required.

**Skill:** `bcdev-cli:bcdev`

#### Version Override

To use a specific CLI version:

```bash
# macOS/Linux
export BCDEV_CLI_VERSION=0.8

# Windows
set BCDEV_CLI_VERSION=0.8
```

### BC Dev Container

Provisions Business Central development containers via the NaviPartner Crane API so the LLM can develop and test against a real environment. Creates a new container, reuses or restarts an existing one for the current git worktree, and stops it when done. Pair it with the BC Dev CLI plugin to compile, publish, and test once the container is ready.

**Use when:** You need a BC environment to validate development against and don't already have one running - spinning up, restarting, or tearing down a Crane dev container.

**Skill:** `bc-devcontainer:provision-bc-container`

#### Configuration

The skill authenticates to Crane with an API key read from the `np_crane_api_key` environment variable:

```bash
# macOS/Linux
export np_crane_api_key="your-crane-api-key"

# Windows
set np_crane_api_key=your-crane-api-key
```

Ask your NaviPartner administrator if you don't have a key. The skill stops and prompts you to configure this variable if it is missing.

Container credentials (URL, username, password, id) are written to the repository root `.env` (gitignored) so parallel git worktrees stay isolated against different environments.

## Development

### Validating plugins

```bash
# Validate a single plugin
claude plugin validate ./al-id-manager
claude plugin validate ./bcdev-cli
claude plugin validate ./bc-devcontainer

# Validate all plugins
for plugin in al-id-manager bcdev-cli bc-devcontainer; do
  claude plugin validate ./$plugin
done
```

### Testing locally

```bash
claude --plugin-dir ./al-id-manager
claude --plugin-dir ./bcdev-cli
claude --plugin-dir ./bc-devcontainer
```

### Updating BC Dev CLI version

When a new BC Dev CLI version is released:

1. Download all platform binaries and compute SHA256 checksums
2. Add entries to `bcdev-cli/checksums.txt`
3. Update `DEFAULT_VERSION` in both wrapper scripts (`bin/bcdev-ensure` and `bin/bcdev-ensure.cmd`)
4. Bump version in `bcdev-cli/.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`
5. Commit and push
