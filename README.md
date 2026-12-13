# slack-mcp

A Slack MCP deployment script for various vendors of Agentic ControlPlane.

## Hosted `ytt` Template (`.eatlogic/hosted/`)

This repository includes a [Carvel `ytt`](https://carvel.dev/ytt/) template under `.eatlogic/hosted/` that generates `catalog.eatlogic.ai/v1alpha` manifests for deploying Slack MCP:

- **`schema.yaml`** (`#@data/values-schema`) — Defines every supported configuration key, its type, and its default value.
- **`template.yaml`** — Renders two Kubernetes-style resources from those values:
  1. `kind: credentials` (optional) — Holds the Vault secret reference (`secretFile`), auth headers (defaulting to `Authorization: Bearer <user_token>`), and resource labels.
  2. `kind: mcp` — Configures the external MCP server (`runtime.mode: external`), its DNS address/endpoint (`endpoint` / `lama.endpoint`), the linked `credential`, and `exportedTools` prefixed as `<name>__<tool>`.
- **`values.yaml`** — Concrete `#@data/values` overlay for this repository (`eatlogic-slack`).
- **`values-example.yaml`** — Annotated reference with all optional fields commented out.

> For `ytt` installation and full CLI usage, see [`.eatlogic/hosted/README.md`](.eatlogic/hosted/README.md).

---

## How to Compose `values.yaml`

Every `values.yaml` file must begin with the `ytt` header:

```yaml
#@data/values
---
```

Because `schema.yaml` provides sensible defaults, you only need to specify the fields you want to override.

### Step 1: Set the Service Name & Secret

At minimum, give your Slack MCP service a name and point `credentials.secretFile` to your Vault secret:

```yaml
#@data/values
---
name: my-slack-mcp
credentials:
  secretFile: vault:my_slack_secret
```

- `name` — Used for the `mcp` resource, the default `credentials` name, and the tool name prefix (`my-slack-mcp__slack_read_channel`, etc.).
- `scope` *(optional, default: `default`)* — Catalog scope applied to both `credentials` and `mcp`.
- `endpoint` *(optional, default: `https://mcp.slack.com`)* — Slack MCP URL used for `mcp.addresses` and `labels["lama.endpoint"]`.

### Step 2: Configure Credentials

If you need custom auth headers, labels, or want to reuse an existing `credentials` object, add a `credentials` block:

```yaml
credentials:
  enabled: true               # Set to false to skip rendering kind: credentials
  name: my-slack-creds        # Optional; defaults to top-level `name`
  scope: default              # Optional; defaults to top-level `scope`
  secretFile: vault:my_slack_secret
  headers:
  - header: Authorization
    prefix: "Bearer "
    secret_key: user_token
  labels:
    parentServiceID: default
```

> **Tip:** To reference a pre-existing credential without creating a new one, set `credentials.enabled: false` and `credentials.name: <existing-cred-name>`.

### Step 3: Customize the MCP Service *(Optional)*

Override `mcp` only if you need a separate scope, extra labels, or custom addresses:

```yaml
mcp:
  scope: ""                   # Optional; defaults to top-level `scope`
  runtimeMode: external       # Default: external
  labels:
    team: platform
  addresses:                  # Leave empty ([]) to auto-generate from `endpoint`
  - type: dns
    value: https://mcp.slack.com
```

### Step 4: Choose Exported Tools *(Optional)*

By default, all three built-in Slack tools are exported. To restrict or customize them, list only the tool names you want under `tools`:

```yaml
tools:
- slack_read_channel
- slack_search_channels
# Omit slack_send_message for read-only access
```

Set `tools: []` to export no tools.

### Step 5: Preview & Render

Verify how your values merge with `schema.yaml` and render the final manifest:

```sh
# Inspect merged values
ytt -f ./.eatlogic/hosted/schema.yaml -f ./.eatlogic/hosted/template.yaml -f ./test/values.yaml --data-values-inspect

# Render the final YAML
ytt -f ./.eatlogic/hosted/schema.yaml -f ./.eatlogic/hosted/template.yaml -f ./test/values.yaml > ./test/final-render.yml
```
