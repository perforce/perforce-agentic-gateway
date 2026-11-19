# Configuration reference

PAG reads its configuration from TOML files. This page documents every file, layer, key, and rule.

## Files and layering

PAG merges up to three configuration files, in this order:

| Layer | Path | Purpose |
| --- | --- | --- |
| 1. Global | `$XDG_CONFIG_HOME/pag/config.toml` (`~/.config/pag/config.toml` on Linux/macOS) or `%APPDATA%\pag\config.toml` (Windows) | Your personal defaults across all projects |
| 2. Project | `<project>/.pag/config.toml` | Shared with your team; commit it to version control |
| 3. Local | `<project>/.pag/config.local.toml` | Machine-specific overrides for this checkout; keep out of version control |

Later layers override earlier ones. PAG merges each server alias field by field: a local `[servers.p4]` block overrides only the keys it sets. Unset keys fall through from lower layers.

`<project>` is PAG's working directory — the launch directory, or the value of `--working-directory` (see the [CLI reference](reference.md#command-line)).

PAG watches these files and applies changes live without a restart. You do not need to create them by hand: PAG creates the global config on first run and writes project files as you add servers.

The dashboard's **Config** tab displays the effective merged configuration, but **Save** always writes to `<project>/.pag/config.toml`. Adding `?layer=global` to `/servers/<alias>/config` does not change where Save writes. To change global or local settings, edit that layer's file directly; a more specific layer can still override your change.

