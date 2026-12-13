# Slack MCP `ytt` Template

Generates `catalog.eatlogic.ai/v1alpha` resources (`credentials` and `mcp` with default exported Slack tools) using [Carvel `ytt`](https://carvel.dev/ytt/).

## Files

- `schema.yaml` — `#@data/values-schema` defining all configuration fields, types, and defaults.
- `template.yaml` — `ytt` template that renders the `credentials` and `mcp` resources.
- `values.yaml` — Concrete `#@data/values` overlay for this repository's Slack MCP configuration.
- `values-example.yaml` — Documented `#@data/values` example with all optional settings commented out.

---

## 1. Install `ytt`

### macOS (Homebrew)

```sh
brew tap carvel-dev/carvel
brew install ytt
```

### macOS / Linux (Official Install Script)

```sh
curl -L https://carvel.dev/install.sh | bash
```

### From Source (Go)

```sh
go install carvel.dev/ytt/cmd/ytt@latest
```

### Verify Installation

```sh
ytt version
```

---

## 2. Test & Render with `ytt` CLI

Run these commands from the repository root.

### Render with Defaults Only (Minimalistic Config)

Uses only the defaults in `schema.yaml` (`name: my-slack-mcp`, `scope: default`, `endpoint: https://mcp.slack.com`, all 3 built-in tools enabled):

```sh
ytt -f ./.eatlogic/hosted/schema.yaml -f ./.eatlogic/hosted/template.yaml
```

### Render with `test/values.yaml`

Uses `./test/values.yaml` overlay (`name: eatlogic-slack`):

```sh
ytt -f ./.eatlogic/hosted/schema.yaml -f ./.eatlogic/hosted/template.yaml -f ./test/values.yaml
```

### Test Inline Overrides (`-v` / `--data-value-yaml`)

Override individual values directly from the CLI without creating a values file (`-v` sets strings; `--data-value-yaml` sets typed YAML values like booleans):

```sh
# Override MCP name and secret reference
ytt -f ./.eatlogic/hosted/schema.yaml -f ./.eatlogic/hosted/template.yaml \
  -v name=team-slack-mcp \
  -v credentials.secretFile=vault:team_slack_token

# Override exported tools (read-only Slack MCP)
ytt -f ./.eatlogic/hosted/schema.yaml -f ./.eatlogic/hosted/template.yaml \
  --data-value-yaml 'tools=["slack_read_channel", "slack_search_channels"]'

# Reference an existing credential without rendering kind: credentials
ytt -f ./.eatlogic/hosted/schema.yaml -f ./.eatlogic/hosted/template.yaml \
  --data-value-yaml credentials.enabled=false \
  -v credentials.name=shared-slack-creds
```

### Render with Your Own Values File

```sh
cp ./.eatlogic/hosted/values-example.yaml ./my-slack-values.yaml
# Edit ./my-slack-values.yaml as needed
ytt -f ./.eatlogic/hosted/schema.yaml -f ./.eatlogic/hosted/template.yaml -f ./my-slack-values.yaml
```

### Inspect Resolved Data Values

Verify how defaults and overrides merge before inspecting the full manifest:

```sh
ytt -f ./.eatlogic/hosted/schema.yaml -f ./.eatlogic/hosted/template.yaml -f ./test/values.yaml --data-values-inspect
```

### Write Rendered Output to a File

```sh
ytt -f ./.eatlogic/hosted/schema.yaml -f ./.eatlogic/hosted/template.yaml -f ./test/values.yaml > ./test/final-render.yml
```