Credentials (secrets and OAuth sign-ins) use the same three layers, scoped independently from config files — see [Storage and layers](secrets.md#storage-and-layers).

PAG ignores unknown top-level keys so configs from newer PAG versions still load, but rejects invalid values. Two exceptions apply: PAG rejects the removed `[servers.<alias>.settings]` table outright, and logs warnings for unknown registry-input keys.

## Top level

### `version` (required)

```toml
version = 1
```

The schema version. Must be `1`. Required in every config file.

### `[[registries]]`

Ordered list of registry sources. See [Catalog and registries](using-pag.md#catalog-and-registries).

```toml
[[registries]]
url = "https://registry.example.com/mcp/v1"
type = "mcp-registry"   # optional; this is the default
```

| Key | Type | Notes |
| --- | --- | --- |
| `url` | string | Registry address. `http(s)://` for `mcp-registry`; `file://` with an absolute path for `devcatalog` |
| `type` | string | `"mcp-registry"` (default) or `"devcatalog"` (a local catalog directory) |

### `[runtime]`

```toml
[runtime]
container = "docker"
```

| Key | Type | Notes |
| --- | --- | --- |
| `container` | string | The container runtime command used to run container servers (`image = ...`). When unset, PAG auto-detects: `docker` first, then `podman`, on your PATH. Set it to use a different runtime or an absolute path |

### `[analytics]`

```toml
[analytics]
enabled = false   # opt out; telemetry is on by default
```

| Key | Type | Notes |
| --- | --- | --- |
| `enabled` | bool | Anonymous usage telemetry, **on by default (opt-out)**. Set `false` to turn it off. **Only valid in the global layer** — PAG rejects it in project or local config |

## Servers: `[servers.<alias>]`

Each server is a table keyed by the **alias** you choose.

**Alias rules**:

- Letters, digits, dashes, and underscores only.
- Must not contain a double underscore (`__`).
- Must not be empty.
- PAG reserves `pag` and `ui_builder` for its own use.

A server is one of four kinds, selected by which identity field it sets. The kinds are mutually exclusive:

| Kind | Identity field | May not combine with |
| --- | --- | --- |
| Registry-sourced | `source` | `command`, `image`, `url` |
| Local command | `command` | `url` |
| Container | `image` | `url` |
| Remote HTTP | `url` | `command`, `image` |

`command` + `image` together is valid — a custom entrypoint in a container.

### Common fields

| Key | Type | Applies to | Notes |
| --- | --- | --- | --- |
| `enabled` | bool | all | Whether PAG starts the server |
| `secrets` | string array | all | Names of secrets this server needs. Values live in the secret store — see [Secrets and sign-in](secrets.md) |
| `env` | string table | registry, command, container | Extra environment variables for the server process |

`enabled` defaults to off. PAG starts a server only when you set `enabled = true` explicitly; PAG treats an omitted `enabled` as off. The dashboard and `pag__enable_server` set `enabled = true` for you. A later layer can override either way.

### Registry-sourced servers

```toml
[servers.p4]
source = "com.perforce/p4"
version = "1.2.0"                  # optional version pin
registry = "https://pag-registry.public.prd.shared.perforce.com/v0.1"  # optional disambiguation
enabled = true
```

| Key | Type | Notes |
| --- | --- | --- |
| `source` | string | The server's name in the registry |
| `version` | string | Pin a specific version. Without it, the dashboard shows when updates are available |
| `registry` | string | Which registry to resolve `source` from, when more than one offers it |

#### Inputs: `[servers.<alias>.inputs.<NAME>]`

Registry servers declare **inputs** — named settings (environment variables, arguments, or headers). Configure each by name:

```toml
# Simple input --- provide a value:
[servers.p4.inputs.PROJECT_ROOT]
value = "/src/myapp"

# Templated input --- the registry defines a template with {variables};
# you provide the variable values:
[servers.p4.inputs.SERVER_URL.variables]
host = "p4.example.com"
port = 8080
```

Setting `value` on a templated input is an error — set its `variables` instead. Variable values may be strings, numbers, or booleans, matching the variable's declared format.

#### Remote variables: `[servers.<alias>.remote.variables]`

Some registry servers expose a remote endpoint whose URL contains `{variables}` (for example a region or tenant). Bind them here:

```toml
[servers.cloudtool.remote.variables]
region = "eu-west-1"
```

### Local command servers

```toml
[servers.mytool]
command = "npx"
args = ["-y", "@example/mcp-server"]
env = { LOG_LEVEL = "debug" }
secrets = ["API_KEY"]            # injected as environment variables
enabled = true
```

| Key | Type | Notes |
| --- | --- | --- |
| `command` | string | Executable to run; speaks MCP on stdin/stdout |
| `args` | string array | Command arguments |

### Container servers

```toml
[servers.containertool]
image = "example/mcp-server:latest"
volumes = ["/src/myapp:/workspace"]
enabled = true
```

| Key | Type | Notes |
| --- | --- | --- |
| `image` | string | Container image. Runs via your `[runtime] container` command |
| `volumes` | string array | Volume mounts |
| `command` | string | Optional: override the container entrypoint |

### Remote HTTP servers

```toml
[servers.internal-api]
url = "https://mcp.example.internal/v1"
transport = "streamable-http"    # optional; this is the default
secrets = ["API_TOKEN"]

[servers.internal-api.headers]
Authorization = "Bearer ${API_TOKEN}"
```

| Key | Type | Notes |
| --- | --- | --- |
| `url` | string | The remote MCP endpoint |
| `transport` | string | `"streamable-http"` (default) or `"sse"` (legacy HTTP+SSE). Only valid together with `url` |
| `headers` | string table | HTTP headers sent with every request. PAG replaces `${NAME}` placeholders with secret values |

#### OAuth sign-in: `[servers.<alias>.oauth]`

Optional settings for remote `streamable-http` servers that use OAuth sign-in (see [OAuth sign-in](secrets.md#oauth-sign-in)). You can also edit these under **Config → Advanced: sign-in settings** in the dashboard.

```toml
[servers.internal-api.oauth]
client_id = "my-registered-client"
scope = "read write"
callback_port = 49200
```

| Key | Type | Notes |
| --- | --- | --- |
| `client_id` | string | Pre-registered OAuth client ID, used instead of dynamic registration |
| `scope` | string | Space-separated permissions to request |
| `auth_server_metadata_url` | string | Absolute `https://` provider metadata URL when automatic discovery does not apply |
| `callback_port` | integer | Fixed loopback callback port; requires `client_id` |

These settings apply only to `streamable-http` remote servers without an `Authorization` header. Never put an OAuth client secret in TOML — store it through the dashboard (see [Pre-registered clients](secrets.md#pre-registered-clients)).

### Tool visibility: `[servers.<alias>.tools]`

Controls which of the server's tools PAG exposes. See [Controlling tool visibility](using-pag.md#controlling-tool-visibility).

```toml
[servers.p4.tools]
default = "enabled"               # or "disabled"; default is "enabled"
enabled = ["get_issues"]          # force-enable, overrides default
disabled = ["delete_project"]     # force-disable, overrides default
```

| Key | Type | Notes |
| --- | --- | --- |
| `default` | string | Fate of tools not named in either list: `"enabled"` or `"disabled"` |
| `enabled` | string array | Tools always exposed |
| `disabled` | string array | Tools always blocked |

A tool name may not appear in both lists.

## Complete example

```toml
# .pag/config.toml --- project layer, committed to version control
# Perforce's registry is built in, so com.perforce/* servers resolve
# with no [[registries]] entry. Add blocks only for other registries.
version = 1

[servers.p4]
source = "com.perforce/p4"
enabled = true

[servers.p4.inputs.PROJECT_ROOT]
value = "/src/myapp"

[servers.p4.tools]
default = "enabled"
disabled = ["delete_project"]

[servers.docs]
command = "npx"
args = ["-y", "@example/docs-mcp"]

[servers.internal-api]
url = "https://mcp.example.internal/v1"
secrets = ["API_TOKEN"]

[servers.internal-api.headers]
Authorization = "Bearer ${API_TOKEN}"
```

```toml
# .pag/config.local.toml --- machine-local overrides, not committed
version = 1

[servers.internal-api]
enabled = false                    # not reachable from this machine
```
